# Vendored: http (manual copy)

These modules are **manually copied** out of the Mere compiler monorepo.
There is no standalone package repo yet, so `git clone` / submodule of a
real package is not possible — this copy is the v0.1 workaround.

| field | value |
|---|---|
| source repo | https://github.com/merelang/mere |
| source path | `contrib/http/` |
| pinned commit | `0f4dd7a` |
| vendored files | `router.mere`, `websocket.mere`, `json_body.mere`, `escape.mere`, `sse.mere` |
| method | manual `cp` (no tooling) |

## Package directory name matters

This package is vendored as `.mere_modules/http/` — its **source directory
name**, not `mere-http`. That's deliberate: contrib modules reach siblings
with relative imports like `import "../log/log.mere"`, which from
`.mere_modules/http/` resolve to `.mere_modules/log/`. So the vendored
layout must **mirror `contrib/`** (bare dir names) for cross-package
imports to work. A `mere-http`-style prefix breaks them (the sibling
becomes `mere-log`, not `log`). See PAIN P2 for the empirical check.

The five files vendored here happen to have no internal imports, so this
package is self-contained regardless — but the naming rule is what lets us
add cross-package-dependent modules later without breakage.

## Re-sync

To update, re-copy from the same source path at a newer commit and bump
the pin above. There is no version pinning in the language yet, so drift
is tracked here by hand.
