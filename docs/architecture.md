# Architecture: QuadShip

> Fuente: entrevista /spec + devil's advocate (2026-10-07). Greenfield, sin graphify (no hay código todavía).
> Decisiones estructurales: [adr/](adr/). Modelo de datos completo: [design/er-model.md](design/er-model.md) y [design/data-dictionary.md](design/data-dictionary.md). Clases: [design/class-diagrams.md](design/class-diagrams.md). Amenazas: [security/threat-model.md](security/threat-model.md).

## 1. Principios

1. **El control plane no es root.** Lo único privilegiado en cada host es el `quadship-agent`, que acepta un conjunto cerrado de comandos tipados y nunca una shell arbitraria.
2. **systemd supervisa, QuadShip declara.** Cada workload es una unit de Quadlet. Si se cae el control plane, las apps siguen corriendo y se reinician solas.
3. **Postgres es la única fuente de verdad.** La config de Caddy y las units de Quadlet son proyecciones que se regeneran desde la DB (reconciliación idempotente).
4. **Una operación, tres fachadas.** Cada caso de uso se declara una sola vez en el *Operation Registry*; REST, MCP y CLI se derivan de ahí. La paridad entre las tres se garantiza por construcción y no queda librada a la disciplina.
5. **Dominio sin IO.** `qs-domain` no depende de tokio, sqlx ni HTTP. Todo el IO vive en adapters detrás de traits (ports).

## 2. Tech Stack

| Capa | Tecnología | Razón |
|---|---|---|
| Lenguaje backend | Rust (edition 2024, MSRV fijo en `rust-toolchain.toml`) | Seguridad de memoria, binario único, bajo consumo de RAM |
| Runtime async | tokio | Estándar de facto; lo requieren axum, sqlx, tonic y rmcp |
| HTTP API | axum + tower (+ tower-http: trace, timeout, limit, compression, CORS cerrado) | Middlewares componibles, ecosistema tokio |
| OpenAPI | utoipa | Spec generado desde los tipos; de ahí sale el cliente TS |
| MCP | rmcp (SDK oficial), Streamable HTTP | Se monta como servicio tower en `/mcp` |
| DB | PostgreSQL 17 + sqlx (queries verificadas en compilación, offline mode en CI) | SQL explícito, sin ORM mágico, migraciones versionadas |
| Cola de jobs | Tabla `jobs` + `FOR UPDATE SKIP LOCKED` + `LISTEN/NOTIFY` | No suma Redis; transaccional junto con el outbox |
| Agente | tonic (gRPC) sobre mTLS (rustls) en `quadshipd:8443` directo, stream bidireccional iniciado por el agente | Sin puertos entrantes en los servers; comandos tipados; revocación verificada contra la DB |
| Engine | Podman ≥ 5.4 rootless + Quadlet (`.container/.pod/.network/.volume/.image/.build`) | Sin daemon root, supervisión de systemd |
| Build | buildah (rootless), Railpack (con compat Nixpacks), Dockerfile, estático | Builds sin privilegios con el usuario del proyecto |
| Registry interno | `registry:2` (distribution) como Quadlet en el control plane, con TLS, repos por `org/proyecto` y tokens de pull por proyecto | Mover imágenes entre servers sin filtrar imágenes entre tenants (ADR-0017 §7) |
| Proxy | Caddy 2 (admin API por unix socket), ACME Let's Encrypt + ZeroSSL como fallback | HTTPS automático, on-demand TLS para previews |
| Red entre servers | WireGuard (gestionado por los agentes) | Upstreams privados para clustering y DBs |
| Auth | argon2id, TOTP (totp-rs), WebAuthn (webauthn-rs), OIDC (openidconnect) | ASVS L3 en autenticación |
| Cripto | ring/aws-lc-rs vía rustls, AES-256-GCM (aes-gcm), systemd-creds para la KEK | Primitivas auditadas, nada casero |
| Observabilidad | tracing + tracing-subscriber (JSON), métricas Prometheus (`/metrics` interno), OpenTelemetry opcional | Logs estructurados con `request_id` |
| Frontend | Vue 3 + Vite + TypeScript strict + Pinia + Vue Router + cliente `openapi-fetch` generado | API estable, bajo churn ([ADR-0011](adr/0011-frontend-vue3.md)) |
| UI kit | PrimeVue (modo unstyled) + Tailwind CSS | Componentes accesibles listos (tablas, dialogs, toasts) |
| Embebido | rust-embed sirve `web/dist` desde el binario | Un solo artefacto |
| Paquetes JS | pnpm | Estándar del proyecto |
| CLI | clap | Estándar Rust |

## 3. C4 — Contexto

```mermaid
flowchart LR
  dev[Dev / equipo<br/>navegador]:::person
  agent_ai[Agente IA<br/>cliente MCP]:::person
  gh[GitHub / GitLab /<br/>Gitea / Bitbucket]:::ext
  acme[Let's Encrypt /<br/>ZeroSSL]:::ext
  s3[S3 compatible]:::ext
  notif[Slack / Discord /<br/>Telegram / SMTP]:::ext
  llm[Proveedor LLM<br/>BYO-key]:::ext
  enduser[Usuarios finales<br/>de las apps]:::person

  subgraph QS[QuadShip]
    cp[Control plane]
    servers[Servers gestionados<br/>agent + Podman + Caddy]
  end

  dev -->|HTTPS UI/API| cp
  agent_ai -->|MCP Streamable HTTP + OAuth| cp
  gh -->|webhooks firmados HMAC| cp
  cp -->|REST/GraphQL API| gh
  gh -.->|Action con OIDC| cp
  servers -->|mTLS gRPC saliente| cp
  servers -->|ACME HTTP-01/TLS-ALPN-01| acme
  servers -->|backups| s3
  cp -->|eventos| notif
  cp -->|inferencia opcional| llm
  enduser -->|HTTPS| servers

  classDef person fill:#dbeafe,stroke:#1e40af
  classDef ext fill:#f3f4f6,stroke:#6b7280
```

## 4. C4 — Contenedores y trust boundaries

```mermaid
flowchart TB
  subgraph TB0[TB0 Internet]
    browser[Browser]
    mcpc[Cliente MCP]
    ghw[GitHub webhooks]
  end

  subgraph TB1[TB1 Host control plane]
    caddycp[Caddy :443 usuario caddy<br/>TLS terminación]
    subgraph TB2[TB2 Usuario quadship sin root]
      qsd[quadshipd<br/>API + MCP + worker + SPA]
    end
    pg[(PostgreSQL 17<br/>Quadlet dedicado)]
    reg[(Registry interno)]
    agentcp[quadship-agent root<br/>local]
  end

  subgraph TB3[TB3 Host server gestionado N]
    agentn[quadship-agent root]
    caddyn[Caddy :80/:443 usuario caddy]
    subgraph TB4[TB4 Usuario Linux por proyecto, rootless]
      app1[Contenedores del proyecto A]
    end
    subgraph TB5[TB5 Usuario Linux por proyecto, rootless]
      app2[Contenedores del proyecto B]
    end
  end

  browser --> caddycp --> qsd
  mcpc --> caddycp
  ghw --> caddycp
  qsd <-->|unix socket + scram| pg
  agentcp -->|gRPC mTLS| qsd
  agentn -->|gRPC mTLS saliente :8443 directo, sin Caddy| qsd
  agentn -->|systemctl --user -M| app1
  agentn -->|systemctl --user -M| app2
  agentn -->|admin API unix socket| caddyn
  caddyn --> app1
  caddyn --> app2
  app1 -.->|pull| reg
```

Trust boundaries (se usan en el DFD del threat model):

| TB | Frontera | Control principal |
|---|---|---|
| TB0→TB1 | Internet → host del control plane | TLS 1.2+ (1.3 preferido), rate limiting, WAF básico en Caddy (límites de tamaño, headers) |
| TB1→TB2 | Caddy → quadshipd | Unix socket o loopback; quadshipd corre sin root y con hardening de systemd (`ProtectSystem=strict`, `NoNewPrivileges`, `CapabilityBoundingSet=`) |
| TB2↔DB | quadshipd ↔ Postgres | Unix socket accesible solo por `quadship`, `scram-sha-256`, usuario de DB con mínimo privilegio, sin superuser |
| TB3→TB1 | agente remoto → control plane | mTLS terminado en `quadshipd` (rustls, :8443 directo), CA propia, certificados de 30 días con rotación automática, revocación en DB |
| TB3 Caddy | Caddy → certificados y admin API | Caddy corre como usuario `caddy` con `CAP_NET_BIND_SERVICE` (sin root), storage 0700, admin API por socket 0600, snippets con allowlist de handlers |
| TB4↔TB5 / TB4→TB1 | proyecto → otros proyectos o servicios del control plane en el mismo host | Default-deny nftables por UID (solo `caddy` y el propio proyecto alcanzan sus puertos); los bindings abren reglas puntuales y usan el forward de pasta `-T` (ADR-0017 §6) |
| TB3→TB4/5 | agente → workloads | Usuarios Linux distintos, subuid/subgid disjuntos, cgroups v2, seccomp por defecto de Podman, sin `--privileged` |

## 5. Componentes — Cargo workspace

```
quadship/
├─ Cargo.toml                # [workspace], lints compartidos, perfiles
├─ rust-toolchain.toml       # MSRV fijo
├─ deny.toml                 # cargo-deny: licencias, advisories, bans, sources
├─ crates/
│  ├─ qs-domain/             # entidades, value objects, errores de dominio, máquinas de estado. Sin IO.
│  ├─ qs-app/                # casos de uso, ports (traits), Operation Registry, políticas RBAC
│  ├─ qs-db/                 # adapters sqlx de los repositorios, Unit of Work, migraciones
│  ├─ qs-auth/               # passwords, sesiones, TOTP, WebAuthn, OIDC, API tokens, OAuth AS para MCP
│  ├─ qs-secrets/            # envelope encryption, KEK vía systemd-creds, magic vars, redacción
│  ├─ qs-engine/             # generador Quadlet, traductor compose→Quadlet, comandos del agente (tipos)
│  ├─ qs-build/              # estrategias de build: dockerfile, railpack, static, image
│  ├─ qs-proxy/              # modelo de rutas → JSON de config de Caddy
│  ├─ qs-git/                # providers (github, gitlab, gitea, bitbucket), verificación de webhooks, CI gate
│  ├─ qs-backup/             # estrategias de dump por engine, cliente S3, retención
│  ├─ qs-notify/             # canales de notificación, dispatcher del outbox
│  ├─ qs-worker/             # cola de jobs, scheduler cron, reconciliador
│  ├─ qs-agent/              # daemon del agente (bin: quadship-agent) + protocolo gRPC (proto/)
│  ├─ qs-mcp/                # servidor MCP sobre rmcp; tools derivadas del Operation Registry
│  ├─ qs-llm/                # proveedores LLM BYO-key, plantillas de prompt, redacción, presupuesto
│  ├─ qs-api/                # router axum, DTOs, OpenAPI, SSE/WebSocket, SPA embebida
│  ├─ qs-cli/                # bin: quadship (CLI)
│  └─ qs-server/             # bin: quadshipd — composition root: cablea los adapters en los ports
├─ web/                      # Vue 3 SPA (pnpm)
├─ migrations/               # sqlx migrations (NNNN_descripcion.sql)
├─ deploy/                   # instalador, units de systemd, Quadlets del control plane
├─ fuzz/                     # cargo-fuzz targets
└─ tests/e2e/                # Playwright + escenarios de sistema en VM
```

Reglas de dependencia (las verifica `cargo-deny` con bans por crate + un test de arquitectura):

```mermaid
flowchart BT
  domain[qs-domain]
  app[qs-app] --> domain
  db[qs-db] --> app
  auth[qs-auth] --> app
  secrets[qs-secrets] --> app
  engine[qs-engine] --> app
  build[qs-build] --> app
  proxy[qs-proxy] --> app
  git[qs-git] --> app
  backup[qs-backup] --> app
  notify[qs-notify] --> app
  llm[qs-llm] --> app
  worker[qs-worker] --> app
  api[qs-api] --> app
  mcp[qs-mcp] --> app
  server[qs-server] --> db & auth & secrets & engine & build & proxy & git & backup & notify & llm & worker & api & mcp
  agent[qs-agent] --> engine
  cli[qs-cli] -->|cliente HTTP generado| api
```

- `qs-domain` no depende de ningún crate interno.
- Los adapters dependen de `qs-app` (implementan sus traits) y **nunca entre ellos**.
- Solo `qs-server` conoce todos los adapters (composition root).

## 6. Patrones de diseño (fijos)

| Patrón | Dónde | Regla |
|---|---|---|
| Hexagonal (Ports & Adapters) | Todo el workspace | Los use cases reciben `&dyn Port` o genéricos; nunca un tipo concreto de un adapter |
| Repository | `qs-app::ports::*Repo` ↔ `qs-db` | Un repo por agregado; no hay queries ad-hoc fuera de `qs-db` |
| Unit of Work | `qs-db::Uow` (envuelve `sqlx::Transaction`) | Cambio de estado + auditoría + outbox en la misma transacción |
| Strategy | Build packs, git providers, notifiers, LLM providers, dumpers de backup, provisioners de DB por engine | Trait + registro por `kind`; agregar uno no toca el núcleo |
| Adapter | Caddy, Podman/systemd (a través del agente), S3 | Traducen el modelo de dominio al formato externo |
| State (máquina de estados con enum) | `Deployment`, `Server`, `ApprovalRequest`, `BackupRun` | Las transiciones son funciones puras que devuelven `Result<NewState, DomainError>`; los estados inválidos no se pueden representar |
| Transactional Outbox | `outbox_events` → `qs-notify`, webhooks salientes, SSE | Ningún efecto externo dentro de una transacción |
| Command | Jobs de `qs-worker` (`DeployJob`, `BackupJob`, `ReconcileServerJob`…) | Payload serializable, handler idempotente con clave de idempotencia |
| Reconciler (control loop) | `qs-worker::reconcile` | Estado deseado (DB) vs observado (agente) → diff → comandos; se puede correr infinitas veces |
| Operation Registry | `qs-app::ops` | Cada operación declara `id`, `scopes`, `risk_class`, `input/output` (schemars) → de ahí salen REST, MCP y CLI |
| Newtype / parse-don't-validate | `qs-domain::vo` (`Fqdn`, `Slug`, `EnvKey`, `ImageRef`, `CronExpr`, `GitSha`) | La entrada externa se parsea a value objects en el borde; adentro nunca circula un `String` crudo |

## 7. Data Model (resumen)

Agregados principales (el MER completo y el diccionario están en [design/](design/)):

- **Identidad**: `organizations` 1─N `memberships` N─1 `users`; `teams`, `roles`, `role_permissions`, `resource_grants`; `sessions`, `mfa_factors`, `recovery_codes`, `api_tokens`, `oidc_providers`.
- **Infra**: `servers` 1─N `agent_certificates`; `agent_enrollments`; `wireguard_peers`.
- **Workloads**: `projects` 1─N `environments` 1─N `resources` (supertipo) con subtipos `applications`, `database_instances`, `external_databases` y `service_instances` (herencia por tabla de clase). `database_bindings` une una DB (gestionada o externa) con una app consumidora; sus credenciales viven en `binding_credentials` (par `_a`/`_b`) y las reglas de red en `network_access_rules` ([ADR-0016](adr/0016-database-bindings.md)). Un `resource` tiene N `domains`, `env_vars`, `volumes`, `deployments`, `scheduled_tasks` y `replica_placements`.
- **Git/CI**: `git_providers` 1─N `git_repositories` 1─N `pull_requests` / `issues`; `deployments` 1─N `ci_check_runs`; `preview_environments`.
- **Datos**: `backup_destinations`, `backup_policies` 1─N `backup_runs`.
- **Plataforma**: `jobs`, `outbox_events`, `audit_log` (encadenado por hash, una cadena por org) + `audit_pii` (borrable), `approval_requests`, `mcp_clients`, `mcp_grants`, `llm_providers`, `llm_interactions`, `notification_channels`, `notification_rules`, `encryption_keys`, `metric_samples` (particionada), `deployment_logs` (particionada), `privacy_requests`, `instance_settings`.

### Máquina de estados del deployment

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> waiting_ci: CI gate activo
  queued --> building: sin CI gate
  waiting_ci --> building: required checks = success
  waiting_ci --> cancelled: check fallido / timeout / push nuevo (reason=superseded)
  building --> deploying: imagen lista (digest fijado)
  building --> failed: error de build
  deploying --> healthy: healthcheck OK en slot nuevo + switch en Caddy
  deploying --> failed: healthcheck KO (slot viejo sigue sirviendo)
  healthy --> superseded: otro deploy pasa a healthy
  healthy --> rolled_back: rollback explícito
  queued --> cancelled: cancel / push nuevo (reason=superseded)
  building --> cancelled
  failed --> [*]
  cancelled --> [*]
  superseded --> [*]
  rolled_back --> [*]
```

### Flujo de deploy con CI gate (modo webhook)

```mermaid
sequenceDiagram
  participant GH as GitHub
  participant API as quadshipd (qs-api/qs-git)
  participant DB as Postgres
  participant W as qs-worker
  participant AG as quadship-agent
  participant C as Caddy
  GH->>API: push (HMAC X-Hub-Signature-256)
  API->>API: verificar firma + idempotencia por delivery id
  API->>DB: deployment(queued→waiting_ci) + audit + outbox (1 tx)
  GH->>API: check_suite / workflow_run completed
  API->>GH: GET required checks del SHA (branch protection / ruleset)
  API->>DB: ci_check_runs actualizados, todos success → building
  W->>DB: SKIP LOCKED toma DeployJob
  W->>AG: Build(sha, strategy) como usuario del proyecto
  AG-->>W: image digest + logs (stream)
  W->>AG: PullImage, WriteQuadlet(slot=green), Start
  AG-->>W: healthcheck OK
  W->>AG: Caddy: upstream → green (admin API)
  W->>AG: Stop slot blue (tras drain)
  W->>DB: deployment healthy + audit + outbox
```

Modo Action/OIDC: el último step del workflow llama `POST /api/v1/deployments` con un ID token de GitHub OIDC (`aud` = URL canónica de la instancia). QuadShip valida la firma contra el JWKS de GitHub, verifica `repository`, `ref`, `workflow_ref`, `job_workflow_ref` y `environment` contra la *trust policy* de la app, exige que el claim `sha` sea el SHA a desplegar y rechaza `jti` repetidos (ADR-0017 §5). Como el workflow ya pasó, el deploy entra directo en `building`.

## 8. API Contracts

Base `/api/v1`, JSON, errores [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) (`application/problem+json`), paginación por cursor (`?cursor=&limit=` con máximo 100), `Idempotency-Key` obligatorio en los POST que crean deploys, backups o restores. El spec OpenAPI se sirve en `/api/v1/openapi.json` y queda versionado en el repo.

| Método | Path | Scope | Risk | Respuesta | Errores |
|---|---|---|---|---|---|
| POST | `/auth/login` | — | — | 200 `{mfa_required}` o cookie de sesión | 401 genérico, 429 |
| POST | `/auth/mfa/verify` | sesión parcial | — | 204 + cookie | 401, 429 |
| GET | `/servers` | `server:read` | read | `{items:[Server], next_cursor}` | 401, 403 |
| POST | `/servers/enrollments` | `server:write` | write | `{token, expires_at, install_cmd}` (el token se muestra una sola vez) | 403 |
| GET | `/projects/{id}/environments` | `project:read` | read | `[Environment]` | 404 (también cuando no hay acceso: no se filtra la existencia) |
| POST | `/applications` | `app:write` | write | 201 `Application` | 400 problem con `errors[]`, 409 |
| POST | `/applications/{id}/deployments` | `app:deploy` | write | 202 `{deployment_id, status}` | 409 deploy en curso, 422 |
| POST | `/deployments/{id}/rollback` | `app:deploy` | destructive | 202 | 409 |
| GET | `/deployments/{id}/logs` | `app:read` | read | `text/event-stream` (SSE) | 404 |
| PUT | `/resources/{id}/env/{key}` | `env:write` | write | 204 (los secrets nunca se devuelven) | 400 |
| DELETE | `/resources/{id}` | `resource:delete` | destructive | 202 `{approval_request_id}` cuando el actor es MCP; 204 cuando es humano con MFA reciente | 403, 409 |
| POST | `/databases/{id}/backups` | `backup:write` | write | 202 | 409 |
| POST | `/backups/{id}/restore` | `backup:restore` | destructive | 202 | 409, 422 checksum |
| POST | `/databases/{id}/bindings` | `database:bind` + `app:write` | write | 201 `Binding` (las credenciales no se devuelven) | 409 colisión de variables, 422 engine sin RBAC sin `accept_weak_isolation` |
| POST | `/bindings/{id}/rotate` | `database:bind` | write | 202 | 409 rotación en curso |
| DELETE | `/bindings/{id}` | `database:bind` | destructive | 202/204 (misma regla que DELETE de recurso) | 403 |
| POST | `/external-databases` | `database:write` | write | 201 + resultado del test de conexión | 422 conexión fallida |
| GET | `/approvals?status=pending` | `approval:read` | read | `[ApprovalRequest]` | — |
| POST | `/approvals/{id}/decision` | `approval:decide` + MFA reciente | critical | 204 | 403, 409 expirada |
| POST | `/webhooks/github` | firma HMAC | — | 202 | 401 firma inválida, 409 delivery duplicado |
| GET | `/audit` | `audit:read` | read | `[AuditEntry]` | 403 |

El listado completo de operaciones sale del Operation Registry. Ver la matriz en [requirements/functional.md](requirements/functional.md) §API/MCP.

**MCP**: endpoint `/mcp` (Streamable HTTP). Auth con OAuth 2.1 (authorization code + PKCE; QuadShip es el Authorization Server y publica `/.well-known/oauth-authorization-server` y `/.well-known/oauth-protected-resource`) o con un PAT como bearer para clientes headless. Las tools se llaman igual que el `id` de la operación (`deployments.create`, `resources.delete`…). Política por `risk_class`: `read` y `write` se ejecutan si el scope lo permite; `destructive` crea un `approval_request`; `critical` (revelar secrets, abrir terminal, decidir aprobaciones) **no se expone por MCP**. Además, el *gate de huella de runtime* pide aprobación para un `deployments.create` de un actor MCP cuando cambió lo que va a correr (imagen, comandos, compose, cron, variables o bindings) desde el último deploy autorizado por un humano ([ADR-0017](adr/0017-endurecimiento-post-revision.md)).

**Agente (gRPC, `proto/agent.proto`)**: `rpc Connect(stream AgentEvent) returns (stream ControlCommand)`. Los comandos forman un conjunto cerrado: `EnsureProjectUser`, `WriteQuadletUnits`, `SystemdAction`, `PullImage`, `BuildImage`, `CaddyApplyConfig`, `StreamLogs`, `ExecSession`, `RunDump`, `RunRestore`, `DbProvision`, `FirewallApply`, `CollectMetrics`, `ConfigureWireGuard`, `SelfUpdate`. No existe un comando "ejecutar shell". El agente **re-valida cada comando por su cuenta** (usuarios `qs-p-*`, units sin opciones privilegiadas, schema restringido para Caddy) y verifica `SelfUpdate` contra una identidad cosign pinneada en el host, de modo que un control plane comprometido no obtiene root (ADR-0017 §3).

## 9. Integration Map

| Externo | Uso | Modo de falla | Mitigación |
|---|---|---|---|
| GitHub (App, REST/GraphQL, webhooks, OIDC) | Repos, push/PR, checks, comentarios, issues, Action de deploy | Webhook perdido, rate limit, outage | Reconciliador que cada 5 min hace polling de los SHAs pendientes; respeta `X-RateLimit-*`; dedup por `X-GitHub-Delivery` |
| GitLab / Gitea / Bitbucket | Ídem (M5) | Ídem | La misma interfaz `GitProvider` y los mismos tests de contrato |
| Let's Encrypt / ZeroSSL | Certificados | Rate limits (50 certs/dominio registrado/semana), outage | Caddy cae a ZeroSSL; previews con on-demand TLS + endpoint `ask` que solo aprueba dominios registrados |
| S3 compatible | Backups | Credenciales inválidas, bucket lleno | Prueba de conexión al guardar el destino; la falla dispara una notificación; retención local de 1 backup |
| Registries (Docker Hub, GHCR) | Pull de imágenes | Rate limit de Docker Hub | Credenciales de registry por org; cache en el registry interno |
| Proveedores LLM | Explicaciones (opcional) | Timeout, costo, datos sensibles | Timeout de 30 s, presupuesto mensual, redacción previa, la feature degrada sin romper nada |
| Canales de notificación | Avisos | Webhook caído | Outbox con reintentos exponenciales hasta 24 h y dead-letter visible en la UI |
| DBs externas (RDS, Supabase, Neon, Atlas, etc.) | Bindings de apps a DBs existentes | Red inalcanzable, certificado inválido, credenciales de admin revocadas | Test de conexión al registrar y antes de cada aprovisionamiento; TLS `verify-full`; el binding queda `degraded` y avisa |
| Upstream de templates de Coolify | Catálogo | Cambios de formato | Importación pinneada a un commit, conversión en CI y revisión antes de publicar |

## 10. God Nodes

No aplica todavía (no hay código). Se prevén como críticos: `qs-app::ops` (Operation Registry), `qs-engine::compose` (traductor) y `qs-worker::reconcile`. Cualquier task que los toque exige tests de contrato y fuzzing antes del merge.

## 11. Technical Risks

| Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|
| Alcance de paridad con Coolify en 6 meses con 1 dev | Alta | Alto | Hitos con núcleo en M2, recorte de P2 hacia atrás, catálogo auto-convertido |
| El traductor compose → Quadlet no cubre casos reales (`depends_on` con condiciones, `network_mode`, `extends`) | Alta | Alto | Spike en M1 con el catálogo real, errores explícitos por clave, fuzzing, corpus de regresión |
| Timeout de arranque de systemd (90 s) en el pull de imágenes | Alta | Medio | `PullImage` siempre antes de `Start`; `TimeoutStartSec` configurable en la unit |
| Las redes de Quadlet no se pueden actualizar en caliente | Media | Medio | Nombres de red versionados (`proj-a-net-v2`) y migración blue/green de red |
| Rendimiento de red rootless (pasta) | Media | Medio | Benchmark en M1; opción documentada de red rootful por proyecto |
| Puertos < 1024 en rootless | Baja | Bajo | Caddy (servicio del sistema, usuario `caddy` con `CAP_NET_BIND_SERVICE`) expone 80/443; las apps escuchan en puertos altos de loopback |
| Agente comprometido = root en el host | Baja | Crítico | Comandos cerrados, sin shell, binario firmado, hardening de systemd, cert de corta vida, revocación |
| Control plane comprometido → ejecución en todos los servers | Baja | Crítico | Validación independiente en el agente, identidad de update pinneada localmente, lockdown local; el impacto queda limitado a los usuarios rootless de los proyectos (ADR-0017) |
| Agente MCP con `write` llega a exec cambiando el runtime | Media | Alto | Operaciones de runtime `destructive` + gate de huella de runtime (ADR-0017 §1) |
| Postgres del control plane como SPOF | Media | Alto | Backups automáticos del propio QuadShip (F31); las apps sobreviven sin control plane |
| Rate limits de ACME con muchos previews | Media | Medio | Wildcard por DNS-01 opcional para previews; on-demand con `ask` |
| Prompt injection desde issues/PRs hacia el LLM | Alta | Medio | El LLM no tiene tools (cero agencia), salida solo texto, delimitación del input, redacción ([security/owasp-llm-top10.md](security/owasp-llm-top10.md)) |
| Abuso del MCP por un agente comprometido | Media | Crítico | Scopes, approvals, `critical` no se expone, rate limit por grant, kill switch ([security/owasp-agentic-top10.md](security/owasp-agentic-top10.md)) |
| Un binding filtra datos de otra app (grants mal aplicados por engine) | Media | Alto | Test de aislamiento obligatorio por engine (A no lee B), perfiles de privilegio cerrados, `weak_isolation` explícito |
| Las reglas nftables por UID quedan desincronizadas | Media | Medio | Son una proyección más del reconciliador; test de drift |
| No hay IAST comercial para Rust | Cierta | Bajo | IAST propio por instrumentación ([testing/test-plan.md](testing/test-plan.md) §IAST) |
