<!-- SPDX-FileCopyrightText: 2026 Noyalib -->
<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Changelog

All notable changes to `noyalib-wasm` are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
and versions in lockstep with the
[`noyalib`](https://github.com/sebastienrousseau/noyalib) core crate —
see that repository's `CHANGELOG.md` for the release-wide notes.

## [Unreleased]

### Changed

- serde, serde_core and serde_derive move from 1.0.229, which was
  yanked upstream, to 1.0.230 in both lockfiles, with cargo-vet delta
  audits.

## [v0.0.65] - 2026-12-07

### Security

- `serde_json` 1.0.157, now the minimum in the manifest, so no
  version affected by RUSTSEC-2026-0649 (a `RawValue` taken from a
  `Map` skips JSON validation) or RUSTSEC-2026-0650 (stack overflow
  parsing deeply nested input into a `Value`) can resolve. Every
  lockfile moves from 1.0.154 or earlier.

### Changed

- The exact core pin advances to `=0.0.65`. The core now reports a
  non-printable character in a scalar or comment at the character
  itself, not where scanning stopped (noyalib #552), and its
  `validate-schema` feature moves to jsonschema 0.63. The gzip module
  budget rises to 220,250 bytes for the +140 bytes that error-path
  change adds.

### Dependencies

- GitHub Actions group update (#134).

## [v0.0.64] - 2026-11-24

### Changed

- The exact core pin advances to `=0.0.64`. The core's change is a
  faster scanner path for printable-ASCII plain and block scalars; it
  accepts and refuses exactly what v0.0.63 did, so the JavaScript API's
  results are unchanged.

### Dependencies

- GitHub Actions: `taiki-e/install-action` 2.90.5 (#130).

## [v0.0.63] - 2026-11-20

### Changed

- The exact core pin advances to `=0.0.63`. The core's one change
  (noyalib#533): `cst::Document::insert_entry_value` double-quotes a
  multi-line string holding a C1 control other than NEL, U+FFFE, U+FFFF
  or a byte order mark, instead of writing a `|` block the v0.0.62
  parser refuses. The JavaScript API does not call `insert_entry_value`,
  and `setValue` already double-quotes these characters, so its output
  is unchanged.

### Dependencies

- GitHub Actions: the github-actions group's 18 pin updates (#128);
  the shared core workflows run from the v0.0.62 release commit.
- cargo-vet records the core 0.0.62 -> 0.0.63 delta
  (`supply-chain/reviews/v0.0.63.md`).

## [v0.0.62] - 2026-11-17

v0.0.61 was never published: on 2026-11-15 the maintainer folded it into
this release, in lockstep with the core, so the registry goes from
v0.0.60 to v0.0.62. Every v0.0.61 change below ships here.

### Changed

- **Breaking:** the core refuses a byte order mark (U+FEFF) inside plain
  and block scalars and comments, as YAML 1.2.2 requires; quoted scalars
  and a document prefix keep it. Parsing such input now throws.
- **Breaking:** error paths bracket sequence indices (`items[0].name`,
  was `items.0.name`).
- The `console_error_panic_hook` feature now installs the hook when the
  module loads, so a panic logs its message and location to
  `console.error` before the abort. It was declared but never wired.
- The exact core pin advances to `=0.0.62`.

### Dependencies

- GitHub Actions: the github-actions group's four pin updates (#126).

## [v0.0.61] - Not published

Folded into v0.0.62 (2026-11-15); there is no v0.0.61 tag or registry
release.

### Changed

- Update wasm-bindgen-test to 0.3.80 and its matching runtime bindings
  to wasm-bindgen 0.2.130, contributed by Dependabot in #123. Review both
  Cargo locks and record nine dependency delta audits.
- Exercise root-shape edits with UTF-8 through the actual WASM export.
- Preserve unsigned radix string keys during serialization. Escalate CST
  root shape changes to a full parse to preserve UTF-8 token boundaries.
- Core parsing now preserves anchor declaration order and clips only a
  final line break present in the input. These are breaking parse behavior
  corrections under the family's patch-version policy.
- Release dry runs guard signing and GitHub release creation. Version
  checks include every tracked Cargo lock.
- Prepare the next lockstep version for the ecosystem assurance work.
  Release dates and completed changes are recorded after verification.

### Fixed

- Reject oversized JS containers before visiting their children.
- Verify browser and installed npm consumers, including TypeScript.
- Include both declared licenses and check optimized module size.

## [v0.0.60] - 2026-11-10

### Changed

- Track the exact published `noyalib = "=0.0.60"` dependency and align
  package and installation metadata. Public APIs, features and Rust 1.89.0
  support remain unchanged.

## [v0.0.59] - 2026-11-10

### Changed

- Tracks `noyalib` 0.0.59 under the exact lockstep pin, so the core's
  0.0.59 fixes reach this crate unchanged; the core's CHANGELOG lists
  them.

### Dependencies

- `tokio` 1.53.3 for RUSTSEC-2026-0386 (it reaches the crate through
  `wasm-bindgen-futures`), `serde_json` 1.0.154, from Dependabot #118,
  and the GitHub Actions pins in CI, from Dependabot #120, each with its
  `cargo vet` record.

## [v0.0.58] - 2026-10-16

### Changed

- Tracks `noyalib` 0.0.58 under the exact lockstep pin, so the core's
  0.0.58 fixes reach this crate unchanged; the core's CHANGELOG lists
  them.

### Changed: MSRV 1.86 to 1.89

- **The minimum supported Rust version is now 1.89.0** (was 1.86.0),
  in lockstep with noyalib v0.0.58. The raise has no toolchain reason;
  it puts the family on one floor with the maintainer's other Rust
  crates (noyalib ADR-0014). If you are pinned below 1.89, stay on
  v0.0.57.
- **`scripts/verify-release-versions.sh` checks the MSRV.** Every
  statement of the floor (README, policies, rustdoc, CI) must match
  `rust-version`; each failed against the old statements.

### Dependencies

- `dtolnay/rust-toolchain` moves to `e2a55d2` in CI, from Dependabot
  #116.

## [v0.0.57] - 2026-10-09

### Changed

- Tracks `noyalib` 0.0.57 under the exact lockstep pin. The core's parse
  fixes reach this crate unchanged, including the breaking ones: `0X1F`
  and `0x-1` load as strings, folded scalars keep whitespace-only lines
  indented past their content, a control character in a comment is an
  error, empty lines after an escaped line break are line feeds, and
  `- &a\n- x` loads as two items.

## [v0.0.56] - 2026-10-08

### Changed

- Tracks `noyalib` 0.0.56 under the exact lockstep pin.

## [v0.0.55] - 2026-10-08

### Changed

- Tracks `noyalib` 0.0.55 under the exact lockstep pin.

### Fixed

- `stringify` and `WasmDocument.setValue` refuse a JavaScript value that
  contains itself or nests arrays, objects or `Map`s deeper than 128
  levels with a JavaScript `Error`. Such a value used to trap the
  WebAssembly instance (`memory access out of bounds`), and every later
  call into it trapped too.
- `WasmDocument.set` and `replaceSpan` check the depth of the edited YAML
  before the CST edit path re-parses it, so a 100,000-deep fragment, or a
  one-byte edit that turns a commented-out run of brackets into
  structure, throws instead of overflowing the stack.

## [v0.0.54] - 2026-10-07

### Changed

- Tracks `noyalib` 0.0.54 under the exact lockstep pin.
- The release gate refuses a tag while `deny.toml` allows any git source,
  next to its refusal of the pre-release `[patch]`, so cargo-deny can
  allow the core's branch during the iteration without that allowance
  reaching a release.

## [v0.0.53] - 2026-10-06

### Changed

- Lockstep release with noyalib core 0.0.53: the exact core pin moves to
  `=0.0.53`. No functional change in this crate beyond the version.

## [v0.0.52] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.52 under the exact lockstep pin.

## [v0.0.51] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.51 under the exact lockstep pin.

## [v0.0.50] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.50 under the exact lockstep pin.

## [v0.0.49] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.49 under the exact lockstep pin.

## [v0.0.48] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.48 under the exact lockstep pin.

## [v0.0.47] - 2026-09-21

### Changed

- Tracks `noyalib` 0.0.47 under the exact lockstep pin.

## [v0.0.46] - 2026-09-20

### Changed

- Tracks `noyalib` 0.0.46 under the exact lockstep pin.
- Reworked the README to the ecosystem template while retaining the complete
  JavaScript API, bundle, target, and provenance guide in
  `docs/README-REFERENCE.md`.

### Added

- Local comparison, benchmark-method, engineering-policy, and compliance-grade
  pages for the rendered manual.

## [v0.0.45] - 2026-09-18

### Changed

- Tracks `noyalib` 0.0.45. The core release fixes CST edit defects
  reachable from `WasmDocument`'s `set`, `setValue` and `replaceSpan`,
  including a fragment that could shadow a sibling with a duplicate key.
  The fixes arrive via the version pin; no source change.

  See the core crate's `CHANGELOG.md` for the full release notes.

## [v0.0.44] - 2026-09-17

### Changed

- Tracks `noyalib` 0.0.44. The core release fixes a serializer defect
  that moved a struct's fields up a level when it was wrapped in
  `SpaceAfter` or `Commented`, producing valid YAML that meant something
  else. These bindings serialise through noyalib, so the fix arrives via
  the version pin; no source change here.

  See the core crate's `CHANGELOG.md` for the full release notes.


## [v0.0.43] - 2026-09-08

### Changed

- Lockstep release with noyalib 0.0.43: a hardening pass on the
  VS Code extension publish step. No local code change unless listed
  below.

## [v0.0.42] - 2026-09-08

### Changed

- Lockstep release with noyalib 0.0.42: the VS Code extension
  gains a publish path. No local code change unless listed below.

## [v0.0.41] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.41: the September GitHub
  Actions bumps, cherry-picked from Dependabot with authorship intact.
  No local code change unless listed below.

## [v0.0.40] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.40: this crate is now
  registered on bestpractices.dev and passing at 100%, and the README
  carries its badge. No local code change unless listed below.

## [v0.0.39] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.39: fifteen spec-torture
  documents and the three parser defects they found. No local code
  change unless listed below.

## [v0.0.38] - 2026-09-06

### Added

- **The ultra-complex fixture through the JSON model** (`tests/fixtures/ultra-complex/`),
  natively and in Node through `parseJson`, projects onto exactly its
  expected JSON. The README names and links the official yaml-test-suite.

### Changed

- Lockstep release with noyalib 0.0.38: the Scorecard pinned-dependency
  fixes across the family. No local code change unless listed below.

### Fixed

- **The release no longer runs `npm install -g npm@latest`.** It asserts
  that the runner's npm already supports OIDC trusted publishing
  (npm 11.5.1 or newer) and fails otherwise. Scorecard reported the
  upgrade as an unpinned dependency (alert #10).

## [v0.0.37] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.37: the line opened for the
  noyalib-wasm npm package gate repair (its 0.0.36 npm publish failed
  inside the gate under npm 12). No local code change unless listed
  below.

### Fixed

- **The npm package gate reads npm 12's `npm pack --json`.** The 0.0.36
  npm publish failed inside the gate: npm 12 on the runner returns an
  object keyed by package name where npm 11 returned an array. The gate
  now accepts both shapes and refuses an empty listing; it is tested
  under npm 11.19 and npm 12.0. The 0.0.36 crate and GitHub release are
  intact; the npm package resumes at 0.0.37.

## [v0.0.36] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.36: stream parse errors located in
  the stream (core #408) and jsonschema 0.53 (core #405). No local code
  change unless listed below.

### Fixed

- **The npm package is gated before it is published.** The 0.0.35
  package shipped without `noyalib_wasm_bg.js`: the release workflow
  asked the wasm-pack action for "latest", which resolved to wasm-pack
  0.9.1 that day, and its `files` allow-list predates the bundler
  layout, so the entry module imported a file the tarball did not
  carry. wasm-pack is now pinned to 0.15.0 in CI and in the release,
  and `scripts/check-npm-package.sh` refuses a package whose entry
  imports anything `npm pack` would leave out. Consumers of 0.0.35
  should move to 0.0.36.

## [v0.0.35] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.35: the 10/10 programme (formal
  budget proofs, a wasip2 build, scorecard hardening, the cookbook) and
  the family gaps closed in this cycle. No local code change unless
  listed below.

## [v0.0.34] - 2026-09-05

### Changed

- Lockstep release with noyalib 0.0.34: property tests for the emitter
  and path grammar, structure-aware and alloc-only fuzzing, the
  `arbitrary` feature, and an unterminated-verbatim-tag parser fix
  (core #396). No local code change unless listed below.
- yaml-test-suite conformance gate: `tests/yaml_test_suite.rs` drives all
  406 official cases through this crate's own entry point and CI runs it
  via the family's shared `yaml-test-suite` workflow, so the surface
  cannot drift from the core (which passes 406/406).

### Added

- **`parseJson(yaml)`**: the JSON data model, every tag stripped
  recursively; `parse` keeps tags as `{"!tag": value}`. The YAML test
  suite's 406 cases pass through `parseJson` (single-document ones; the
  suite's multi-document streams are outside `parse`'s contract).

### Fixed

- **Null values are JS `null`, not `undefined`.** `parse` (and every
  other value-returning entry point) serialised `~` / `null` as
  `undefined`, and `JSON.stringify` drops such properties, so a key with
  a null value vanished from the JSON entirely. Found through the
  noyalib.com demo on a document with `empty_field: ~`.

## [v0.0.33] - 2026-09-05

### Changed

- Repository hygiene for the family standard: the community files
  (code of conduct, governance, support, agent invariants, citation),
  `docs/ARCHITECTURE.md`, a rendered manual deployed to Pages, and a
  seed corpus replayed by CI on every push for the fuzz targets.
- Lockstep release with noyalib 0.0.33: bracket-quoted path segments
  (core #389), located duplicate-key errors (core #393), and serializer
  fixes for tag-like keys, non-printable characters, and block scalars
  (core #381, #391, #392). No local code change.

## [v0.0.32] - 2026-09-03

### Changed

- Lockstep release with noyalib 0.0.32: block sequence spans report
  their full extent (core #375). No local behaviour change.

## [v0.0.31] - 2026-09-03

### Changed

- **Repository layout, Phase 1 of the family structure plan**:
  `doc/` renamed to `docs/`, `DEVELOPMENT.md` added as the developer
  entry point, `.editorconfig` / `.markdownlint.yaml` /
  `.codespellrc` land with a per-push `docs-lint` CI gate consuming
  the core repo's shared-docs-lint.yml.

## [v0.0.30] - 2026-09-02

### Changed

- Lockstep release with noyalib 0.0.30 (exact serde_yaml location
  parity: tagged/anchored node spans anchor at their properties;
  the `custom-explicit-tag` contract case now pins `1:8:7`). No
  satellite-local changes.

## [v0.0.29] - 2026-09-01

### Added

- **CycloneDX SBOM in the release pipeline** (mirrors the core
  repo). Releases now emit a machine-readable CycloneDX 1.5
  `SBOM.cdx.json` — attested (SLSA), sigstore-signed, optionally
  GPG-signed, and attached to the GitHub Release — alongside the
  human-readable `SBOM.txt`, which was never a machine-readable
  SBOM format.

### Fixed

- **A GPG-less release could not publish.** The release asset list
  relied on `nullglob` to drop the `.asc` entries when GPG signing
  is skipped, but `artifacts/SBOM.txt.asc` was a literal path —
  `nullglob` only removes unmatched *patterns* — so
  `gh release create` failed on the missing file for any fork
  without the signing key. The entries are spelled as real globs
  now (mirrors the core repo's fix).

## [v0.0.28] - 2026-08-23

Lockstep release with the `noyalib` core. No changes in this crate; the
version moves so the `=0.0.28` pin resolves.

The core ships two correctness fixes around implicit nulls — inserting
over one appended a duplicate key, and a `:` at end of input was not
read as a value indicator. See the core's `CHANGELOG.md` for detail.

## [v0.0.27] - 2026-08-21

Lockstep release with `noyalib` 0.0.27. No behaviour change in this
crate, but the core carries one worth reading: only a **plain** `<<`
scalar is a merge key now — a quoted `"<<"`, and an alias resolving to
the string `<<`, are ordinary keys. A document relying on either
spelling to merge will stop merging, silently. See the core's
`CHANGELOG.md` for that and for @mathstuf's alias-resolution fix.

### Changed

- `noyalib` dependency pin `=0.0.26` -> `=0.0.27`. This crate carries no
  `cargo-vet` exemption for `noyalib` and none for itself — it satisfies
  the core through a `[[trusted.noyalib]]` publisher entry, so what it
  needed was a refreshed `imports.lock` holding the publisher record for
  a version published minutes earlier.
- Crate version -> 0.0.27.
- Lockfile refreshed against the published core; only `noyalib` moved.

## [v0.0.26] - 2026-08-20

Lockstep release with `noyalib` 0.0.26. No behaviour change in this
crate — see the core's `CHANGELOG.md` for @zoosky's wrapped-flow fix
(#294 / #296): a flow member alone on its line now takes the line with
it, so removing from a collection wrapped one member per line no longer
leaves a whitespace-only line behind.

### Changed

- `noyalib` dependency pin `=0.0.25` -> `=0.0.26`. This crate carries no
  `cargo-vet` exemption for `noyalib`, so there was nothing to move.
- Crate version -> 0.0.26.
- Lockfile refreshed against the published core; only `noyalib` moved.

## [v0.0.25] - 2026-08-20

Lockstep release with `noyalib` 0.0.25. No behaviour change in this
crate — see the core's `CHANGELOG.md` for the four CST editor fixes
contributed by @zoosky (#283, #285, #288, #290), `remove` refusing an
alias-valued entry instead of silently doing nothing, and the
differential-fuzz invariant correction.

### Changed

- `noyalib` dependency pin `=0.0.24` -> `=0.0.25`. This crate carries no
  `cargo-vet` exemption for `noyalib`, so there was nothing to move.
- Crate version -> 0.0.25.
- Lockfile refreshed against the published core; only `noyalib` moved.

## [v0.0.24] - 2026-08-19

Lockstep release with `noyalib` 0.0.24. No behaviour change in this
crate — see the core's `CHANGELOG.md`: `remove` now takes a sole entry's
head comment with it (#280), plus a dependency consolidation.

### Changed

- `noyalib` dependency pin `=0.0.23` -> `=0.0.24`. This crate carries no
  `cargo-vet` exemption for `noyalib`, so there was nothing to move.
- Crate version -> 0.0.24.
- Lockfile refreshed against the published core; only `noyalib` moved.

### Fixed

- Release assets now include the detached `.asc` signatures. The signing
  step produced them and `upload-artifact` carried them, but the
  `gh release create` call named every asset explicitly and omitted
  them, so they never reached the release. noyalib v0.0.24 shipped
  without signatures for this reason; the list is now a `nullglob`
  array, so the entries disappear when signing is skipped rather than
  failing the release.

## [v0.0.23] - 2026-08-16

Lockstep release with `noyalib` 0.0.23. No behaviour change in this
crate — see the core's `CHANGELOG.md` for what 0.0.23 carries: `remove`
extended to flow members and sole entries (closing #221), and
`swap_items` / `move_item` exchanging whole entries so comments travel
with the item they document (#269).

### Changed

- `noyalib` dependency pin `=0.0.22` -> `=0.0.23`. This crate carries no
  `cargo-vet` exemption for `noyalib`, so there was nothing to move
  alongside it.
- Crate version -> 0.0.23.
- Lockfile refreshed against the published core. Only `noyalib` moved —
  no new transitive dependencies, and no broad `cargo update`.

## [v0.0.22] - 2026-08-13

Lockstep release with `noyalib` 0.0.22. No behaviour change in the JS
bindings — see the core's `CHANGELOG.md` for what 0.0.22 carries
(CRLF-aware CST splices, #261). Documents edited through this package now
keep their own line-ending convention, which is the change most visible to
browser and Node callers on Windows-authored YAML.

**On the version jump.** The published sequence for this crate goes
`0.0.18 → 0.0.22`. `0.0.19` was prepared on a release branch but never
tagged or published; `0.0.20` and `0.0.21` were core-only releases that
the satellites did not follow. Lockstep resumes here.

### Changed

- `noyalib` dependency pin `=0.0.18` → `=0.0.22`.
- Crate version → 0.0.22.

### Security

- Dropped the stale `RUSTSEC-2026-0173` ignore from `deny.toml`.
  `cargo-deny` reported it as `advisory-not-detected`: `proc-macro-error2`
  is not in this crate's graph on any platform, because it reaches
  `noyalib` only through the optional `validator` feature, which this
  crate does not enable. A stale ignore is not inert — it would have
  silently swallowed the advisory if a `validator`-enabled path were added
  later.

  Unlike the other satellites there was no `cargo-vet` exemption for
  `noyalib` to move here; this crate carries none.

---

## Earlier releases

This file starts at `v0.0.22`. `noyalib-wasm` split out of the `noyalib`
monorepo at **v0.0.12** ([ADR-0005](https://github.com/sebastienrousseau/noyalib/blob/main/docs/adr/0005-workspace-split.md))
and released `v0.0.12` through `v0.0.18` without a crate-local changelog.
Those releases are documented in:

- the core's [`CHANGELOG.md`](https://github.com/sebastienrousseau/noyalib/blob/main/CHANGELOG.md),
  which carries the release-wide notes for every lockstep version, and
- this repository's [releases](https://github.com/sebastienrousseau/noyalib-wasm/releases)
  and tags.

They are deliberately not backfilled here rather than reconstructed after
the fact.
