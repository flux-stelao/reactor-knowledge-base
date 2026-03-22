# Dev Environment Infrastructure

## GCP Project

- **Project:** reactor-490718
- **Region:** us-west1

## GKE Cluster

- **Name:** reactor-dev
- **Nodes:** 3-node autoscaling, e2-standard-4
- **Zones:** us-west1-a, us-west1-b, us-west1-c

## Networking

| Resource | Details |
|---|---|
| Static IP | `grpc-dev-ip` = 34.36.154.91 |
| DNS | `api-dev.reactordata.com` → 34.36.154.91 (Cloudflare, DNS only mode) |
| Firewall | `allow-health-check-to-pods`: 35.191.0.0/16, 130.211.0.0/22 → all TCP |

## Cloud SQL

- **Instance:** reactor-dev
- **Engine:** Postgres 14
- **Machine type:** db-custom-1-3840
- **Zone:** us-west1-b

## Pub/Sub Topics

- `client_collector_data_monitor`
- `reactor-activity`
- `configuration-changes-default`
- `partition-changes-default`
- `reactor-error`

## Cloud Run Services

| Service | Notes |
|---|---|
| `demo-collector` | Data connector demo, soundcommerce v0.3.42, VPC connector for GKE access |

## GKE Resources (reactor namespace)

### Ingress
- `grpc-api-dev` — Main gRPC API ingress

### Services
- `grpc-router-nlb` — NodePort
- `http-health-svc` — HTTP health check for cert verification
- `grpc-ingress-svc` — NodePort for ingress backend

### Configuration
- `grpc-backend-config` (BackendConfig) — HTTP health check on `/healthz:50051`

## Known Issues

- GCP managed certificate on `api-dev.reactordata.com` provisions correctly but is NOT trusted by connectors (see [TLS Trust Store](../connectors/TLS_TRUST_STORE.md))
- Need to migrate to cert-manager + Let's Encrypt (see [TLS Architecture](../architecture/TLS_GRPC_ARCHITECTURE.md))
