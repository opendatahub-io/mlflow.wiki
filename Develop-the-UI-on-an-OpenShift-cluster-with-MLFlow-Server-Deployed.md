> [!IMPORTANT]
> Before https://github.com/opendatahub-io/mlflow/pull/105 gets merged, this WIKI will only work with the changes in that PR.

This guide explains how to run the MLflow UI development server while proxying requests to a live MLflow instance running on an OpenShift cluster.

## Overview

The MLflow JavaScript development server supports the following environment variables for connecting to remote or authenticated MLflow backends:

| Environment Variable | Description |
| --- | --- |
| `MLFLOW_PROXY` | The URL of the MLflow backend server to proxy requests to (include the full path) |
| `MLFLOW_PROXY_AUTH_TOKEN` | Bearer token for authentication (sets `Authorization: Bearer <token>` header) |

## Prerequisites

- MLflow deployed on an OpenShift cluster
- Node.js and Yarn installed
- `oc` CLI installed and logged into your OpenShift cluster
- Access permissions to the namespace where MLflow is deployed

## Setup Instructions

### Step 1: Get the MLflow URL

The MLflow endpoint URL depends on how MLflow is deployed in your environment:

**Option A: Direct OpenShift Route**

oc get route mlflow -n <mlflow_namespace> -o jsonpath='https://{.spec.host}{.spec.path}'

**Option B: Behind a Gateway (e.g., Data Science Gateway)**

If MLflow is served through a shared gateway, the URL typically follows this pattern:

```
https://data-science-gateway.<cluster-domain>/mlflow
```

Contact your cluster administrator for the exact gateway URL.

### Step 2: Start the Development Server

```
cd mlflow/server/js

export MLFLOW_PROXY=<mlflow_url>  # e.g., https://data-science-gateway.apps.example.com/mlflow
export MLFLOW_PROXY_AUTH_TOKEN=$(oc whoami -t)

yarn start
```
The UI will be available at `https://localhost:3000`.

## Environment Variables Explained

### `MLFLOW_PROXY`

Points the dev server proxy to your MLflow backend. Include the full path in the URL.

Example: `https://data-science-gateway.apps.example.com/mlflow`

### `MLFLOW_PROXY_AUTH_TOKEN`

Required for authenticated MLflow backends. On OpenShift, you can obtain your token using:

oc whoami -t

This token is automatically added to all proxied requests as a Bearer token in the `Authorization` header.

> **Note:** The token expires after some time. If you encounter authentication errors, refresh it by running `oc login xxx` again.

## Troubleshooting

### Authentication Failures

If requests are failing with 401/403 errors:

1. Verify your token is valid: `oc whoami -t`
2. Ensure you're logged into the correct cluster: `oc whoami --show-server`
3. Check that your user has access to the MLflow namespace
4. Refresh your token if it has expired

### 404 Errors

If API requests are returning 404 errors:

- Verify the MLFLOW_PROXY URL is correct and includes the full path (e.g., /mlflow)
- Test the URL directly in your browser or with curl
- Check with your cluster administrator if the endpoint has changed