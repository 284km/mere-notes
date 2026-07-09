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

## P1 🟢 No standalone package repos to depend on (fixed by `mere install`)

`mere-http` / `mere-db` don't exist as git repos — the code lives in
`merelang/mere` under `contrib/`. So the documented happy path
(`git clone https://github.com/<owner>/mere-http …`) was impossible, and
M1–M3 worked around it by manual `cp` from a sibling monorepo checkout.

**Resolution:** this drove the v0.2 `mere install` + `mere.toml` design
(project notes 61). Rather than split contrib into polyrepos, the manifest
declares a **monorepo `subdir` dependency**
(`http = { git = ".../mere", subdir = "contrib/http", rev = "…" }`) and
`mere install` fetches it into `.mere_modules/`. This repo now uses that
flow: `mere.toml` + `mere.lock` are committed, `.mere_modules/` is
generated. Manual `cp` and the per-package `VENDOR.md` notes are gone.

## P2 🟢 Vendored package dir name must mirror the source layout

Original hypothesis: contrib's mixed import styles (`import "cookie.mere"`
bare, `import "./query.mere"` relative, `import "../log/log.mere"`
cross-package) would break whole-package vendoring, and the fix would be
to rewrite them package-style.

**Investigated — the hypothesis was wrong.** The import styles are fine;
the resolver tries the importing file's directory first, so bare and `./`
imports resolve against vendored siblings, and `../otherpkg/mod.mere`
resolves against `.mere_modules/otherpkg/` — **as long as each package is
vendored under its source directory name so `.mere_modules/` mirrors
`contrib/`.** The real bug was on *my* side: I first vendored these as
`.mere_modules/mere-http/` and `mere-db/`. The `mere-` prefix is what
breaks cross-package `../` imports (`../log` → `.mere_modules/log`, but
the package sits at `mere-log`).

Empirical check (compiler `-w`):

- `.mere_modules/http/access_log.mere` + `.mere_modules/log/log.mere`
  (bare names) → `import "../log/log.mere"` resolves, compiles. ✓
- `.mere_modules/mere-http/…` + `.mere_modules/mere-log/…` → same import
  fails: `cannot resolve path ../log/log.mere`. ✗

**Fix applied here:** renamed the vendored dirs to bare `http` / `db`.
No contrib rewrite needed.

**Signal (deferred to v0.2 design):** this collides with the registry's
`merelang/mere-http` naming. If published packages carry a `mere-` prefix,
either (a) the installer must strip it to the source dir name on disk, or
(b) contrib must stop using cross-package *relative* imports in favour of
package-style ones resolved via `.mere_modules` / a search path — which in
turn needs the monorepo to resolve package-style imports (e.g. `-I
contrib`). A real package manager has to pick one; noting the constraint.

Still-inconsistent, genuinely worth an upstream tidy (separate from the
above): the 3 playground demos `counter/echo/wordcount.mere` import
`contrib/dom/dom.mere` (project-root-relative) while their `selfhost-*`
siblings use `../../dom/dom.mere`. Harmonising those is a small, safe PR.

## P3 🟢 No version pinning (fixed by `mere.lock`)

The targeted compiler/contrib revision used to be recorded by hand in
`VENDOR.md`, unenforced and prone to silent drift.

**Resolution:** `mere.toml` pins each dependency to a `rev`, and
`mere install` writes `mere.lock` with the resolved full commit sha **and
a content hash** per package (transitive deps included), so installs are
reproducible and drift is detectable. Exact-rev only for now — semver
ranges are deferred to v0.3+.

## P4 🔴 Toolchain distribution: no installed `mere`

Building the app requires the compiler at
`../merelang/mere/_build/default/bin/mere.exe` — a dune build artifact in
a sibling checkout. There's no installed `mere` on PATH, so the run
recipe hardcodes a path into the compiler's build tree. An external
consumer has to clone + `dune build` the whole OCaml project first.

**Signal:** distribution story for consumers — a released binary, an
`opam install mere`, or a `mere` launcher — is an onboarding blocker
separate from the package system.

**Partly addressed:** the *runtime* half is fixed — see P7. `mere install`
now vendors the Node host into `.mere_host/`, and `mere serve` runs the
app on it, so once you have a `mere` binary you can build *and* run with
no compiler source tree. What remains is distributing the `mere` binary
itself (release artifacts / `opam install mere`) — an outward release
step, not a code change here.

## P5 🟢 WebSocket is broadcast-only — no server-side inbound (resolved by design)

`contrib/http/websocket.mere` exposes `ws_broadcast channel payload` and
`ws_client_count channel`. Peer→peer messages are relayed JS-side; Mere
never sees individual inbound frames. Fine for chat fanout (milestone 1),
but collaborative notes (milestone 3) needs the server to *process* each
edit (apply to shared doc, merge, persist). No inbound hook exists yet.

**Resolution (M3):** the predicted "collab editing forces a WS inbound
hook" wall **did not materialize.** Routing each edit through `POST`
(which Mere already sees) + Redis as the authoritative store handles
receive → apply → persist → fan-out end to end, with no WS inbound. M2
took this path for chat; M3 extended it to a shared document. WS
peer-relay stays a single-instance toy; SSE+POST+Redis is the real
realtime shape. The one thing this leaves on the table is *concurrent*
editing — see P8. Mirrors the project's Phase-31 finding: the feared
capability gap turned out avoidable; only a perf/correctness edge remains,
so defer it demand-driven.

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

## P7 🟢 Realtime host scripts un-vendored (fixed by `[host]` + `mere serve`)

M2's Redis SUBSCRIBE loop runs in `scripts/sse_redis_bridge.js`, invoked
by the `sse_bridge_from_redis` extern; the whole app runs on
`scripts/run_http_server.js`. Both used to live only in the **compiler
repo**, so the run recipe needed a compiler checkout for its `scripts/` —
the app wasn't self-contained even with contrib vendored.

**Resolution:** this drove a `[host]` section in `mere.toml`. `mere
install` now also vendors `scripts/*.js` + `contrib/**/*.glue.js` into a
self-contained `.mere_host/`, flattening every `require("…/x.js")` to
`require("./x.js")`. `mere serve app.wasm` runs the compiled wasm on that
vendored host (`node .mere_host/run_http_server.js`). Verified: this app
builds with `mere -w` and runs with `mere serve` using only `.mere_host/`
— no compiler `scripts/` referenced. The remaining distribution gap is
the `mere` binary itself (P4).

**Original signal (now realised):** a consumer needs the host runtime
(http server + bridges + `redis_*`/`sse_*`/`ws_*` externs) as a distributable unit —
an installed `mere-runtime` / packaged node host — separate from the
language and from vendored `.mere` packages.

## P1/P2 re-hit at M2

Adding the Redis dependency meant another manual `cp` into
`.mere_modules/mere-db/` (P1 again). The modules needed this round
(`redis`, `sse`, `escape`) happen to have no internal imports, so P2
didn't bite — but that's luck, not hygiene; the whole-package vendoring
hazard from P2 is unchanged.

## P8 🟢 Concurrent editing: converges via CRDT (was last-write-wins)

The collaborative note (M3) is last-write-wins on the *whole document*:
each edit POSTs the full textarea, `SET note:main`, and fans out. Two
people typing at once overwrite each other, and the client only adopts
remote text when its textarea isn't focused (a deliberately naive guard).
Functionally it's a live shared note; under genuine concurrent editing it
silently drops changes.

**Signal:** this is the real motivator for character-level ops (OT/CRDT)
plus a low-latency bidirectional channel — i.e. the WS *inbound* hook
from P5, now justified by *correctness under concurrency* rather than by
"we need WS." It's a demand-driven next step, not a blocker: the note
works today for turn-taking / single-editor-at-a-time use.

**M4a (done):** [`crdt.mere`](./crdt.mere) implements an RGA sequence CRDT
— each char has a unique `(site, ctr)` id and an "inserted-after" ref;
apply is idempotent + commutative, render is a pure function of the
element set, concurrent inserts after the same anchor tie-break by id.
CRDT (not OT) because mere-notes is already multi-instance with no central
serializer, so ops just need to commute over the existing Redis fan-out.
[`crdt_test.mere`](./crdt_test.mere) proves convergence: three delivery
orders all render `XAB`, replay is idempotent, delete tombstones keep
child chars (`XB`). **Positive language finding:** a non-trivial CRDT
(ADTs, nested patterns, mutual recursion, string building) compiled and
ran first try — no language friction, unlike the `Cons` paper cut (P9).

**M4b (done):** wired into the app. Redis holds the op log `note:ops` as
the authoritative CRDT state; any instance rebuilds the doc by replaying
it. The client diffs its textarea and POSTs index-based intents
(`i <idx> <cp>` / `d <idx>`); the server maps each index to an anchor id
in its current doc, generates an RGA op (site = instance port, ctr = a
Redis `INCR`), RPUSHes it, then renders and publishes the full text over
the existing SSE fan-out. Verified across two instances: sequential
cross-instance edits + delete converge (`ey!`), and **concurrent inserts
at the same index both survive and converge deterministically** (`BA`) —
the exact case M3's last-write-wins lost.

**M4c (done):** the RGA now lives on the **client** (a JS port of
`crdt.mere` in `home`'s script). Each client has its own site id and
generates ops referencing real element ids — an insert names the actual
element the user typed after, not a server-mapped index — so concurrent
edits are **intent-preserving**, not merely convergent. The server is a
thin relay: `POST /api/op` RPUSHes verbatim op lines to `note:ops` and
publishes each; `GET /api/oplog` returns the log for client bootstrap;
`GET /sse/note` streams ops. Ops carry full Unicode code points
(`codePointAt` / `fromCodePoint`), so **non-ASCII works client-side**.
Verified: client-shaped ops from two sites relayed across two instances
converge (`!Hi`), op log preserved. (The browser RGA mirrors the tested
`crdt.mere`; it isn't exercised headless here — that's the verification
gap.)

## P10 🟡 Mere strings are byte-oriented — `chr` corrupts on code points > 255

Surfaced by M4c's Unicode support. The op log stores a char as its
integer code point (Unicode-safe), and the client renders it with
`fromCodePoint`. But the server's read-only `GET /api/note` renders via
`crdt.mere`, whose `parse_op` rebuilds the char with Mere's `chr`. `chr`
is **byte-oriented**: on code point 12354 (あ) it truncated to a single
byte and the render bled adjacent memory into the response — a real
memory-safety smell in the wasm backend's `chr`, not just a truncation.

**Worked around:** Unicode stays entirely client-side; `GET /api/note`
is documented ASCII-only (debug / cross-check view). The client, which is
what users see, is Unicode-correct.

**Signal (upstream):** Mere's `str` is a byte buffer with no code-point
layer, and `chr` / `ord` are byte ops. A Unicode story (code-point-aware
`chr`, or a `str`-of-UTF-8 with a codepoint API) is a language-level gap;
at minimum `chr` on out-of-range input should error or mask, not corrupt.

## P9 🟡 `Cons` takes a tuple, not curried args (paper cut)

Writing `redis_command fd (Cons "GET" (Cons key Nil))` type-errored:
Mere's list `Cons` is `Cons (head, tail)` — one tuple argument — not
curried `Cons head tail`. Easy to trip on when you're thinking in the
ML/Haskell curried-constructor idiom. Worked around by writing
`Cons ("GET", Cons (key, Nil))`. Minor, but a real first-hour stumble; a
list literal sugar (`["GET", key]`) for command args would remove it.
