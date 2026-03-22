# Troubleshooting: GKE Ingress + gRPC Backends

## Problem: `failed_to_connect_to_backend` in LB Logs

### Symptom
- Health checks pass (green in console)
- Actual gRPC traffic fails
- Load balancer logs show `failed_to_connect_to_backend`

### Root Cause
GKE Ingress with `cloud.google.com/app-protocols: '{"grpc":"HTTP2"}'` tells the load balancer to use h2 (TLS-encrypted HTTP/2) when connecting to backend pods. But if your pods speak h2c (plaintext HTTP/2, which is standard for gRPC pods), the TLS handshake fails.

Health checks can still pass because they use h2c separately, masking the actual connectivity problem.

### Fix
Don't use `HTTP2` app-protocol annotation with plaintext gRPC pods behind GKE Ingress. Instead, use one of:
1. **cert-manager + Ingress controller** (nginx or similar) that handles TLS termination before reaching pods
2. **TLS termination at the pod level** (envoy sidecar or native gRPC TLS)
3. **Internal load balancing** (NEG with h2c support)

---

## Problem: GCP Managed Certificate Stuck in `FailedNotVisible`

### Symptom
- ManagedCertificate status shows `FailedNotVisible`
- Domain may show as `Active` but certificate stays in `Provisioning`

### Root Cause
GCP managed certificates require a **healthy HTTP backend on port 80** for ACME domain verification. Pure gRPC backends (no HTTP/1.1 support) will fail the verification.

### Fix
Deploy a lightweight nginx pod as an HTTP backend specifically for health checks and ACME verification:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: http-health
spec:
  replicas: 1
  selector:
    matchLabels:
      app: http-health
  template:
    metadata:
      labels:
        app: http-health
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
```

### Notes
- Domain verification (`Active`) ≠ cert issuance (`Provisioning`) — cert can take 15-60 min after domain verified
- Delete and recreate the ManagedCertificate resource to force a fresh provisioning attempt
- Even with this fix, GCP managed certs are NOT suitable for connector endpoints (see [TLS Trust Store](../connectors/TLS_TRUST_STORE.md))

---

## Problem: GKE Controller Overwrites Backend Service Changes

### Symptom
You manually update a backend service with `gcloud compute backend-services update`, but the changes revert within minutes.

### Root Cause
The GKE Ingress controller continuously reconciles backend service configuration to match the desired state from Kubernetes resources. Manual `gcloud` changes are treated as drift and overwritten.

### Fix
Use **BackendConfig CRD** to customize backend service settings declaratively:

```yaml
apiVersion: cloud.google.com/v1
kind: BackendConfig
metadata:
  name: grpc-backend-config
spec:
  healthCheck:
    type: HTTP
    requestPath: /healthz
    port: 50051
```

Reference it from your Service:

```yaml
metadata:
  annotations:
    cloud.google.com/backend-config: '{"default": "grpc-backend-config"}'
```

### Notes
- The Envoy grpc-router has a `/healthz` endpoint that responds 200 on HTTP/1.1
- Always use BackendConfig for health check customization, not manual gcloud commands

---

## Quick Reference: Current Dev Infrastructure

| Resource | Value |
|---|---|
| Static IP | `grpc-dev-ip` = 34.36.154.91 |
| DNS | `api-dev.reactordata.com` → 34.36.154.91 (Cloudflare, DNS only) |
| GKE Ingress | `grpc-api-dev` (reactor namespace) |
| Firewall rule | `allow-health-check-to-pods` (35.191.0.0/16, 130.211.0.0/22 → all TCP) |
| BackendConfig | `grpc-backend-config` (HTTP /healthz:50051) |
| Cloud Run | `demo-collector` (soundcommerce v0.3.42) |

### Services Created During Debugging
- `grpc-router-nlb` — NodePort service
- `http-health-svc` — HTTP health check service
- `grpc-ingress-svc` — NodePort service for Ingress

> Some of these may be cleaned up once cert-manager is deployed and the architecture stabilizes.
