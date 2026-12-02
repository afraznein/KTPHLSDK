---
name: cpp-dev
description: Use BEFORE modifying any header in this repo (engine/eiface.h primarily) — the ABI append-only contract, the pfnClientCvarChanged trigger-scope fact, and the coordinated-bump workflow with KTPAMXX/KTP-ReHLDS.
---

# KTPhlsdk Development

This is the header-only Half-Life SDK fork that KTPAMXX (and KTP-ReAPI's CI)
build against, feeding the production fleet. It has no binary of its own —
every change here is really the first step of a downstream KTPAMXX/KTP-ReHLDS
change, and inherits that risk. KTP-ReHLDS does **not** build against this repo:
it carries its own copy at `rehlds/public/rehlds/eiface.h`, which has to be kept
in step by hand.

## Hard safety rules
- **NEVER restart game servers** without the operator's explicit permission in
  the current conversation — even though this repo doesn't deploy directly,
  a header change forces a consumer rebuild that eventually does.
- Consumer binaries deploy as `.new` files and swap at the 03:00 ET nightly
  restart. Run the `ktp-code-review` agent on any nontrivial consumer rebuild
  before staging it, and md5-verify the result on every instance — check
  `/tmp` for cores (`find /tmp -maxdepth 1 -name 'core.*' ! -name '*.bt'
  ! -name '*.reported' -mtime -1`; without the exclusions the crash reporter's
  sidecar files count as cores), never the game trees (that search matches only
  `core.so`/`core.ini`/`core.wav` and always looks clean).
- Version bump = source version + CHANGELOG.md + README, done together, for
  this repo AND for any consumer whose ABI-visible header it touched.

## Repo-specific invariants
- The entire KTP code delta is in `engine/eiface.h`: one appended pointer,
  `pfnClientCvarChanged` and its comment, after `pfnCvarValue2` in
  `NEW_DLL_FUNCTIONS`.
  Everything else (`dlls/`, `cl_dll/`, `game_shared/`, `common/`, `public/`,
  every other `engine/` header) is 100% upstream-inherited — out of scope for
  cleanup, refactor, or style, even if it looks dated.
- Find the KTP delta boundary via git log, not by reading files: everything
  after the last upstream import `a0edb77` is KTP-era. `git log a0edb77.. --
  engine/` shows the header changes (`1497c68` added the pointer, `a84ab1e`
  corrected its comment); the rest is docs, CI and `scripts/`.
- The struct-append is deliberate and load-bearing: `NEW_DLL_FUNCTIONS` grew by
  one pointer without bumping `NEW_DLL_FUNCTIONS_VERSION` (still `1`) — this is
  what keeps the ABI compatible for binaries still built against stock
  headers, on the assumption that KTP-ReHLDS never reads the new slot from an
  old-sized table. Don't "fix" the version number without auditing every
  consumer's version-gate logic first.
- `pfnClientCvarChanged` fires **only** from the `clc_cvarvalue2` query-response
  path in KTP-ReHLDS (`sv_user.cpp`, immediately after `pfnCvarValue2` in the
  same parse) — it is not unsolicited/continuous change detection, and
  consumers still need their own periodic `query_client_cvar` polling for real
  enforcement. The README and the `eiface.h` comment were corrected in 1.0.1,
  but the comment's first line still reads "Real-time client cvar change
  notification"; the lines under it qualify it. Don't let that wording justify
  removing KTPCvarChecker's polling cadence; match any new docs to CHANGELOG.md's
  phrasing ("when clients respond to cvar queries") instead.
- This repo is never compiled or deployed on its own. Any "bug" surfaced here
  is really a contract question for the consumer that implements or reads the
  callback (KTP-ReHLDS implements it; KTPAMXX/KTPReAPI consume it).

## Never run a destructive simulation inside the working tree
Verifying a fix often means simulating the failure — writing a fake `build.sh`, a
fake artifact, a fake staging dir. Do it in a **verified** scratch dir, never in
the repo:

```bash
T="$(mktemp -d)" || exit 1
[ -n "$T" ] && [ -d "$T" ] || exit 1   # verify BEFORE you cd — this is the whole rule
cd "$T" || exit 1
```

`cd "$T"` with an empty `$T` **silently succeeds and leaves you where you were** —
in the repo. A simulation that then writes `build.sh` overwrites the real one. On
2026-07-16 exactly that truncated a tracked 60-line upstream file to 2 lines and
dropped a junk `.so` into `build/`, where a `find | head -1` could have staged it.
It was caught only because `git status` showed a modification nobody made.

So: verify the scratch dir before `cd`, and **run `git status` after any test that
touches the filesystem** — an unexpected change is the tell. Prefer copying inputs
out to the scratch dir over running tools "in place".

## Workflow
1. No compile step — consumers auto-detect this SDK as a sibling directory
   (e.g. KTPAMXX's `build_linux.sh` checks `../KTPhlsdk`).
2. Any change to a struct consumers read (`NEW_DLL_FUNCTIONS` especially)
   requires a coordinated rebuild of KTPAMXX against the new header and the
   same edit to KTP-ReHLDS's own copy (`rehlds/public/rehlds/eiface.h`) — then
   each follows its own build/review/stage/verify workflow. CI here
   (`ktp-ci.yml`) checks the append-only rule and that KTPAMXX still builds; it
   does not check the KTP-ReHLDS copy.
3. Bump this repo's version in README.md + CHANGELOG.md; if the change is
   ABI-visible, name the forced consumer version bumps in the CHANGELOG entry.
4. No md5/deploy verification applies to this repo directly — that happens on
   the rebuilt consumer binaries once staged.
