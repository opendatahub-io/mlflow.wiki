> [!IMPORTANT]
> Before https://github.com/opendatahub-io/mlflow/pull/50 gets merged, this WIKI will only work with the changes in that PR.

This guide explains how to run the MLflow UI development server while proxying requests to a live MLflow instance running on an OpenShift cluster.

## Overview

The MLflow JavaScript development server supports the following environment variables for connecting to remote or authenticated MLflow backends:

| Environment Variable | Description |
| --- | --- |
| `MLFLOW_PROXY` | The URL of the MLflow backend server to proxy requests to (include the full path) |
| `MLFLOW_TRACKING_TOKEN` | Bearer token for authentication (sets `Authorization: Bearer <token>` header) |

## Prerequisites

- MLflow deployed on an OpenShift cluster
- Node.js and Yarn installed
- `oc` CLI installed and logged into your OpenShift cluster
- Access permissions to the namespace where MLflow is deployed

## Setup Instructions

### Step 1: Get the MLflow Route URL
```
oc get route mlflow -n <mlflow_namespace> -o jsonpath='https://{.spec.host}{.spec.path}'
```
### Step 2: Start the Development Server

```
cd mlflow/server/js

export MLFLOW_PROXY=<route_url>  # e.g., https://mlflow-opendatahub.apps.example.com/mlflow
export MLFLOW_TRACKING_TOKEN=$(oc whoami -t)

yarn start
```
The UI will be available at `http://localhost:3000`.

## Environment Variables Explained

### `MLFLOW_PROXY`

Points the dev server proxy to your MLflow backend. Include the full path in the URL.

Example: `https://mlflow-opendatahub.apps.example.com/mlflow`

### `MLFLOW_TRACKING_TOKEN`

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

If API requests are returning 404 errors, verify that the path in `MLFLOW_PROXY` is correct:

oc get route mlflow -n <namespace> -o jsonpath='https://{.spec.host}{.spec.path}'