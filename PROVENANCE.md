# Supply-chain provenance, signing, and reproducible releases

This policy applies to every repository in the Semalume organization. It defines
what release artifacts must be signed and attested, how releases are made
reproducible, how consumers verify what they download, and where the current
implementation stops short of the full SLSA v1.2 model.

## What is covered

| Surface | Repositories | Artifacts | Attestation |
|---|---|---|---|
| Rust engine | `semalume-rs` | GitHub release archives (`tar.gz`/`zip`), `SHA256SUMS`, SBOM; crates.io `.crate` | `actions/attest-build-provenance` (GitHub artifact attestation, Sigstore) |
| Python runtime | `semalume-py` | GitHub release wheels, `SHA256SUMS`, SBOM | `actions/attest-build-provenance`; PyPI PEP 740 attestations from trusted publishing |
| TypeScript/wasm runtime | `semalume-ts` | GitHub release tarball, `SHA256SUMS`, SBOM; npm package | `actions/attest-build-provenance`; npm `--provenance` (Sigstore) |
| Ruby runtime | `semalume-ruby` | GitHub release platform/source gems, `SHA256SUMS`, SBOM | `actions/attest-build-provenance`; RubyGems Trusted Publishing (OIDC) |
| Canonical data bundle (grammars + themes) | `grammars` (bundles `themes`) | `semalume-data` workflow artifact: `manifest.json`, `SHA256SUMS`, `registry/index.json`, bundle manifest, bundle tarball | `actions/attest-build-provenance`, verified by the data-build `verify-attestation` job |

Every GitHub release asset is attested by the workflow that built it. The
attestation is a Sigstore bundle carrying the SLSA build provenance predicate
(`https://slsa.dev/provenance/v1`) bound to the artifact's SHA-256 digest and
the workflow identity. Attestations are stored by GitHub and can be verified
without a long-lived signing key.

Canonical data builds record their inputs in `manifest.json`: the `sources`
object pins the commit of every source repository (`grammars`, `themes`,
`semalume-ruby`, `semalume-rs`, `semalume-codegen`), `tools` pins the compiler,
codegen, and parsanol versions, and `provenance` records the attestation and
reproducibility entry points. A data build is only trusted after its
attestation verifies and its checksums match.

## Verifying a release

Verify checksums first, then the provenance attestation for each downloaded
file. Replace `<version>` with the version reported by the artifact or release
you are verifying.

```sh
# 1. Verify the published checksums cover every downloaded payload
sha256sum -c SHA256SUMS

# 2. Verify the GitHub artifact attestation (Sigstore, SLSA build provenance)
gh attestation verify semalume-<version>-<target>.tar.gz --repo semalume/semalume-rs
gh attestation verify semalume-<version>-cp39-abi3-manylinux_2_17_x86_64.manylinux2014_x86_64.whl --repo semalume/semalume-py
gh attestation verify semalume-<version>.tgz --repo semalume/semalume-ts
gh attestation verify semalume-<version>-x86_64-linux-gnu.gem --repo semalume/semalume-ruby
gh attestation verify semalume-<version>.crate --repo semalume/semalume-rs
```

`gh attestation verify` checks the Sigstore bundle signature and certificate
chain, that the attestation was issued for the named repository, and that the
file's SHA-256 digest equals an attested subject digest. It exits non-zero when
no attestation matches or the file has changed. Use `--format json` to inspect
the predicate and `--signer-workflow` to require a specific release workflow.

Canonical data bundle verification:

```sh
gh release download --repo semalume/grammars ... # artifacts are workflow artifacts
gh attestation verify manifest.json --repo semalume/grammars
gh attestation verify registry/index.json --repo semalume/grammars
gh attestation verify registry/bundles/<bundle-version>.tar.gz --repo semalume/grammars
(cd semalume-data && sha256sum -c SHA256SUMS)
```

Per-ecosystem verification:

- **npm** — `npm publish --provenance` from the trusted publishing workflow
  attaches Sigstore provenance. Inspect it with
  `npm view semalume@<version> dist.integrity` and
  `npm view semalume@<version> dist.attestations`, or
  `npm audit signatures`.
- **PyPI** — wheels are uploaded from the trusted publishing workflow with
  PEP 740 attestations (`pypa/gh-action-pypi-publish`, `attestations: true`);
  the attestation links are published on the PyPI file page.
- **RubyGems / crates.io** — published with Trusted Publishing (OIDC, no
  long-lived API token). The GitHub release gems and the crates.io `.crate`
  are additionally covered by GitHub artifact attestations.

## Reproducible builds

### What is reproducible today

- **Rust binaries (`semalume-rs`)** — release builds pin Rust 1.100.1, build
  with `--locked`, set `SOURCE_DATE_EPOCH=0`, disable incremental compilation,
  and remap absolute workspace/registry paths with `--remap-path-prefix`.
  Archives are written by `scripts/package_release.py` with sorted entries,
  fixed mtimes, uid/gid 0, and normalized metadata for both `tar.gz` and
  `zip`. The `release` workflow runs a `reproduce` job that rebuilds the
  Linux x86_64 and macOS x86_64 archives in a fresh job and fails unless the
  archive SHA-256 matches the build job's artifact. Rebuild locally with the
  same pinned toolchain and environment; see the `semalume-rs` README.
- **Canonical data bundle (`grammars`)** — the compiler and codegen are pinned,
  manifests are canonical JSON, and the bundle tarball is written with sorted
  files, mtime 0, uid/gid 0, and a zero gzip header mtime. The
  `reproducibility.yml` workflow resolves all five source repositories to
  explicit commits, runs two independent full data builds, and fails unless
  every file in the two artifacts (manifest, checksums, artifacts tree,
  registry tree, tarball) is byte-identical.
- **Theme packages** — compiled deterministically from `.slt` sources by the
  same compiler and validated against committed `dist/` snapshots and receipts
  in `themes` CI; they ship inside the attested canonical data bundle.

### Known limitations

- **SLSA scope.** Attestations carry the SLSA build-track provenance predicate
  (`https://slsa.dev/provenance/v1`). Semalume does not emit SLSA v1.2 source
  track provenance or verification summary attestations (VSAs), and does not
  claim a specific SLSA Build level: GitHub-hosted runners provide isolation
  consistent with Build L2/L3 expectations, but no third-party assessment has
  certified a level. Source-commit pins in data manifests and release tags are
  recorded, not attested separately.
- **Python wheels** are not yet verified bit-reproducible: they are built in
  maturin's platform containers against platform toolchains, and only
  `SOURCE_DATE_EPOCH`/`--locked` are normalized. Their integrity and origin
  rest on checksums plus attestations.
- **npm tarballs** are produced by `npm pack`, whose gzip/tar metadata is not
  fully normalized; the wasm payload itself is built with a pinned toolchain,
  `--locked`, and stripped name sections. Provenance rests on npm's
  `--provenance` attestation and the GitHub release attestation.
- **Ruby native gems** are cross-compiled in the pinned rb-sys-dock container
  image and built RubyGems packages carry RubyGems metadata timestamps; they
  are not yet verified bit-reproducible. `SOURCE_DATE_EPOCH` is propagated to
  the pure-Ruby source and stub gem builds. Integrity rests on checksums and
  attestations.
- **Rust binary reproducibility** is verified between two clean builds on the
  same pinned runner image and toolchain. Rebuilds on a different Linux
  distribution or glibc version may differ and are not part of the gate.
- **Verification is online by default.** `gh attestation verify` fetches
  attestations from GitHub and verifies against Sigstore's public roots. Save
  the `.intoto.jsonl` via `gh attestation download` for offline records.

## CI gate

Each runtime repository runs `.github/workflows/provenance.yml`, which calls
the organization reusable workflow
`.github/workflows/verify-release-provenance.yml` from `semalume/.github`. The
gate runs when a release is published, weekly on the latest release, and on
demand. It:

1. downloads every asset of the release;
2. runs `sha256sum -c SHA256SUMS` (a missing or mismatching checksum file
   fails the job);
3. runs `gh attestation verify` for every asset and fails if any asset is
   missing an attestation or has an invalid one, writing a per-asset table to
   the job summary.

The `grammars` data-build workflow runs `verify-attestation` after signing,
which re-downloads the `semalume-data` artifact, verifies `SHA256SUMS`, and
verifies the attestations on the manifest, registry index, bundle manifest,
and bundle tarball. A release or data build that fails this gate is unsigned
and must not be promoted; fix the workflow and cut a new patch release rather
than replacing published artifacts.

## Policy requirements

- Every release workflow must attest every uploaded release asset, its
  `SHA256SUMS`, and its SBOM before publishing. New assets follow the same
  rule.
- Checksums must be generated over the exact uploaded bytes and must not
  include the checksum file itself.
- Release workflow inputs and build toolchains are pinned; dependency and
  action pins are reviewed through Renovate.
- Published artifacts are immutable: a changed artifact is a new patch
  version, never a replacement.
- Verification commands in this file and in repository READMEs are part of
  the release contract; a workflow change that alters artifact names or
  attestation subjects updates them in the same pull request.
- Exceptions require owner approval and must be recorded in the release notes.

## References

- [SML 14 — Provenance, licensing, and release policy](https://semalume.github.io/docs/documents/14/document.html)
- [Provenance and release verification guide](https://semalume.github.io/docs/documents/guides/reference/provenance.html)
- [Data distribution and verification](https://www.semalume.org/data/)
- `AUTOMATION.md` — organization CI and release conventions.
