# Firebase Authentication Architecture

## Overview

Reactor uses Firebase Auth for user authentication with custom claims for authorization. The architecture is intentionally simple: claims are embedded directly in JWTs, and the backend reads them without additional lookups.

## Auth Flow

```
User Login → Firebase Auth → JWT with custom claims → Backend reads claims from token
```

No intermediate authorization service. No database lookups for permissions. The JWT is the source of truth for what a user can do.

## Current Users (Dev Environment)

| User | Role | Notes |
|---|---|---|
| `sc_internal_admin` | Admin | Internal admin account, custom claims set |
| `dev@stelao.com` | Admin | Developer account, custom claims set |
| `sc_collector_svc` | Service | Connector service account |
| `test_connector@reactor.dev` | Service | Test connector account |

Total: 4 users as of 2026-03-22.

## Custom Claims

Custom claims are set via Firebase Admin SDK `setCustomUserClaims()`. Once set, they're embedded in every JWT the user receives on next token refresh.

## Firestore Structure

- `users/{uid}` — User profile documents
- `user_claims/{uid}` — Claim records (may be legacy/mirror of JWT claims)
- `clients/1/roles/admin` — Client-level role configuration

## Known Issues (2026-03-22)

- **Frontend content blank after login:** Pages load structural elements but content areas are empty
  - Firebase `where()` query errors in console
  - gRPC calls not firing from the frontend
  - Login itself works correctly — the issue is post-auth data loading
- See PR #4 in the knowledge base for additional auth findings from the frontend local dev runbook

## Key Decisions

- **Why custom claims over Firestore roles?** Simplicity and performance. Claims travel with the token — no extra read on every request. Trade-off: claims update requires token refresh (up to 1 hour delay unless forced).
- **Why Firebase Auth over GCP IAM?** Firebase Auth is designed for end-user authentication. GCP IAM is for service-to-service and infrastructure access. Different tools for different jobs.
