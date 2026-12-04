# Security Policy

## Supported Versions

| Version | Supported |
|:--------|:---------:|
| 0.0.x   | Yes       |

`noyalib-wasm` follows the [ADR-0005 strict-lockstep versioning
contract](https://github.com/sebastienrousseau/noyalib/blob/main/docs/adr/0005-workspace-split.md).
Every release of this satellite is coordinated with a release of
the parent `noyalib` crate at the same version, published from
[`sebastienrousseau/noyalib`](https://github.com/sebastienrousseau/noyalib).

## Reporting a Vulnerability

Report security vulnerabilities through [GitHub private vulnerability reporting](https://github.com/sebastienrousseau/noyalib-wasm/security/advisories/new).

Do not open a public issue for security reports.

Include:

- A description of the vulnerability.
- Steps to reproduce.
- Affected versions.
- Any suggested fix (optional).

Expect an initial response within 48 hours. A fix or mitigation
plan will follow within 7 days of confirmation.

Vulnerabilities affecting the underlying `noyalib` YAML engine
should be reported through the same channel; the coordinated
patch will land in both repositories simultaneously.

## Security Design

`noyalib-wasm` inherits every security invariant from the parent
`noyalib` crate:

- `#![forbid(unsafe_code)]` on the Rust side. The one unavoidable
  `unsafe` surface is `wasm-bindgen`'s auto-generated JS bridge,
  which is audited by the wasm-bindgen upstream and not written
  by this crate.
- No C dependencies, no FFI calls outside the wasm-bindgen bridge.
- Every parser DoS guard from `noyalib`'s
  [Parser Hardening section](https://github.com/sebastienrousseau/noyalib/blob/main/SECURITY.md#parser-hardening)
  applies here transparently — this crate calls into the
  library, so `max_depth`, `max_document_length`,
  `max_alias_expansions`, `max_mapping_keys`, and
  `max_sequence_length` all propagate. Untrusted input consumed
  from a browser context should still be routed through
  `ParserConfig::strict()`.

## Supply Chain

- Rust dependencies audited (`cargo-deny` in CI): license
  validation, RustSec advisory checks, source verification.
- All GitHub Actions SHA-pinned. CI itself is composed from
  `sebastienrousseau/noyalib`'s shared reusable workflows,
  pinned by SHA; a hardening pass in the parent repo reaches
  this satellite within 48 hours via Dependabot per the
  [ADR-0005 propagation SLA](https://github.com/sebastienrousseau/noyalib/blob/main/scripts/shared-workflow-propagation-monitor.sh).
- `Cargo.lock` committed for deterministic builds.

## Build Provenance & Artefact Signing

`noyalib-wasm` releases follow the same signing posture as the
parent `noyalib` releases:

1. SLSA Level 3 build provenance via
   `actions/attest-build-provenance`.
2. Keyless sigstore signing (Fulcio + Rekor) on every published
   `.crate` and SBOM; the npm package carries npm provenance
   (Trusted Publishing) instead.
3. Software bill of materials (SBOM) attached to each GitHub
   Release.

### Verifying a release

Pin the workflow and the tag, not just the repository: an attestation
or signature from any other workflow, or from a branch, must not pass.

```sh
# SLSA provenance (any release asset)
gh attestation verify <artefact> \
  --repo sebastienrousseau/noyalib-wasm \
  --signer-workflow sebastienrousseau/noyalib-wasm/.github/workflows/release.yml \
  --source-ref refs/tags/vX.Y.Z \
  --deny-self-hosted-runners

# Keyless sigstore signature (.crate and SBOM, with its .bundle)
cosign verify-blob \
  --certificate-identity-regexp '^https://github\.com/sebastienrousseau/noyalib-wasm/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --bundle <artefact>.bundle <artefact>
```

### Detached GPG signatures

Additive to the sigstore signing above, not a replacement. Keyless
signing is the stronger primitive — nothing long-lived to steal, and
every signature publicly logged in Rekor — but verifying it needs
`cosign` and network access. A detached `.asc` can be checked with the
`gpg` any distribution already ships, offline, which is what package
maintainers and air-gapped consumers ask for.

Every `.crate` and the SBOM in a release carry a matching `.asc`:

```sh
# Import the release-signing key (also in KEYS.asc at the repo root)
gpg --recv-keys 4B7F16C909C7A8EE9BED338A4F047EDF5F90F638

gpg --verify <artefact>.asc <artefact>
```

**Release-signing key fingerprint:**

```text
4B7F16C909C7A8EE9BED338A4F047EDF5F90F638
```

Signing key `Sebastien Rousseau <sebastian.rousseau@gmail.com>`,
ed25519, signing-only, expires 2028-08-16. Verify the fingerprint out of
band before trusting it — a key fetched over the same channel as the
artefact proves nothing on its own. The sigstore bundle needs no such
step, which is why it remains the recommended check.

## Commit Integrity

Every commit on `main` must be signed. CI rejects unsigned pull
request commits via the shared
`shared-verify-signatures.yml` workflow from `noyalib`.
