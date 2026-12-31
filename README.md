# .github

Organization-level community health files and automation conventions for the
Semalume organization.

- `profile/README.md` — the organization profile (renders at <https://github.com/semalume>).
- `CONTRIBUTING.md` — pull-request workflow, naming conventions, provenance rules.
- `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md` — policies and support routes.
- `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md` — default issue and pull-request templates.
- `AUTOMATION.md` — shared CI conventions, release identity and permission rules,
  team access, labels, and the Renovate preset.
- `PROVENANCE.md` — supply-chain policy: signed release artifacts, artifact
  attestations, reproducible builds, verification commands, and the provenance
  CI gate.
- `.github/workflows/verify-release-provenance.yml` — reusable CI gate that
  verifies release checksums and artifact attestations for the fleet
  repositories.
