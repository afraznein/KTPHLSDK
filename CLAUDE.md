# KTPhlsdk - Claude Code Context

**REQUIRED: Before modifying any header in this repo, invoke the `cpp-dev` skill** (`.claude/skills/cpp-dev/SKILL.md`). It carries the ABI append-only contract, the pfnClientCvarChanged trigger-scope fact, and the coordinated-bump workflow with consumers; do not edit source without it loaded.

**A design that ships as a document is NOT done** — every proposal in a docs-only PR becomes a
tracked board item in the same act (operator ruling 2026-09-14). See `DESIGN_DOCS_ARE_NOT_DONE.md`.

## Purpose
Modified Half-Life 1 SDK headers with `pfnClientCvarChanged` callback. This is a **header-only dependency** — no compilation needed. KTPAMXX (and KTP-ReAPI's CI) build against it. KTP-ReHLDS does **not**: it carries its own copy of the header at `rehlds/public/rehlds/eiface.h`, so a `NEW_DLL_FUNCTIONS` change here must be mirrored there by hand.

## KTP Modification
Single addition to `engine/eiface.h`: `pfnClientCvarChanged` callback appended to the `NEW_DLL_FUNCTIONS` struct, after `pfnCvarValue2`. Delivers every client cvar-query response to the game DLL, including responses to queries it did not issue — so no plugin-side polling. Still query-driven, not continuous change detection.

## Project Structure
- `engine/eiface.h` - **The only modified file** (pfnClientCvarChanged added)
- `engine/` - Engine interface headers (used by KTP projects)
- `common/` - Shared definitions
- `public/` - Public interfaces
- `dlls/`, `cl_dll/`, `game_shared/` - Sample code (NOT used by KTP)
- `scripts/check_abi_append_only.py` - CI gate that `NEW_DLL_FUNCTIONS` only ever grows at the end
- `.github/workflows/ktp-ci.yml` - runs that gate, then builds KTPAMXX against this checkout

## How It's Used
```bash
# KTPAMXX build_linux.sh auto-detects this SDK:
if [ -d "$(pwd)/../KTPhlsdk" ]; then
    export HLSDK="$(pwd)/../KTPhlsdk"
fi
```

Projects that depend on this SDK:
- **KTPAMXX** - Includes `engine/eiface.h` for NEW_DLL_FUNCTIONS
- **KTP-ReAPI** - Its CI checks this repo out as the SDK
- **KTP-ReHLDS** - Implements the pfnClientCvarChanged callback, against its own copy of `eiface.h` (not this repo)

## No Build/Deploy Required
Header-only SDK. No compilation, no staging, no deployment.

## Related Projects
- `N:\Nein_\KTP Git Projects\KTPAMXX` - AMX Mod X fork (consumer)
- `N:\Nein_\KTP Git Projects\KTPReHLDS` - ReHLDS fork (implementor; GitHub repo `KTP-ReHLDS`)
