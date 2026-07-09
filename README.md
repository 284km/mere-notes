# mere-notes

A realtime app written in [Mere](https://github.com/merelang/mere),
built **outside** the compiler monorepo to dogfood the package system
and surface real pain. See [PAIN.md](./PAIN.md) for the running friction
log — that log is the point of this project as much as the app is.

## Milestones

1. **Single-instance WebSocket chat** ← you are here. JS-side auto-relay
   hub + server announcements via `ws_broadcast`.
2. **Multi-instance fan-out** via Redis pub/sub (`mere-db/redis_pubsub`),
   so peers on different server instances see each other.
3. **Collaborative notes** — server-side edit processing (this is where
   the broadcast-only WS API is expected to bite; see PAIN P5).

## Dependencies

Vendored under `.mere_modules/` (manual copy — see each package's
`VENDOR.md` for the pinned source commit):

- `mere-http` — `router`, `websocket`, `json_body` (from `merelang/mere`
  `contrib/http/`)

## Build & run

```sh
MERE=../merelang/mere    # path to your Mere compiler checkout

$MERE/_build/default/bin/mere.exe -w main.mere > /tmp/notes.wat
wat2wasm --enable-tail-call /tmp/notes.wat -o /tmp/notes.wasm
node $MERE/scripts/run_http_server.js /tmp/notes.wasm
# open http://localhost:8080/ in two tabs and chat between them
```

Realtime needs the persistent node host (`run_http_server.js`), not a
stateless Cloudflare Worker — long-lived WebSocket connections don't fit
the request-scoped Worker model.
