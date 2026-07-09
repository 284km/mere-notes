# Vendored: db (manual copy)

Same manual-copy workaround as `http` — there is no standalone package
repo yet. Vendored under its source dir name `db` (not `mere-db`) so
cross-package relative imports keep resolving — see `http/VENDOR.md` and
PAIN P2.

| field | value |
|---|---|
| source repo | https://github.com/merelang/mere |
| source path | `contrib/db/` |
| pinned commit | `0f4dd7a` |
| vendored files | `redis.mere` |
| method | manual `cp` (no tooling) |

## Note

`redis.mere` has no internal imports, so a verbatim copy resolves
cleanly. The publish side is used here (`redis_connect` / `redis_publish`).
The Mere-native pub/sub subscribe loop (`contrib/db/redis_pubsub.mere`)
is intentionally **not** vendored yet: it would block the single-threaded
`http_serve`, so this milestone uses the JS-side subscribe bridge
(`sse_bridge_from_redis`) instead. Vendoring the native subscribe loop is
a later milestone that also needs the concurrency stack + host support.

Requires the host to provide the `redis_*` externs — the node http host
(`scripts/run_http_server.js` in the compiler repo) does.
