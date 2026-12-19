# Semalume

**Semalume** is a model-driven syntax highlighting platform. It turns source
code into semantic token streams: PARG grammars recognise the syntax, the
**Sema** classification language binds structure to a portable vocabulary of
semantic roles and modifiers, themes map those roles to appearance, and
presentation backends project the result into HTML, PDF, terminals, and
editors — with one sealed artifact model and one engine behind every runtime.

- Website: <https://www.semalume.org>
- Specifications: <https://semalume.github.io/docs/>
- Parsanol specifications (PARG grammar language, artifact format, conformance): <https://parsanol.github.io/docs/>

## How it fits together

Semalume separates five concerns along an explicit pipeline, and no layer may
encode another layer's decisions:

1. **Syntax** — PARG grammars (`.parg`) and sealed PARG artifacts recognise the
   syntax. Existing ANTLR/tree-sitter/lexer definitions are ported with
   provenance, not rewritten.
2. **Semantics** — the Sema classification language (`.smls`) binds capture
   paths to a portable vocabulary of semantic roles and modifiers.
3. **Style** — themes (`.slt`) map roles to appearance; a theme change leaves
   token streams untouched.
4. **Formatting** — formatting models (`.smlf`) describe layout.
5. **Presentation** — medium-specific projections (HTML, PDF, terminal, editor).

## Repositories

| Repository | Purpose |
|---|---|
| [semalume-rs](https://github.com/semalume/semalume-rs) | Rust core engine: artifact engine, token stream, FFI and wasm target |
| [semalume-ruby](https://github.com/semalume/semalume-ruby) | Ruby runtime: gem with native extension and Sema tooling |
| [semalume-python](https://github.com/semalume/semalume-python) | Python runtime: artifact loader and native tokenizer bindings |
| [semalume-ts](https://github.com/semalume/semalume-ts) | TypeScript runtime: wasm-backed artifact loader and token stream API |
| [semalume-codegen](https://github.com/semalume/semalume-codegen) | Grammar-to-Rust source code generation |
| [grammars](https://github.com/semalume/grammars) | Code-language grammar registry: PARG grammars, Sema bindings, artifacts, corpora and port provenance |
| [themes](https://github.com/semalume/themes) | Theme and styling registry: theme sources, presets and previews |
| [docs](https://github.com/semalume/docs) | Semalume specifications (SML 1–14) |
| [semalume.github.io](https://github.com/semalume/semalume.github.io) | The website and playground |
| [renovate-config](https://github.com/semalume/renovate-config) | Org-default Renovate preset |
| [.github](https://github.com/semalume/.github) | Organization-level community health files: policies, templates, automation conventions |

## Contributing

Read [CONTRIBUTING.md](https://github.com/semalume/.github/blob/main/CONTRIBUTING.md)
and [AUTOMATION.md](https://github.com/semalume/.github/blob/main/AUTOMATION.md).
All changes flow through pull requests; the issue templates cover bug reports,
enhancement requests, documentation changes, and grammar/theme proposals.

## Security

Report vulnerabilities privately through GitHub Security Advisories — see
[SECURITY.md](https://github.com/semalume/.github/blob/main/SECURITY.md).
