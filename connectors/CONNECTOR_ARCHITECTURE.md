# Data Connector Architecture

## Overview

Data connectors collect data from external sources and publish it to Pub/Sub for downstream processing. They run as Cloud Run services and communicate with the Reactor backend via gRPC.

## Connector Flow

1. **Authenticate** — gRPC `Login` call to the API endpoint
2. **Get configuration** — Retrieve connector-specific config
3. **Collect data** — Hit external data sources
4. **Publish** — Send collected data to Pub/Sub

## Demo Collector

The demo collector is a reference implementation for connector development.

### Endpoint

- **Path:** `/start`
- **Method:** POST
- **Content-Type:** `application/json`

### Request Body

```json
{"scid": "tenant_id:node:scope:event::"}
```

The `scid` (SoundCommerce ID) has 6 colon-separated parts. The `parse_scid()` function in `utils.py` validates this format.

### Environment Variables

| Variable | Description |
|---|---|
| `SC_API_ENDPOINT` | gRPC API endpoint URL |
| `CONNECTOR_ID` | Unique connector identifier |
| `MAIN_PROJECT` | GCP project ID |
| `COLLECTOR_USER` | Service account username for gRPC auth |
| `COLLECTOR_PASS` | Service account password for gRPC auth |
| `SSL_DISABLED` | Set to disable TLS (dev only) |
| `VERSION` | Connector version string |

### Deployment

- **Platform:** Cloud Run
- **Network:** VPC connector for internal GKE access
- **Library:** `soundcommerce` v0.3.42 (see [TLS Trust Store](./TLS_TRUST_STORE.md) for critical constraints)

## Key Constraints

- All TLS endpoints MUST use Let's Encrypt certificates (see [TLS Trust Store](./TLS_TRUST_STORE.md))
- The connector authenticates as a Firebase Auth service user (`sc_collector_svc`)
- Cloud Run services need VPC connector to reach internal GKE services
