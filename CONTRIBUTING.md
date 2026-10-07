# Contributing to QuadShip

Thanks for your interest in QuadShip. This guide explains how to set up the project, the rules every change follows, and how pull requests are reviewed.

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

- **Security vulnerabilities:** do not open a public issue. Follow [SECURITY.md](SECURITY.md).
- **Bugs and features:** open an issue using the templates. For larger features, discuss the design in the issue first; structural changes need an ADR in `docs/adr/`.
- **Specification:** product requirements live in `docs/` (in Spanish). Every feature maps to an `F<n>` in `docs/spec.md` and every task to a `TK-NNN` in `docs/tasks.md`.

## Development setup

Requirements:

- Rust (the toolchain is pinned in `rust-toolchain.toml`; `rustup` installs it automatically)
- Node.js LTS and **pnpm** (we do not use npm or yarn)
- Podman ≥ 5.4 (integration tests start PostgreSQL and other services with testcontainers)
- Linux with systemd for end-to-end tests (macOS works for unit tests and the UI)

```bash
# Rust workspace
cargo build --workspace
cargo nextest run --workspace          # cargo install cargo-nextest --locked
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all --check
cargo deny check                       # cargo install cargo-deny --locked

# Web UI
cd web
pnpm install --frozen-lockfile
pnpm dev                               # Vite dev server, proxies the API
pnpm lint && pnpm typecheck && pnpm test
pnpm gen:api                           # regenerate the typed API client from OpenAPI
```

## Project rules

The full rules are in [docs/engineering/coding-standards.md](docs/engineering/coding-standards.md). The most important ones:

1. **Hexagonal architecture.** `qs-domain` has no I/O. Adapters implement ports defined in `qs-app` and never depend on each other. An architecture test enforces this.
2. **Parse, don't validate.** External input becomes a typed value object at the boundary.
3. **Authorization lives in use cases**, filtered by organization, deny by default.
4. **No `unsafe`, no `unwrap`/`expect` in production code, no shell invocations.** SQL only through sqlx macros.
5. **Secrets are typed** (`SecretString`) and never logged.
6. **Every operation is registered once** in the Operation Registry; REST, MCP and CLI are derived from it.
7. **Tests:** every behavior change ships with tests; every bug fix ships with a regression test; config generators use snapshot tests.

## Commits

- Follow [Conventional Commits](https://www.conventionalcommits.org/): `feat(engine): translate compose healthchecks`, `fix(api): …`, `docs(adr): …`, `sec: …`.
- Sign off every commit to certify the [Developer Certificate of Origin](https://developercertificate.org/): `git commit -s`. PRs without `Signed-off-by` fail the DCO check.
- Keep commits focused; squash fixups before review.

## Pull requests

1. Fork and create a branch: `feat/<topic>` or `fix/<topic>`.
2. Keep PRs small (as a guideline, under 400 changed lines excluding generated files).
3. Fill in the PR template: linked issue, tests, security impact, migrations, docs/ADR.
4. CI must be green: format, clippy, tests, coverage, cargo-deny, CodeQL, Semgrep, secret scanning and workflow linting.
5. A maintainer reviews using the checklist in the coding standards. Changes to authentication, authorization, secrets, the agent protocol, the compose translator or the CI configuration need an extra security-focused review.

## Database migrations

Migrations are forward-only and follow **expand → migrate → contract** across releases, so upgrades never require downtime for deployed apps. Run `cargo sqlx prepare --workspace` after changing queries and commit the generated metadata.

## Documentation

- Update `docs/` when behavior or requirements change.
- New structural decisions need a new ADR (accepted ADRs are never edited; they are superseded).
- Changes that add attack surface update `docs/security/threat-model.md`.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
