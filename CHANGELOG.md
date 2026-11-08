# Changelog

All notable changes to OmniDecide WASM are documented here. The format
is based on Keep a Changelog; versioning is semver.

## [1.0.0] — 2026-11-08

First public release of OmniDecide WASM: the OmniDecide C kernel
(2.0.0, exact pinned snapshot vendored at `vendor/omnidecide-c/`)
compiled to WebAssembly behind a small C interop layer and a
dependency-free JavaScript API, with a seven-job GitHub Actions
release pipeline. This is a generic WebAssembly binding — any host
application (Node service, browser app, bundler-based project) can
embed it; no downstream-specific product logic is included.

### Added
- **Vendored pinned kernel source** at `vendor/omnidecide-c/`
  (snapshot commit `561fdb8ae43a4610d3df92cde5ba0a0ac5f63393`,
  kernel 2.0.0, 118 files) — the project is self-contained: clean
  checkouts build without any network access.
- `scripts/source-manifest.sh` — pinned, content-sensitive source
  manifest fingerprint algorithm.
- `scripts/verify-kernel-source.sh` + `scripts/kernel-pin.env` —
  per-build verification of files, version (2.0.0), licenses and
  fingerprint.
- `fetch-kernel.sh`: vendored-first resolution, strict `OMNIDECIDE_C`
  verification (version AND commit; explicit errors, no silent kernel
  updates, no default-branch fallback).
- C interop wrapper (`src/wrappers/odk_wasm.{c,h}`) exposing exactly
  the six decision primitives (choice, score, noul, rank, compare,
  extract) plus output caps, `odkw_last_error_envelope()` for
  host-composed error envelopes, engine bookkeeping and `free()`.
- Dependency-free JavaScript API (`js/omnidecide.js`, UMD: Node
  CJS/ESM, AMD, browser globals) with `OmniDecideError#envelope`,
  shared-module singleton loading and `Kernel.engineCount()`.
- Browser playground (`web/`), Node/Playwright test suites, native
  parity runner, Node + browser benchmark tooling, prebuilt `dist/`
  artifacts.
- `tests/parity_check.mjs` — native vs WASM byte-identical envelope
  parity over `tests/requests.jsonl` (40 cases) with explicit failed
  prerequisites instead of silent skips.
- `scripts/verify-release.sh` — single entry point reproducing the
  full release verification (11 stages + reduced `--fast` mode that is
  never presented as full verification).
- `.github/workflows/ci.yml` — seven-job release pipeline
  (source verification / native / wasm / functional+parity / browser /
  benchmarks / release report) with pinned toolchains and actions,
  two flat WASM artifacts, a genuine isolated fresh-build
  byte-identity comparison (`build.sh --output-dir` +
  `scripts/ci-integrity.mjs`), magic-byte and checksum verification of
  every downloaded artifact, `permissions: contents: read`, and a
  release-report job that fails unless every mandatory job succeeded.
  Triggers: push to `main`, `v*` tags, pull requests, manual dispatch.
- Documentation: `README.md`, `docs/WASM-STATUS.md` (authoritative
  status), `docs/VERIFICATION-1.0.0.md` (consolidated verification
  report), `docs/CI-VERIFICATION.md` (pipeline reference),
  `docs/API.md`, `docs/BUILDING.md`, `docs/TESTING.md`,
  `docs/BENCHMARKS.md`, `docs/COMPATIBILITY.md`, `RELEASE.md`.

### Fixed (found and fixed by the verification suites during
pre-release hardening)
- UMD factory closure bug in `js/omnidecide.js`: the browser factory
  could not resolve the Emscripten loader (the wrapper's `root`
  parameter was out of scope in the factory body); found by the
  browser verification suite, now covered by regression checks.
- `append_excerpt()` in the C wrapper left the message buffer
  unterminated when an excerpt filled the buffer exactly, leaking
  stack garbage into `unknown mode`/`unknown language` envelopes —
  caught by the native↔WASM byte-parity comparison.
- `create()` now loads the Emscripten module exactly once (shared
  singleton) instead of instantiating a module per kernel — kernel
  bookkeeping (live counts) and benchmarks are now per-process
  consistent.
- Failed evaluations attach the raw C-authored envelope to
  `OmniDecideError#envelope` for tooling and parity verification.
- CI pipeline: Emscripten setup action re-pinned to the maintained
  `emscripten-core/setup-emsdk` (the `mymindstorm/` path redirects
  there) at the immutable v16 commit SHA; Job D initializes and
  verifies its own pinned toolchain instead of sourcing a suppressed,
  undocumented runner path; artifact uploads/downloads restructured
  into flat, purpose-specific artifacts verified after every download;
  the fresh-build comparison made genuine (isolated rebuild,
  byte-for-byte `cmp`, no checksum-printing fallbacks). Details:
  `docs/CI-VERIFICATION.md` §2.

### Verified (fresh runs, this release)
- Upstream gates on the exact vendored source: `make test` (373+210
  checks), golden-check (2013), spine-golden-check (35), hostile
  (5443), stress (6135, 0 growth), determinism, sanitize, docs-check,
  version-check, seam/schema/check-default, bench — **v2-gates: ALL
  GREEN**.
- Integration: native smoke 54/54 (plus ASan+LSan+UBSan clean), Node
  suite 78/78, parity 40/40 byte-identical, browser 29/29 with fresh
  screenshots, fresh standard-scale benchmarks (Node + Chromium) as
  JSON, WASM artifacts byte-identical to an isolated fresh rebuild.
- Offline workflow validation: `actionlint 1.7.7` clean,
  `scripts/ci-workflow-lint.py` 39/39 structural checks.
- Hosted GitHub Actions execution: **NOT VERIFIED at delivery time** —
  dispatched by the repository owner via push + `v1.0.0` tag (see
  `RELEASE.md`; honest status recorded in
  `docs/VERIFICATION-1.0.0.md` §12).

### Internal development history (pre-public)
Before this release, the integration was developed and hardened
through internal milestones that were never published: the initial
kernel-to-WASM integration; browser UMD export and allocation-cleanup
fixes with kernel-source pinning documentation; a documented
reconstruction after an environment recycle, adding the vendored
pinned kernel, native/WASM parity and browser verification; and the
CI pipeline repair described above. Their outcomes are folded into
the Added/Fixed/Verified entries; no earlier version number was
published.
