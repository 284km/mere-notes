# mere-notes

A realtime app written in [Mere](https://github.com/merelang/mere),
built **outside** the compiler monorepo to dogfood the package system
and surface real pain. See [PAIN.md](./PAIN.md) for the running friction
log — that log is the point of this project as much as the app is.

## Milestones

1. **Single-instance WebSocket chat** — JS-side auto-relay hub + server
   announcements via `ws_broadcast`. (See git history / `M1` tag.)
2. **Multi-instance SSE + Redis pub/sub fan-out** ← you are here. A POST
   to any instance reaches SSE clients on every instance. Switched from
   WS to SSE+POST because cross-instance fan-out needs the server to see
   each message (see PAIN P5/P6).
3. **Collaborative notes** — server-side edit processing (this is where
   the broadcast-only WS API is expected to bite; see PAIN P5).

## Dependencies

Vendored under `.mere_modules/` (manual copy — see each package's
`VENDOR.md` for the pinned source commit):

- `mere-http` — `router`, `json_body`, `escape`, `sse` (+ `websocket`
  from M1), from `merelang/mere` `contrib/http/`
- `mere-db` — `redis`, from `merelang/mere` `contrib/db/`

## Build & run

```sh
MERE=../merelang/mere    # path to your Mere compiler checkout

# Redis for pub/sub fan-out
docker run -d --name mere-notes-redis -p 15604:6379 redis:7

$MERE/_build/default/bin/mere.exe -w main.mere > /tmp/notes.wat
wat2wasm --enable-tail-call /tmp/notes.wat -o /tmp/notes.wasm

# one instance
node $MERE/scripts/run_http_server.js /tmp/notes.wasm   # → :8080

# two instances, to see cross-instance fan-out (two shells)
PORT=8080 node $MERE/scripts/run_http_server.js /tmp/notes.wasm
PORT=8081 node $MERE/scripts/run_http_server.js /tmp/notes.wasm
# open http://localhost:8081/ , post from :8080 → :8081 sees it
```

Realtime needs the persistent node host (`run_http_server.js` + the
`sse_redis_bridge.js` subscribe bridge), not a stateless Cloudflare
Worker — long-lived streaming connections don't fit the request-scoped
Worker model. Those host scripts currently live in the compiler repo
(see PAIN P7).
