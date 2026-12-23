# QuadShip

Project page: [QuadShip on mangel14.dev](https://mangel14.dev/en/projects/quadship)

**Self-hosted PaaS in Rust: Podman + systemd/Quadlet, automatic HTTPS with Caddy, CI-gated deploys, and a first-class MCP server.**

QuadShip lets you deploy applications, databases and one-click services to your own VPS or servers, the same way Coolify or Dokploy do, with a different security model:

- **No root daemon for your workloads.** Every project runs as its own unprivileged Linux user (rootless Podman), supervised natively by systemd through Quadlet. If the control plane goes down, your apps keep running.
- **Deploys only ship what passed CI.** Push-to-deploy waits for the required GitHub checks of that exact commit, or you deploy from your workflow with GitHub OIDC (no long-lived secrets).
- **Built for humans and agents.** Every operation is available through the UI, the REST API, the CLI and an MCP server. Destructive actions requested by an AI agent wait for human approval.
- **Least privilege for shared databases.** Bind several apps to one database (managed or external: SQL, NoSQL or vector). Each app gets its own user, its own space and rotating credentials.
- **Automatic HTTPS** with Let's Encrypt (ZeroSSL fallback) through Caddy.
- **Everything in PostgreSQL**, plus a tamper-evident, hash-chained audit log.

> **Status:** pre-alpha. The specification is complete and implementation starts at milestone M1. Not ready for production use.

## Features (v1 target)

| Area | What you get |
|---|---|
| Sources | GitHub App, GitLab, Gitea/Forgejo, Bitbucket, any Git URL, Docker images, Dockerfile, docker-compose |
| Builds | Dockerfile, Railpack (Nixpacks-compatible), static sites, prebuilt images; rootless buildah; optional build server |
| Deploys | Zero-downtime blue/green, rollback by image digest, live logs, pre/post-deploy commands, PR preview environments |
| CI/CD | Webhook gate on required checks + `quadship/deploy` GitHub Action with OIDC |
| Databases | PostgreSQL, MySQL, MariaDB, MongoDB, Redis, KeyDB, Dragonfly, ClickHouse, Qdrant, Weaviate, Milvus, Chroma, pgvector; encrypted S3 backups with verified restores |
| Database bindings | Per-app users with scoped privileges, external databases, zero-downtime credential rotation |
| Services | One-click catalog (Coolify templates converted automatically) |
| Networking | Caddy, custom domains, wildcards (DNS-01), on-demand TLS for previews, WireGuard mesh between servers |
| Scale | Unlimited servers, replicas across servers |
| Teams | Organizations, teams, custom roles, SSO (OIDC), MFA with TOTP and passkeys |
| Automation | REST API (OpenAPI), CLI, MCP server with human approvals, signed webhooks |
| Operations | Metrics and alerts, notifications (email, Slack, Discord, Telegram, Mattermost, Pushover, webhooks), scheduled tasks, web terminal into containers, signed self-updates |
| Optional AI | Bring your own LLM key to explain issues, summarize PRs and diagnose failed deploys (no agency: text only) |

## Architecture at a glance

```
browser / CLI / MCP client ──HTTPS──▶ Caddy ──▶ quadshipd (Rust: API + MCP + worker + embedded Vue UI) ──▶ PostgreSQL
                                                     ▲
                       quadship-agent (per server) ──┘ outbound gRPC over mTLS
                              │
                              ├─ systemd --user / Quadlet ─▶ rootless Podman containers (one Linux user per project)
                              └─ Caddy admin API (unix socket) ─▶ automatic HTTPS for your apps
```

Details: [docs/architecture.md](docs/architecture.md) · decisions: [docs/adr/](docs/adr/).

## Documentation

The specification and design documents are written in Spanish:

| Document | Content |
|---|---|
| [docs/spec.md](docs/spec.md) | Problem, users, success metrics, features (F1-F33) |
| [docs/architecture.md](docs/architecture.md) | Stack, C4 diagrams, patterns, API contracts, risks |
| [docs/tasks.md](docs/tasks.md) | Dependency-ordered tasks for milestones M1-M6 |
| [docs/requirements/](docs/requirements/) | Functional, non-functional, security, legal and privacy requirements; user stories; use and abuse cases |
| [docs/design/](docs/design/) | Wireframes, class diagrams, ER model, data dictionary |
| [docs/security/](docs/security/) | Threat model (STRIDE/DREAD), OWASP Top 10, LLM Top 10, Agentic Top 10, ASVS 5.0 |
| [docs/testing/](docs/testing/) | Test plan and vulnerability management |
| [docs/engineering/](docs/engineering/) | Coding standards and maintenance plan |

## Requirements (planned)

- Linux host with systemd and cgroups v2: Debian 13, Ubuntu 26.04 LTS, Fedora, RHEL/AlmaLinux/Rocky 9.6+ or 10 (amd64 or arm64)
- Podman ≥ 5.4 from the distribution's official repositories (installed automatically if missing). Distributions that ship Podman 4.x, such as Debian 12 and Ubuntu 22.04/24.04, are not supported.
- Ports 80, 443 and 8443 available

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues privately as described in [SECURITY.md](SECURITY.md), never in public issues.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attributions.

QuadShip is an independent project and is not affiliated with Coolify, Dokploy, Red Hat/Podman or GitHub. Those names are used only to describe compatibility.
