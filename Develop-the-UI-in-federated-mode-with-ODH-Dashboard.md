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
