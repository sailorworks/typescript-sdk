---
'@modelcontextprotocol/client': patch
---

`createPrivateKeyJwtAuth()` and `PrivateKeyJwtProvider` now accept a PKCS#8 private key given as DER bytes in a `Uint8Array`. They threw `"pkcs8" must be PKCS#8 formatted string` before, because the bytes were decoded as PEM text. A `Uint8Array` holding PEM text still works.
