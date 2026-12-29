---
'@modelcontextprotocol/server': patch
---

On a 2025-11-25 connection, `TasksExtension` now answers a `tools/call` whose tool returned a task handle made outside `tasks.create()` with an `isError` tool result, not JSON-RPC error `-32021`, which that revision does not define. The task is still cancelled.
