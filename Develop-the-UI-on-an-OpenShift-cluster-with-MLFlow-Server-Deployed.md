This guide explains how to run the MLflow UI development server while proxying requests to a live MLflow instance running on an OpenShift cluster.

## Overview

The MLflow JavaScript development server supports the following environment variables for connecting to remote or authenticated MLflow backends:

| Environment Variable | Description |
|---------------------|-------------|
| `MLFLOW_PROXY` | The URL of the MLflow backend server to proxy requests to |
| `MLFLOW_TRACKING_TOKEN` | Bearer token for authentication (sets `Authorization: Bearer <token>` header) |
| `MLFLOW_PATH_PREFIX` | Path prefix for MLflow deployments behind a reverse proxy (e.g., `/mlflow`) |

## Prerequisites

- MLflow deployed on an OpenShift cluster
- Node.js and Yarn installed
- `oc` CLI installed and logged into your OpenShift cluster
- Access permissions to the namespace where MLflow is deployed

## Setup Instructions

### Step 1: Port-Forward the MLflow Service

In your first terminal, forward the MLflow service to your local machine:

```
oc port-forward svc/mlflow 5000:8443 -n <mlflow_namespace>
```

> **Note:** Replace `<mlflow_namespace>` with the namespace where MLflow is deployed (e.g., `opendatahub`), and adjust the port numbers based on your MLflow deployment configuration.

### Step 2: Start the Development Server

In your second terminal, navigate to the MLflow JS directory and set the required environment variables:
```
cd mlflow/server/js

export MLFLOW_PROXY=https://localhost:5000
export MLFLOW_TRACKING_TOKEN=$(oc whoami -t)
export MLFLOW_PATH_PREFIX=/mlflow
export MLFLOW_DEV_PROXY_MODE=false

yarn start
```
The UI will be available at `http://localhost:3000`.

## Environment Variables Explained

### `MLFLOW_PROXY`

Points the dev server proxy to your MLflow backend. When port-forwarding from OpenShift, this is typically `https://localhost:<forwarded_port>`.

### `MLFLOW_TRACKING_TOKEN`

Required for authenticated MLflow backends. On OpenShift, you can obtain your token using:

```
oc whoami -t
```

This token is automatically added to all proxied requests as a Bearer token in the `Authorization` header.

### `MLFLOW_PATH_PREFIX`

If your MLflow instance is deployed behind a reverse proxy with a path prefix (e.g., accessible at `https://cluster.example.com/mlflow` instead of the root), set this variable to rewrite request paths appropriately.

For example, with `MLFLOW_PATH_PREFIX=/mlflow`:
- `/ajax-api` → `/mlflow/ajax-api`
- `/graphql` → `/mlflow/graphql`
- `/get-artifact` → `/mlflow/get-artifact`
- `/model-versions/get-artifact` → `/mlflow/model-versions/get-artifact`

## Example Configurations

### Basic Setup (No Authentication, No Path Prefix)
```
export MLFLOW_PROXY=http://localhost:5000
yarn start
```
### OpenShift with Authentication
```
export MLFLOW_PROXY=https://localhost:5000
export MLFLOW_TRACKING_TOKEN=$(oc whoami -t)
yarn start
```
### OpenShift with Authentication and Path Prefix
```
export MLFLOW_PROXY=https://localhost:5000
export MLFLOW_TRACKING_TOKEN=$(oc whoami -t)
export MLFLOW_PATH_PREFIX=/mlflow
yarn start
```
## Troubleshooting

### Certificate Errors

If you encounter SSL/TLS certificate errors when connecting to the port-forwarded service, ensure you're using `https://` in `MLFLOW_PROXY` if your MLflow service uses TLS.

### Authentication Failures

If requests are failing with 401/403 errors:
1. Verify your token is valid: `oc whoami -t`
2. Ensure you're logged into the correct cluster: `oc whoami --show-server`
3. Check that your user has access to the MLflow namespace

### Path Prefix Issues

If API requests are returning 404 errors, verify the path prefix matches your MLflow deployment's configuration. You can check this by inspecting how MLflow is exposed (e.g., via Route or Ingress configuration).