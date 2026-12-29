---
'@modelcontextprotocol/server': patch
'@modelcontextprotocol/client': patch
---

A request whose `inputResponses` is not an object (`null`, a string, an array, a number) now reaches its handler with `ctx.mcpReq.inputResponses` unset, not `{}`. `tasks/update` answers it with `-32602`; it acknowledged it as a success before.
