This guide explains how to develop the MLflow UI locally while connecting to a live MLflow instance running on an OpenShift cluster. It covers two modes:

- **Standalone mode** – MLflow UI served directly at `https://localhost:3000`
- **Federated mode** – MLflow embedded inside the ODH Dashboard at `http://localhost:4010`

## Prerequisites

- MLflow deployed on an OpenShift cluster (namespace `redhat-ods-applications`)
- Node.js, Yarn, and npm installed
- `oc` CLI installed
- ODH Dashboard repo cloned locally (for federated mode only)

## Step 1: Log in to the cluster

```bash
oc login <cluster-api-url> --token=<your-token>
# or interactively
oc login <cluster-api-url>
```

## Step 2: Port-forward the MLflow service

```bash
oc port-forward -n redhat-ods-applications svc/mlflow 5001:8443
```

Leave this running in a dedicated terminal. MLflow will now be reachable at `https://localhost:5001`.

> **Note:** The token expires over time. If you start seeing authentication errors, re-run `oc login` and restart the dev server with a fresh token.

## Step 2.5: Update `setupProxy.js`

The standalone mode requires changes to `mlflow/server/js/src/setupProxy.js` to work against an OpenShift cluster. Replace its contents with the following:

```js
const { createProxyMiddleware } = require('http-proxy-middleware');
const { execSync } = require('child_process');

// Runs a curl command synchronously and returns stdout, or null on failure.
function curlSync(args) {
  try {
    return execSync(`curl -sk ${args}`, { timeout: 5000 }).toString().trim();
  } catch {
    return null;
  }
}

// eslint-disable-next-line
module.exports = function (app) {
  // The MLflow Gunicorn server is running on port 5000, so we should redirect server requests
  // (eg /ajax-api) to that port.
  // Exception: If the caller has specified an MLFLOW_PROXY, we instead forward server requests
  // there.
  // eslint-disable-next-line no-undef
  const proxyTarget = process.env.MLFLOW_PROXY || 'http://localhost:5000/';
  // eslint-disable-next-line no-undef
  const proxyStaticTarget = process.env.MLFLOW_STATIC_PROXY || proxyTarget;
  // Disable TLS verification for HTTPS targets (e.g. port-forwarded OpenShift services with self-signed certs).
  const secure = !proxyTarget.startsWith('https://');
  // eslint-disable-next-line no-undef
  const token = process.env.MLFLOW_TOKEN;

  const isRemoteProxy = token && proxyTarget !== 'http://localhost:5000/';
  const base = proxyTarget.replace(/\/$/, '');
  const authHeader = token ? `-H "X-Forwarded-Access-Token: ${token}"` : '';

  // Auto-detect path prefix (/mlflow) used by OpenShift-deployed backends.
  // Probes server-info without prefix first; falls back to /mlflow if 404.
  // eslint-disable-next-line no-undef
  let pathPrefix = process.env.MLFLOW_PATH_PREFIX || '';
  if (!pathPrefix && isRemoteProxy) {
    const directCode = curlSync(`-o /dev/null -w "%{http_code}" ${authHeader} "${base}/ajax-api/3.0/mlflow/server-info"`);
    if (directCode !== '200') {
      const prefixedCode = curlSync(`-o /dev/null -w "%{http_code}" ${authHeader} "${base}/mlflow/ajax-api/3.0/mlflow/server-info"`);
      if (prefixedCode === '200') {
        pathPrefix = '/mlflow';
        console.log('[MLflow proxy] Auto-detected path prefix: /mlflow');
      }
    }
  }

  // Auto-discover the workspace from the cluster if MLFLOW_WORKSPACE is not explicitly set.
  // eslint-disable-next-line no-undef
  let workspace = process.env.MLFLOW_WORKSPACE;
  if (!workspace && isRemoteProxy) {
    const raw = curlSync(`${authHeader} "${base}${pathPrefix}/ajax-api/3.0/mlflow/workspaces"`);
    if (raw) {
      try {
        workspace = JSON.parse(raw).workspaces?.[0]?.name;
        if (workspace) {
          console.log(`[MLflow proxy] Auto-detected workspace: ${workspace}`);
        }
      } catch {
        console.warn('[MLflow proxy] Could not parse workspaces response.');
      }
    }
  }

  // Injects auth and workspace headers into every proxied request.
  // Workspace header is skipped when the request explicitly sends an empty value —
  // useWorkspaces() does this intentionally to list all workspaces without a context filter.
  const onProxyReq = (proxyReq, req) => {
    if (token) {
      proxyReq.setHeader('X-Forwarded-Access-Token', token);
    }
    // Only inject as a fallback — if the frontend already set a workspace header
    // (e.g. user switched workspace in the UI), leave it untouched.
    // useWorkspaces() sends '' intentionally to list all workspaces, which also
    // falls through correctly since '' !== undefined.
    if (workspace && req.headers['x-mlflow-workspace'] === undefined) {
      proxyReq.setHeader('X-MLFLOW-WORKSPACE', workspace);
    }
  };

  // When the backend uses a path prefix (e.g. /mlflow), rewrite /ajax-api → /mlflow/ajax-api.
  const rewrite = (p) => (pathPrefix ? { [`^${p}`]: `${pathPrefix}${p}` } : undefined);

  const routes = [
    { path: '/ajax-api', target: proxyTarget },
    { path: '/graphql', target: proxyTarget },
    { path: '/get-artifact', target: proxyStaticTarget, ws: true },
    { path: '/model-versions/get-artifact', target: proxyStaticTarget, ws: true },
    { path: '/gateway', target: proxyTarget },
  ];

  routes.forEach(({ path, target, ws = false }) => {
    app.use(
      createProxyMiddleware(path, {
        target,
        changeOrigin: true,
        secure,
        onProxyReq,
        ...(ws && { ws }),
        pathRewrite: rewrite(path),
      }),
    );
  });
};
```

> **Note:** This file is not tracked as a product change — it is local dev tooling only. Do not commit it.

## Step 3: Start the MLflow dev server

From the `mlflow/server/js` directory in this repo:

### Standalone mode

```bash
MLFLOW_PROXY=https://localhost:5001 MLFLOW_TOKEN=$(oc whoami -t) yarn start
```

The MLflow UI is available at `https://localhost:3000` (accept the self-signed certificate warning on first visit).

The dev proxy automatically handles:
- **TLS** – self-signed certificates from the port-forwarded service are accepted
- **Path prefix** – the `/mlflow` path prefix used by the cluster backend is detected and rewritten automatically
- **Authentication** – the `MLFLOW_TOKEN` is forwarded as `X-Forwarded-Access-Token` on every request
- **Workspace** – the active workspace is discovered from the cluster at startup and injected as a fallback when the frontend has not yet set one

At startup you should see log lines confirming detection:

```
[MLflow proxy] Auto-detected path prefix: /mlflow
[MLflow proxy] Auto-detected workspace: <workspace-name>
```

### Federated mode (with ODH Dashboard)

```bash
yarn start:federated
```

This builds MLflow as a Module Federation remote served at `https://localhost:9300`. The ODH Dashboard's own dev proxy routes API calls to `localhost:5001` using the port-forward from Step 2. Keep this running and proceed to Step 4.

> **Note:** `MLFLOW_PROXY` is not used in federated mode — API routing is handled by the ODH Dashboard.

## Step 4: Start the ODH Dashboard (federated mode only)

In a separate terminal, from the `odh-dashboard` repo:

```bash
npm run dev
```

The dashboard will be available at `http://localhost:4010`. MLflow is embedded and loaded as a federated component — changes to MLflow source files will hot-reload automatically.

## Troubleshooting

### Authentication errors (401/403)

Your OpenShift token has expired. Restart the dev server with a fresh token:

```bash
MLFLOW_PROXY=https://localhost:5001 MLFLOW_TOKEN=$(oc whoami -t) yarn start
```

### Port-forward drops

The `oc port-forward` connection can time out on idle clusters. Restart the command in Step 2 if API requests start failing.

### Proxy auto-detection fails at startup

If the path prefix or workspace are not logged at startup, set them explicitly:

```bash
MLFLOW_PROXY=https://localhost:5001 \
  MLFLOW_TOKEN=$(oc whoami -t) \
  MLFLOW_PATH_PREFIX=/mlflow \
  MLFLOW_WORKSPACE=<workspace-name> \
  yarn start
```
