# Vendored: mere-http (manual copy)

These modules are **manually copied** out of the Mere compiler monorepo.
There is no standalone `mere-http` repo yet, so `git clone` / submodule
of a real package is not possible — this copy is the v0.1 workaround.

| field | value |
|---|---|
| source repo | https://github.com/merelang/mere |
| source path | `contrib/http/` |
| pinned commit | `0f4dd7a` |
| vendored files | `router.mere`, `websocket.mere`, `json_body.mere` |
| method | manual `cp` (no tooling) |

## Why only these three

`router` / `websocket` / `json_body` have **no internal imports**, so a
verbatim copy resolves cleanly. The rest of `contrib/http/` uses a mix of
import styles — `import "cookie.mere"` (bare), `import "./query.mere"`
(relative), `import "../log/log.mere"` (cross-package relative) — so
vendoring the *whole* package by copy would break those paths. That
inconsistency is itself a finding (see the repo's PAIN log).

## Re-sync

To update, re-copy from the same source path at a newer commit and bump
the pin above. There is no version pinning in the language yet, so drift
is tracked here by hand.
