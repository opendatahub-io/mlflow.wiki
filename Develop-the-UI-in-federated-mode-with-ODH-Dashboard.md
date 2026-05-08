This guide explains how to develop the MLflow UI locally while connecting to a live MLflow instance running on an OpenShift cluster. It covers two modes:

- **Standalone mode** – MLflow UI served directly at `localhost:3000`
- **Federated mode** – MLflow embedded inside the ODH Dashboard at `localhost:4010`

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

> **Note:** The token expires over time. If you start seeing authentication errors, re-run `oc login` — the port-forward will automatically pick up the refreshed credentials.

## Step 3: Start the MLflow dev server

From the `mlflow/server/js` directory in this repo:

### Standalone mode

```bash
MLFLOW_PROXY=https://localhost:5001 yarn start
```

The MLflow UI is available at `http://localhost:3000`.

### Federated mode (with ODH Dashboard)

```bash
MLFLOW_PROXY=https://localhost:5001 yarn start:federated
```

This builds MLflow as a federated module exposed on port `3000`. Keep this running and proceed to Step 4.

## Step 4: Start the ODH Dashboard (federated mode only)

In a separate terminal, from the `odh-dashboard` repo:

```bash
npm run dev
```

The dashboard will be available at `http://localhost:4010`. MLflow is embedded and loaded as a federated component — changes to MLflow source files will hot-reload automatically.

## Troubleshooting

### Authentication errors (401/403)

Your OpenShift token has expired. Refresh it:

```bash
oc login <cluster-api-url>
```

Then restart the port-forward from Step 2.

### Port-forward drops

The `oc port-forward` connection can time out on idle clusters. Restart the command in Step 2 if API requests start failing.

### 404 errors on API requests

Verify the port-forward is still running and that `MLFLOW_PROXY` is set to `https://localhost:5001` (not `http`).
