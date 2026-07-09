# PAIN log — mere-notes dogfood

Friction hit while building a real app in Mere from *outside* the
compiler monorepo. Each entry is a signal for a language / contrib /
tooling improvement (v0.2 package system, contrib hygiene, distribution).
Distill the sharp ones into upstream issues / design notes when they
mature.

Status legend: 🔴 open · 🟡 worked around · 🟢 fixed upstream

Milestones: **M1** single-instance WS chat · **M2** multi-instance
SSE + Redis pub/sub fan-out (both shipped & verified).

---

## P1 🟡 No standalone package repos to depend on

`mere-http` / `mere-db` don't exist as git repos — the code lives in
`merelang/mere` under `contrib/`. So the documented happy path
(`git clone https://github.com/<owner>/mere-http .mere_modules/mere-http`)
is impossible. Worked around by manual `cp` from a sibling monorepo
checkout, pinned to commit `0f4dd7a` in `.mere_modules/mere-http/VENDOR.md`.

**Signal:** this *is* the "polyrepo split — decide when real demand
arises" trigger from `58_direction_paper.md`. Options: (a) publish
contrib packages as their own repos; (b) ship a `mere vendor` tool that
carves a package subtree out of the monorepo into `.mere_modules/`.

## P2 🔴 contrib import-style inconsistency blocks whole-package vendoring

Within `contrib/http/`, modules import each other three different ways:

- `import "cookie.mere";`        (bare — resolver-dependent)
- `import "./query.mere";`       (relative to the file)
- `import "../log/log.mere";`    (cross-package relative)

The three modules this app needs (`router`, `websocket`, `json_body`)
happen to have **no** internal imports, so a verbatim copy worked. But
copying the *whole* `contrib/http/` package would break every module
that uses `./` or `../` once it's relocated under `.mere_modules/`.

**Signal:** for contrib to be vendorable as packages, intra-repo imports
should be package-style and relocation-safe — e.g. `import
"mere-http/query.mere"` and `import "mere-log/log.mere"` instead of
relative paths. This is a concrete, low-risk contrib-hygiene fix that
could go upstream now.

## P3 🟡 No version pinning in the language

Which compiler/contrib revision this app targets is recorded by hand in
`VENDOR.md`. Nothing in the language enforces it; if `contrib/http`
evolves, this copy silently drifts.

**Signal:** the known v0.1 non-goal (`mere.toml` manifest + lockfile).
The dogfood now has a concrete consumer that would use it.

## P4 🔴 Toolchain distribution: no installed `mere`

Building the app requires the compiler at
`../merelang/mere/_build/default/bin/mere.exe` — a dune build artifact in
a sibling checkout. There's no installed `mere` on PATH, so the run
recipe hardcodes a path into the compiler's build tree. An external
consumer has to clone + `dune build` the whole OCaml project first.

**Signal:** distribution story for consumers — a released binary, an
`opam install mere`, or a `mere` launcher — is an onboarding blocker
separate from the package system.

## P5 🔴 (predicted) WebSocket is broadcast-only — no server-side inbound

`contrib/http/websocket.mere` exposes `ws_broadcast channel payload` and
`ws_client_count channel`. Peer→peer messages are relayed JS-side; Mere
never sees individual inbound frames. Fine for chat fanout (milestone 1),
but collaborative notes (milestone 3) needs the server to *process* each
edit (apply to shared doc, merge, persist). No inbound hook exists yet.

**Signal:** add a server-side receive hook (`ws_on_message`?) to the
glue/contrib, or route messages through `POST` + Redis instead of raw WS
relay. **Milestone 2 took the second path** (see P6): because Mere can't
see inbound WS frames, it can't publish them cross-instance — so M2
switched chat to SSE (server→client) + POST (client→server), which puts
every message through Mere. WS peer-relay is effectively single-instance
only. The inbound-hook question comes back for real at M3 (collab edits).

## P6 🟢 Multi-instance fan-out forces SSE + POST over the WS hub

Discovered building M2. Cross-instance fan-out needs the server to *see*
each message so it can `redis_publish` it; the WS contrib relays peers
JS-side and never surfaces frames to Mere (P5). So M2 uses SSE for
server→client push + POST for client→server + Redis pub/sub across
instances. Verified: POST to instance A (`:8080`) is received by an SSE
client on instance B (`:8081`), delivered via Redis.

**Not a bug — a design constraint worth writing down:** "realtime in
Mere" today means SSE+POST+Redis, not bidirectional WS, once you go past
one instance. The WS hub is fine for a single-process toy.

## P7 🔴 Realtime depends on host-side JS bridge scripts, un-vendored

M2's Redis SUBSCRIBE loop runs in `scripts/sse_redis_bridge.js`, invoked
by the `sse_bridge_from_redis` extern; the whole app runs on
`scripts/run_http_server.js`. Both live in the **compiler repo**, not in
this app and not installed anywhere. So the run recipe needs a compiler
checkout for its `scripts/` in addition to its `bin/` — the app is not
self-contained even with contrib vendored.

**Signal:** compounds P4. A consumer needs the host runtime (http server
+ bridges + `redis_*`/`sse_*`/`ws_*` externs) as a distributable unit —
an installed `mere-runtime` / packaged node host — separate from the
language and from vendored `.mere` packages.

## P1/P2 re-hit at M2

Adding the Redis dependency meant another manual `cp` into
`.mere_modules/mere-db/` (P1 again). The modules needed this round
(`redis`, `sse`, `escape`) happen to have no internal imports, so P2
didn't bite — but that's luck, not hygiene; the whole-package vendoring
hazard from P2 is unchanged.
