# Soundcommerce Library TLS Trust Store

> **Severity: CRITICAL** — This constraint affects ALL connector deployments.

## Summary

The `soundcommerce` Python client library (v0.3.42) ships with a **hardcoded CA bundle** that only trusts **Let's Encrypt (ISRG Root X1)**. Any TLS endpoint that connectors connect to MUST present a certificate issued by Let's Encrypt. Certificates from other CAs (including GCP managed certs issued by Google Trust Services) will be rejected.

## Details

- **File:** `soundcommerce/certs/isrg-root-x1.pem`
- **Function:** `_get_credentials()` in `soundcommerce/soundcommerce_client.py`
- **Behavior:** Reads ONLY the bundled PEM file for TLS root verification — does not fall back to system trust store
- **Library version:** v0.3.42 (current as of 2026-03-22)

## Impact

| Certificate Source | Trusted by Connector? |
|---|---|
| Let's Encrypt (ISRG Root X1) | ✅ Yes |
| GCP Managed Certificates (Google Trust Services) | ❌ No |
| Other commercial CAs (DigiCert, Sectigo, etc.) | ❌ No |
| Self-signed | ❌ No |

## Recommended Solution

Use **cert-manager + Let's Encrypt** for all TLS endpoints that connectors communicate with. See [Recommended TLS Architecture](../architecture/TLS_GRPC_ARCHITECTURE.md).

## Why Not Just Fix the Library?

The `soundcommerce` library is a third-party dependency. While we could fork and patch it to use the system trust store, that creates a maintenance burden. The pragmatic solution is to ensure our infrastructure uses Let's Encrypt certificates, which is a reasonable and widely-supported choice anyway.

## Discovered

2026-03-22 — During investigation of connector TLS failures against GKE Ingress with GCP managed certificates.
