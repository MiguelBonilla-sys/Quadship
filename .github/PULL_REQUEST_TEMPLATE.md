## What and why

<!-- What does this change do, and why? Link the issue and the spec IDs (F<n>, TK-NNN, RF/RS). -->

Closes #

## How it was tested

<!-- Tests added/updated, manual verification, screenshots for UI changes. -->

## Checklist

- [ ] Commits follow Conventional Commits and are signed off (`git commit -s`)
- [ ] Tests cover the change; bug fixes include a regression test
- [ ] `cargo clippy -- -D warnings`, `cargo fmt --check`, `pnpm lint && pnpm typecheck` pass locally
- [ ] New operations are registered in the Operation Registry (REST/MCP/CLI parity)
- [ ] Migrations follow expand → migrate → contract (or no migrations)
- [ ] Docs updated (`docs/`), and an ADR added for structural decisions
- [ ] No new dependency, or it is justified below (license, maintenance, alternatives)

## Security impact

- [ ] No new attack surface
- [ ] Adds or changes: authentication / authorization / secrets / agent protocol / config generators / network exposure / MCP tools (explain below and update `docs/security/threat-model.md`)

<!-- Explain the security impact, if any. -->
