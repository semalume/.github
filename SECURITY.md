# Security policy

## Reporting a vulnerability

**Do not open a public issue for a security vulnerability.**

Report it privately through GitHub Security Advisories for the affected
repository: open the repository's **Security** tab and choose **Report a
vulnerability** (or visit
`https://github.com/semalume/<repository>/security/advisories/new`).

Please include:

- the affected repository and version (or artifact checksum), and the
  runtime(s) involved;
- reproduction steps or a minimal input;
- the impact and any suggested fix.

The maintainers will acknowledge the report, investigate, and coordinate a
fix and disclosure with you through the advisory.

## Supported versions

Security fixes are provided for the latest released version of each runtime
and registry. Please reproduce on the current release before reporting.

## Scope

This policy covers the repositories in the `semalume` organization: the
runtimes (`semalume-rs`, `semalume-ruby`, `semalume-python`, `semalume-ts`),
the registries (`grammars`, `themes`), the specifications (`docs`), and the
support repositories. Vulnerabilities in the underlying Parsanol engine should
be reported to the Parsanol organization
(<https://github.com/parsanol/parsanol-rs/security/advisories/new>).
