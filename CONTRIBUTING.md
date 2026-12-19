# Contributing to Semalume

Thanks for helping improve Semalume. These guidelines apply to every
repository in the organization.

## Pull-request workflow

- Every change flows through a **pull request** against the repository's
  `main` branch. Never commit directly to `main` and never push to it.
- Branch from `main`, keep the change focused, and open the PR early.
- CI must be green before review; a change that touches parse behaviour also
  updates its conformance fixtures/corpus in the same PR.
- A maintainer reviews and merges. Do not merge your own PR (and do not rely
  on auto-merge for releases).

## Commit identity and attribution

- Commit under **your real, configured identity** (`git config user.name` and
  `git config user.email`). Do not use fabricated names or e-mail addresses,
  and do not impersonate a bot account.
- A platform-provided actor (for example `github-actions[bot]` with its real
  noreply address) may be used only where the platform itself authors a
  change.
- Do not add AI-attribution footers or trailers (`Co-authored-by:` lines for
  AI tools, "Generated with …" text, or similar) to commits, PRs, issues, or
  code comments.

## Naming and language conventions

- Repositories use the `semalume-<runtime>` name for runtimes; registries and
  support repositories are `grammars`, `themes`, `docs`, and `renovate-config`.
- Language and theme identifiers are lowercase, hyphen-free ids matching their
  directory in the registry (for example `json`, `markdown`, `rust`).
- Source languages and file extensions:
  - `.parg` — PARG grammar source (Parsanol PN 1), compiled to a `.parg.json`
    PARG artifact (PN 2);
  - `.smls` — the **Sema** semantics/classification language;
  - `.smll` — the declarative semantic-lint language;
  - `.slt` — the Semalume theme language;
  - `.smlf` — the Semalume formatting language.
- Semantic roles are dot-separated canonical names (`keyword.control`) from
  the vocabulary; modifiers are orthogonal refinements (`declaration`,
  `readonly`) treated as a set.
- Compiled packages are build outputs (`build/artifacts/...`) and are never
  hand-edited; sources hold DSL sources only.

## License and provenance for grammar and theme ports

- A ported language or theme records its upstream provenance in its
  manifest: upstream identity, version, checksum, license, attribution, and
  notice (Rouge is MIT; Pygments material is BSD-2-Clause).
- Preserve upstream license and notice text; do not remove attribution.
- Document intentional semantic differences versus the upstream source in the
  language's `intentional-differences.json`.
- Provenance, immutability, and release policy are specified in SML 14.

## Tests and conformance

Run the repository's own gates before opening a PR:

- formatting, lint, and unit tests;
- corpus replay and golden parity (`tools/pygments_parity.rb` /
  conformance suites where present);
- artifact freshness (compiled packages rebuild from their DSL sources).

## Issue labels

| Label | Use |
|---|---|
| `bug` | Something does not work as specified |
| `enhancement` | A new capability or improvement |
| `documentation` | Documentation and specification fixes |
| `grammar-proposal` | Proposal to add or change a grammar port |
| `theme-proposal` | Proposal to add or change a theme |
| `provenance` | Licensing, attribution, and port-provenance records |
| `needs-triage` | Awaiting maintainer triage |

## Security issues

Do not open a public issue for a vulnerability — see [SECURITY.md](SECURITY.md).
