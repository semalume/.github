# Organization automation and release conventions

These conventions keep CI, releases, and contribution automation consistent
across the Semalume fleet. They apply to every repository in the
organization; a repository can adopt them with minimal duplication.

## Shared CI conventions

Every fleet repository runs CI on pull requests and pushes to `main`:

- **format, lint, test** of the repository's own sources;
- **artifact freshness** — compiled packages rebuild from their DSL sources
  and match the checked-in checksums;
- **corpus replay** — golden corpora / conformance suites replay byte-identically;
- **conformance and budget gates** where the repository defines them
  (semantic-lint conformance, LSP/SMP conformance, perf budgets, load budgets).

Conventions shared by the workflows:

- Sibling repositories are cloned from their default branch into the workspace
  root so relative paths (`../grammars`, `../themes`, …) resolve; no secrets
  are required for reads.
- Workflows are self-contained and do not pin a sibling repository's state to
  a PR: sibling changes are tested in the sibling's own CI.
- `permissions: contents: read` unless a workflow publishes; concurrency
  groups cancel superseded PR runs.
- The release workflow takes the exact version as a dispatch input — the
  version is an owner decision, not a tool's inference.

## Release identity and permission rules

- Commits are authored by a **real, configured identity** (the maintainer's
  configured name and e-mail). Do not fabricate bot accounts, names, or
  e-mail addresses.
- Platform-provided actors (for example `github-actions[bot]` with its real
  noreply address) may author only where the platform itself creates the
  commit.
- **No AI-attribution footers or trailers** in commits, PRs, issues, or
  files.
- Releases are PR-based where the repository publishes packages from `main`,
  or workflow-dispatch driven where the version is an explicit input.
  Version numbers are chosen by repository owners; automation never
  hand-edits version files or bumps versions on its own.
- Release gates: CI green, the conformance suites replayed, and the published
  artifact positively contains its expected content.
- Provenance gates: every release asset, `SHA256SUMS`, and SBOM is attested
  with `actions/attest-build-provenance`; release workflows pass the
  rebuild-and-compare verification where it exists; each runtime repository
  runs the shared `verify-release-provenance` gate on release publication,
  weekly, and on demand. See `PROVENANCE.md` for the policy, verification
  commands, and documented limitations.

## Team permissions and repository access

| Team | Access | Scope |
|---|---|---|
| `staff` | admin | all repositories |
| `ci` | push | the fleet repositories (CI/bot maintenance) |
| `developers` | push | the fleet repositories |
| `editors` | push | the fleet repositories (content, grammars, themes) |

`renovate-config` is the documented exception: it is the organization's
shared Renovate preset and has no team grants — organization owners manage
it; anyone may propose changes through a pull request. Every other
repository grants push to `ci`, `developers`, and `editors`, and admin to
`staff`.

## Labels and templates

Organization-level issue/PR templates and community-health files live in this
repository (`ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `CONTRIBUTING.md`,
`CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`). The label vocabulary:

| Label | Use |
|---|---|
| `bug` | Something does not work as specified |
| `enhancement` | A new capability or improvement |
| `documentation` | Documentation and specification fixes |
| `grammar-proposal` | Proposal to add or change a grammar port |
| `theme-proposal` | Proposal to add or change a theme |
| `provenance` | Licensing, attribution, and port-provenance records |
| `needs-triage` | Awaiting maintainer triage |

## Renovate

Dependency updates use the shared preset at
[`semalume/renovate-config`](https://github.com/semalume/renovate-config): a
repository adds

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>semalume/renovate-config"]
}
```

The preset extends `riboseinc/renovate-config`, registers the fleet
ecosystems (Cargo, Bundler, Python, npm, GitHub Actions), and disables
auto-merge: releases and version decisions stay with repository owners.
