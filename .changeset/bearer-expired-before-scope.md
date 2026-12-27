---
'@modelcontextprotocol/server': patch
---

`verifyBearerToken()` and `requireBearerAuth()` now reject an expired token with `401 invalid_token` before they check `requiredScopes`. An expired token that also lacked a required scope got `403 insufficient_scope` before, which tells a client to start step-up authorization instead of refreshing its token. The spec requires `401` for expired tokens.
