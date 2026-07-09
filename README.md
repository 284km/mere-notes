# mere-notes

A realtime app written in [Mere](https://github.com/merelang/mere),
built **outside** the compiler monorepo to dogfood the package system
and surface real pain. See [PAIN.md](./PAIN.md) for the running friction
log — that log is the point of this project as much as the app is.

`main.mere` is the collaborative note (milestone 3). Earlier milestones
are preserved in git history.

## Milestones

1. **Single-instance WebSocket chat** — JS-side auto-relay hub + server
   announcements via `ws_broadcast`. (`m1` tag.)
2. **Multi-instance SSE + Redis pub/sub fan-out** — a POST to any
   instance reaches SSE clients on every instance. Switched from WS to
   SSE+POST because cross-instance fan-out needs the server to see each
   message (PAIN P5/P6). (in the `Milestone 2` commit.)
3. **Collaborative note (LWW)** — a shared document with Redis as the
   authoritative store; edits POST the full text and fan out live. WS
   inbound was avoided via POST+Redis (PAIN P5). (`Milestone 3` commit.)
4. **CRDT collaborative note** ← you are here. Edits are character-level
   RGA operations ([crdt.mere](./crdt.mere)) appended to a Redis op log;
   any instance rebuilds the doc by replaying it, so **concurrent edits
   converge with nothing lost** — fixing M3's last-write-wins (PAIN P8).

## Dependencies

Declared in [`mere.toml`](./mere.toml) and installed with `mere install`
(v0.2 package system) — `.mere_modules/` is generated, not committed:

- `http` — `contrib/http` from `merelang/mere` (router / sse / escape / …)
- `db` — `contrib/db` from `merelang/mere` (redis / …)

`mere install` also pulls the transitive `log` package (contrib/http's
`access_log` imports `../log/log.mere`) and writes [`mere.lock`](./mere.lock)
with the resolved commit + a content hash. Packages land under their bare
source-dir names so `.mere_modules/` mirrors `contrib/` and cross-package
relative imports resolve — see PAIN P2.

## Build & run

```sh
MERE=../merelang/mere    # path to your Mere compiler checkout

# 1. install dependencies declared in mere.toml
$MERE/_build/default/bin/mere.exe install

# 2. Redis for pub/sub fan-out
docker run -d --name mere-notes-redis -p 15604:6379 redis:7

# 3. compile
$MERE/_build/default/bin/mere.exe -w main.mere > /tmp/notes.wat
wat2wasm --enable-tail-call /tmp/notes.wat -o /tmp/notes.wasm

# one instance
node $MERE/scripts/run_http_server.js /tmp/notes.wasm   # → :8080

# two instances, to see cross-instance fan-out (two shells)
PORT=8080 node $MERE/scripts/run_http_server.js /tmp/notes.wasm
PORT=8081 node $MERE/scripts/run_http_server.js /tmp/notes.wasm
# open http://localhost:8080/ and http://localhost:8081/ , type in one → the other updates
```

Realtime needs the persistent node host (`run_http_server.js` + the
`sse_redis_bridge.js` subscribe bridge), not a stateless Cloudflare
Worker — long-lived streaming connections don't fit the request-scoped
Worker model. Those host scripts currently live in the compiler repo
(see PAIN P7).
