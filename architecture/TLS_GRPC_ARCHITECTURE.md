# Recommended TLS Architecture for gRPC Endpoints

## Problem

Connectors using the `soundcommerce` library can only trust Let's Encrypt certificates (hardcoded ISRG Root X1 CA bundle). GCP managed certificates are issued by Google Trust Services and are NOT trusted. See [TLS Trust Store](../connectors/TLS_TRUST_STORE.md).

Additionally, GKE Ingress with HTTP2 backend protocol and GCP managed certs creates multiple issues:
- GKE controller aggressively manages backend services, overwriting manual changes
- GCP managed certs require HTTP health checks for ACME verification, which pure gRPC backends can't provide
- The LB sends h2 (TLS) to pods that speak h2c (plaintext HTTP/2), causing `failed_to_connect_to_backend` errors

## Recommended: cert-manager + Let's Encrypt

Use **cert-manager** with Let's Encrypt for all TLS endpoints that connectors hit.

### Why This Works

1. **Trusted by connectors** — Let's Encrypt issues certs under ISRG Root X1, which matches the hardcoded trust store
2. **Auto-renewal** — cert-manager handles provisioning and renewal automatically
3. **Standard k8s** — Well-documented, widely adopted, doesn't fight the GKE controller
4. **Flexible** — Works with Ingress, Gateway API, or direct TLS termination

### Implementation Steps

1. Install cert-manager in the cluster
2. Create a ClusterIssuer for Let's Encrypt (staging first, then production)
3. Annotate Ingress resources to use cert-manager for TLS
4. cert-manager handles ACME challenges and certificate lifecycle

### Example ClusterIssuer

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@stelao.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - http01:
        ingress:
          class: nginx
```

### Example Ingress Annotation

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - api-dev.reactordata.com
    secretName: api-dev-tls
```

## What NOT to Do

- **Don't use GCP managed certificates** for endpoints that connectors hit
- **Don't set `cloud.google.com/app-protocols: '{"grpc":"HTTP2"}'`** on services behind GKE Ingress with plaintext gRPC pods — the LB will send TLS to pods that expect cleartext
- **Don't manually patch backend services with gcloud** — the GKE Ingress controller will overwrite your changes

## Status

- **Current state (2026-03-22):** GKE Ingress deployed with GCP managed cert (not working for connectors due to trust store mismatch). cert-manager implementation is the next step.
- **Target:** cert-manager + Let's Encrypt on `api-dev.reactordata.com`
