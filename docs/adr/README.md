# Architecture Decision Records

Formato: Contexto → Decisión → Consecuencias → Alternativas descartadas. Estado: `Aceptada`, `Reemplazada por ADR-XXXX` o `Deprecada`. Una ADR aceptada no se edita: si la decisión cambia, se escribe una nueva que la reemplaza.

| ADR | Título | Estado |
|---|---|---|
| [0001](0001-rust-workspace-hexagonal.md) | Rust + Cargo workspace con arquitectura hexagonal | Aceptada |
| [0002](0002-podman-quadlet-engine.md) | Podman + Quadlet como engine único | Aceptada |
| [0003](0003-rootless-por-proyecto.md) | Podman rootless con un usuario Linux por proyecto | Aceptada (complementada por 0017) |
| [0004](0004-caddy-unico-proxy.md) | Caddy como único proxy gestionado | Aceptada (complementada por 0017) |
| [0005](0005-postgres-fuente-de-verdad-y-cola.md) | Postgres como única fuente de verdad y cola de jobs | Aceptada |
| [0006](0006-postgres-control-plane-quadlet.md) | Postgres del control plane como Quadlet dedicado | Aceptada (validar en el spike de M1) |
| [0007](0007-agente-mtls-saliente.md) | Agente por host con mTLS saliente en vez de SSH | Aceptada (complementada por 0017) |
| [0008](0008-ci-gate-dual.md) | CI gate dual: webhooks + Action con OIDC | Aceptada (complementada por 0017) |
| [0009](0009-mcp-operation-registry-approvals.md) | MCP con rmcp, Operation Registry y aprobaciones | Aceptada (complementada por 0017) |
| [0010](0010-clustering-propio.md) | Clustering propio sobre WireGuard + Caddy | Aceptada (complementada por 0017) |
| [0011](0011-frontend-vue3.md) | Frontend Vue 3 embebido en el binario | Aceptada |
| [0012](0012-llm-opcional-byo-key.md) | LLM opcional BYO-key y sin agencia | Aceptada |
| [0013](0013-envelope-encryption-systemd-creds.md) | Envelope encryption con KEK en systemd-creds | Aceptada |
| [0014](0014-catalogo-desde-templates-coolify.md) | Catálogo convertido desde templates de Coolify | Aceptada |
| [0015](0015-audit-log-hash-chain.md) | Audit log append-only encadenado por hash | Aceptada (complementada por 0017) |
| [0016](0016-database-bindings.md) | Database bindings con usuario por app (gestionadas y externas) | Aceptada (complementada por 0017) |
| [0017](0017-endurecimiento-post-revision.md) | Endurecimiento tras la revisión de seguridad (MCP, Caddy, agente, bindings, CI gate/OIDC, red, registry, auditoría, releases) | Aceptada |
