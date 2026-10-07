# Diccionario de datos

> Generado desde la misma definición que el [MER](er-model.md). Motor: PostgreSQL 17.
> **Sensibilidad**: `I` interna · `P` pública (dentro de la instancia) · `PII` dato personal · `C` confidencial · `S` secreto cifrado con AES-256-GCM envelope (ADR-0013) · `H` hash (irreversible).
> Los tipos `enum` son tipos `CREATE TYPE … AS ENUM` de Postgres; los valores se listan en la columna de restricciones.

## Índice

- **Identidad y acceso**: [`organizations`](#organizations), [`users`](#users), [`memberships`](#memberships), [`teams`](#teams), [`team_members`](#team_members), [`roles`](#roles), [`role_permissions`](#role_permissions), [`resource_grants`](#resource_grants), [`invitations`](#invitations), [`sessions`](#sessions), [`mfa_factors`](#mfa_factors), [`recovery_codes`](#recovery_codes), [`oidc_providers`](#oidc_providers), [`api_tokens`](#api_tokens), [`privacy_consents`](#privacy_consents), [`privacy_requests`](#privacy_requests)
- **Infraestructura**: [`servers`](#servers), [`agent_enrollments`](#agent_enrollments), [`agent_certificates`](#agent_certificates), [`wireguard_peers`](#wireguard_peers), [`network_access_rules`](#network_access_rules), [`registry_credentials`](#registry_credentials)
- **Workloads**: [`projects`](#projects), [`project_server_users`](#project_server_users), [`environments`](#environments), [`resources`](#resources), [`applications`](#applications), [`database_instances`](#database_instances), [`external_databases`](#external_databases), [`service_instances`](#service_instances), [`service_templates`](#service_templates), [`domains`](#domains), [`certificates`](#certificates), [`env_vars`](#env_vars), [`shared_env_vars`](#shared_env_vars), [`volumes`](#volumes), [`scheduled_tasks`](#scheduled_tasks), [`scheduled_task_runs`](#scheduled_task_runs), [`replica_placements`](#replica_placements)
- **Bindings de bases de datos (F33)**: [`database_bindings`](#database_bindings), [`binding_credentials`](#binding_credentials)
- **Git, CI y deploys**: [`git_providers`](#git_providers), [`git_repositories`](#git_repositories), [`oidc_trust_policies`](#oidc_trust_policies), [`pull_requests`](#pull_requests), [`issues`](#issues), [`deployments`](#deployments), [`deployment_logs`](#deployment_logs), [`ci_check_runs`](#ci_check_runs), [`preview_environments`](#preview_environments), [`oidc_jti_seen`](#oidc_jti_seen), [`webhook_deliveries`](#webhook_deliveries)
- **Backups y notificaciones**: [`backup_destinations`](#backup_destinations), [`backup_policies`](#backup_policies), [`backup_runs`](#backup_runs), [`notification_channels`](#notification_channels), [`notification_rules`](#notification_rules)
- **Plataforma (cola, auditoría, MCP, LLM, cripto)**: [`jobs`](#jobs), [`outbox_events`](#outbox_events), [`audit_log`](#audit_log), [`audit_pii`](#audit_pii), [`audit_checkpoints`](#audit_checkpoints), [`approval_requests`](#approval_requests), [`mcp_clients`](#mcp_clients), [`mcp_grants`](#mcp_grants), [`llm_providers`](#llm_providers), [`llm_interactions`](#llm_interactions), [`encryption_keys`](#encryption_keys), [`terminal_sessions`](#terminal_sessions), [`metric_samples`](#metric_samples), [`instance_settings`](#instance_settings)

## Identidad y acceso

### organizations
Organización (tenant lógico dentro de la instancia).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `name` | `text` | NO | — | 1-100 chars | I |
| `slug` | `citext` | NO | — | UNIQUE; ^[a-z0-9-]{2,40}$ | I |
| `require_mfa` | `boolean` | NO | false | — | I |
| `four_eyes_approvals` | `boolean` | NO | false | RF-202 | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### users
Usuario humano del panel.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `email` | `citext` | NO | — | UNIQUE; formato RFC 5322 simplificado | PII |
| `display_name` | `text` | YES | — | ≤ 100 | PII |
| `password_hash` | `text` | YES | — | argon2id PHC; NULL si solo SSO | H |
| `status` | `user_status` | NO | 'active' | enum: active, disabled, deleted | I |
| `email_verified_at` | `timestamptz` | YES | — | — | I |
| `last_login_at` | `timestamptz` | YES | — | — | I |
| `locale` | `text` | NO | 'es' | es | en | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### memberships
Pertenencia de un usuario a una org con un rol a nivel org.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `role_id` | `uuid` | NO | — | FK → roles.id ON DELETE RESTRICT | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

Restricciones de tabla: UNIQUE (organization_id, user_id).

### teams
Equipo dentro de una org.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | UNIQUE (organization_id, name) | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### team_members
Usuarios de un equipo.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `team_id` | `uuid` | NO | — | FK → teams.id ON DELETE CASCADE | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

Restricciones de tabla: PK (team_id, user_id).

### roles
Rol (built-in con organization_id NULL o custom por org).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | YES | — | FK → organizations.id; NULL = built-in | I |
| `name` | `text` | NO | — | UNIQUE (organization_id, name) | I |
| `is_builtin` | `boolean` | NO | false | los built-in son inmutables (trigger) | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### role_permissions
Permisos `recurso:acción` de un rol.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `role_id` | `uuid` | NO | — | FK → roles.id ON DELETE CASCADE | I |
| `permission` | `text` | NO | — | ^[a-z_]+:[a-z_]+$; PK (role_id, permission) | I |

### resource_grants
Rol de un equipo sobre un alcance (org, proyecto o entorno).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `team_id` | `uuid` | NO | — | FK → teams.id ON DELETE CASCADE | I |
| `role_id` | `uuid` | NO | — | FK → roles.id ON DELETE RESTRICT | I |
| `scope_type` | `grant_scope` | NO | — | enum: organization, project, environment | I |
| `scope_id` | `uuid` | NO | — | id del alcance (validado por trigger) | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### invitations
Invitación por email.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `email` | `citext` | NO | — | — | PII |
| `role_id` | `uuid` | NO | — | FK → roles.id ON DELETE RESTRICT | I |
| `token_hash` | `bytea` | NO | — | SHA-256 del token; UNIQUE | H |
| `expires_at` | `timestamptz` | NO | now()+72h | — | I |
| `accepted_at` | `timestamptz` | YES | — | — | I |
| `invited_by` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### sessions
Sesión de navegador.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `token_hash` | `bytea` | NO | — | SHA-256 de 256 bits aleatorios; UNIQUE | H |
| `ip` | `inet` | NO | — | — | PII |
| `user_agent` | `text` | YES | — | truncado a 512 | PII |
| `mfa_verified_at` | `timestamptz` | YES | — | para step-up (RF-016) | I |
| `expires_at` | `timestamptz` | NO | — | absoluto 12 h | I |
| `last_seen_at` | `timestamptz` | NO | now() | inactividad 2 h | I |
| `revoked_at` | `timestamptz` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### mfa_factors
Factores MFA.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `kind` | `mfa_kind` | NO | — | enum: totp, webauthn | I |
| `totp_secret_enc` | `bytea` | YES | — | solo totp | S |
| `totp_last_step` | `bigint` | YES | — | anti-replay | I |
| `webauthn_credential_id` | `bytea` | YES | — | UNIQUE | I |
| `webauthn_public_key` | `bytea` | YES | — | COSE | I |
| `sign_count` | `bigint` | YES | — | — | I |
| `label` | `text` | YES | — | — | I |
| `last_used_at` | `timestamptz` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### recovery_codes
Códigos de recuperación (10 por usuario).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `code_hash` | `text` | NO | — | argon2id | H |
| `used_at` | `timestamptz` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### oidc_providers
Proveedor SSO OIDC por org.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `issuer` | `text` | NO | — | URL https validada (anti-SSRF) | I |
| `client_id` | `text` | NO | — | — | I |
| `client_secret_enc` | `bytea` | NO | — | — | S |
| `allowed_email_domains` | `text[]` | NO | '{}' | — | I |
| `jit_provisioning` | `boolean` | NO | false | — | I |
| `default_role_id` | `uuid` | NO | — | FK → roles.id ON DELETE RESTRICT | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### api_tokens
Personal Access Tokens (`qs_pat_`).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | — | I |
| `prefix` | `text` | NO | — | primeros 8 chars para identificarlo | I |
| `token_hash` | `bytea` | NO | — | SHA-256; UNIQUE | H |
| `scopes` | `text[]` | NO | — | subconjunto de los permisos del usuario | I |
| `expires_at` | `timestamptz` | NO | — | ≤ 1 año | I |
| `last_used_at` | `timestamptz` | YES | — | — | I |
| `last_used_ip` | `inet` | YES | — | — | PII |
| `revoked_at` | `timestamptz` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### privacy_consents
Aceptación del aviso de privacidad del operador.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `notice_version` | `text` | NO | — | — | I |
| `accepted_at` | `timestamptz` | NO | now() | — | I |
| `ip` | `inet` | NO | — | — | PII |

### privacy_requests
Solicitudes de export/supresión (RL-003/004).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `user_id` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `kind` | `privacy_kind` | NO | — | enum: export, erasure | I |
| `status` | `privacy_status` | NO | 'pending' | enum: pending, approved, completed, rejected | I |
| `due_at` | `timestamptz` | NO | — | plazo legal más corto aplicable | I |
| `completed_at` | `timestamptz` | YES | — | — | I |
| `artifact_ref` | `text` | YES | — | ruta del ZIP cifrado (export) | C |
| `created_at` | `timestamptz` | NO | now() | — | I |

## Infraestructura

### servers
Host gestionado con agente.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | UNIQUE (organization_id, name) | I |
| `hostname` | `text` | NO | — | — | I |
| `public_ipv4` | `inet` | YES | — | — | I |
| `public_ipv6` | `inet` | YES | — | — | I |
| `wireguard_ip` | `inet` | YES | — | UNIQUE | I |
| `wildcard_domain` | `text` | YES | — | para dominios automáticos | I |
| `status` | `server_status` | NO | 'pending' | enum: pending, online, degraded, offline, revoked | I |
| `is_build_server` | `boolean` | NO | false | — | I |
| `agent_version` | `text` | YES | — | semver | I |
| `os_info` | `jsonb` | YES | — | distro, kernel, podman, caddy | I |
| `machine_id_hash` | `bytea` | YES | — | binding del cert al host (CA-25) | H |
| `last_seen_at` | `timestamptz` | YES | — | — | I |
| `labels` | `jsonb` | NO | '{}' | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### agent_enrollments
Token de enrolamiento de un solo uso.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `server_id` | `uuid` | NO | — | FK → servers.id ON DELETE CASCADE | I |
| `token_hash` | `bytea` | NO | — | SHA-256; UNIQUE | H |
| `expires_at` | `timestamptz` | NO | now()+1h | — | I |
| `used_at` | `timestamptz` | YES | — | — | I |
| `created_by` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### agent_certificates
Certificados de cliente emitidos a agentes.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `server_id` | `uuid` | NO | — | FK → servers.id ON DELETE CASCADE | I |
| `serial` | `numeric(40)` | NO | — | UNIQUE | I |
| `fingerprint_sha256` | `bytea` | NO | — | UNIQUE | I |
| `not_before` | `timestamptz` | NO | — | — | I |
| `not_after` | `timestamptz` | NO | — | 30 días | I |
| `revoked_at` | `timestamptz` | YES | — | CRL | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### wireguard_peers
Pares de la malla WireGuard.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `server_id` | `uuid` | NO | — | FK → servers.id ON DELETE CASCADE | I |
| `public_key` | `text` | NO | — | UNIQUE | I |
| `endpoint` | `text` | YES | — | host:puerto | I |
| `allowed_ips` | `cidr[]` | NO | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### network_access_rules
Reglas nftables proyectadas por bindings y clustering.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `server_id` | `uuid` | NO | — | FK → servers.id ON DELETE CASCADE | I |
| `source_kind` | `access_source` | NO | — | enum: project_uid, wireguard_peer | I |
| `source_ref` | `text` | NO | — | UID o clave pública del peer | I |
| `dest_port` | `integer` | NO | — | 1-65535 | I |
| `proto` | `text` | NO | 'tcp' | tcp | udp | I |
| `binding_id` | `uuid` | YES | — | FK → database_bindings.id ON DELETE CASCADE; dueño de la regla | I |
| `replica_placement_id` | `uuid` | YES | — | FK → replica_placements.id ON DELETE CASCADE | I |
| `applied_at` | `timestamptz` | YES | — | último apply confirmado por el agente | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### registry_credentials
Credenciales de registries privados por org.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `registry` | `text` | NO | — | host | I |
| `username` | `text` | NO | — | — | C |
| `password_enc` | `bytea` | NO | — | — | S |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

## Workloads

### projects
Agrupa entornos; tiene un usuario Linux por server.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | — | I |
| `slug` | `text` | NO | — | UNIQUE (organization_id, slug) | I |
| `description` | `text` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### project_server_users
Usuario Linux rootless del proyecto en cada server.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `project_id` | `uuid` | NO | — | FK → projects.id ON DELETE RESTRICT | I |
| `server_id` | `uuid` | NO | — | FK → servers.id ON DELETE RESTRICT | I |
| `linux_user` | `text` | NO | — | qs-p-<slug> | I |
| `uid` | `integer` | NO | — | UNIQUE (server_id, uid) | I |
| `subuid_start` | `bigint` | NO | — | rango disjunto por server | I |
| `subuid_count` | `integer` | NO | 65536 | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

Restricciones de tabla: PK (project_id, server_id).

### environments
Entorno de un proyecto.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `project_id` | `uuid` | NO | — | FK → projects.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | UNIQUE (project_id, name) | I |
| `kind` | `env_kind` | NO | — | enum: production, staging, preview, custom | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### resources
Supertipo de todo lo desplegable (herencia por tabla de clase).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `environment_id` | `uuid` | NO | — | FK → environments.id ON DELETE RESTRICT | I |
| `server_id` | `uuid` | YES | — | FK → servers.id ON DELETE RESTRICT; NULL si es externa o con réplicas | I |
| `kind` | `resource_kind` | NO | — | enum: application, database, external_database, service | I |
| `name` | `text` | NO | — | — | I |
| `slug` | `text` | NO | — | UNIQUE (environment_id, slug) | I |
| `status` | `resource_status` | NO | 'created' | enum: created, running, degraded, stopped, failed, deleting | I |
| `tags` | `text[]` | NO | '{}' | — | I |
| `runtime_fingerprint` | `bytea` | YES | — | SHA-256 de lo que determina qué corre y con qué secrets (ADR-0017) | H |
| `cpu_limit` | `numeric(5,2)` | YES | — | vCPU | I |
| `memory_limit_mb` | `integer` | YES | — | — | I |
| `pids_limit` | `integer` | NO | 4096 | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### applications
Subtipo: aplicación.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `resource_id` | `uuid` | NO | — | PK, FK → resources.id ON DELETE CASCADE | I |
| `source_kind` | `app_source` | NO | — | enum: git, image, dockerfile, compose | I |
| `git_repository_id` | `uuid` | YES | — | FK → git_repositories.id ON DELETE SET NULL | I |
| `branch` | `text` | YES | — | — | I |
| `base_directory` | `text` | NO | '/' | sin '..' | I |
| `build_pack` | `build_pack` | YES | — | enum: dockerfile, railpack, static, image | I |
| `dockerfile_path` | `text` | YES | — | — | I |
| `dockerfile_inline` | `text` | YES | — | — | I |
| `image_ref` | `text` | YES | — | validado como ImageRef | I |
| `compose_spec` | `text` | YES | — | ≤ 1 MiB | I |
| `install_cmd` | `text` | YES | — | — | I |
| `build_cmd` | `text` | YES | — | — | I |
| `start_cmd` | `text` | YES | — | — | I |
| `ports_exposed` | `integer[]` | NO | '{}' | — | I |
| `watch_paths` | `text[]` | NO | '{}' | — | I |
| `health_check` | `jsonb` | YES | — | http|tcp|cmd | I |
| `pre_deploy_cmd` | `text` | YES | — | — | I |
| `post_deploy_cmd` | `text` | YES | — | — | I |
| `auto_deploy` | `boolean` | NO | true | — | I |
| `ci_gate_mode` | `ci_gate` | NO | 'off' | enum: off, webhook, action | I |
| `require_checks` | `boolean` | NO | false | RF-102 | I |
| `ci_timeout_min` | `integer` | NO | 60 | — | I |
| `preview_enabled` | `boolean` | NO | false | — | I |
| `preview_url_template` | `text` | NO | '{{pr_id}}.{{domain}}' | — | I |
| `allow_public_pr_previews` | `boolean` | NO | false | — | I |
| `replicas` | `integer` | NO | 1 | ≥ 1 | I |
| `placement` | `jsonb` | YES | — | explicit | spread | I |
| `drain_seconds` | `integer` | NO | 30 | — | I |

### database_instances
Subtipo: DB gestionada.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `resource_id` | `uuid` | NO | — | PK, FK → resources.id ON DELETE CASCADE | I |
| `engine` | `db_engine` | NO | — | enum: postgresql, mysql, mariadb, mongodb, redis, keydb, dragonfly, clickhouse, qdrant, weaviate, milvus, chroma | I |
| `version` | `text` | NO | — | — | I |
| `image_ref` | `text` | NO | — | — | I |
| `admin_user` | `text` | NO | — | — | C |
| `admin_password_enc` | `bytea` | NO | — | — | S |
| `extensions` | `text[]` | NO | '{}' | ej. pgvector | I |
| `is_public` | `boolean` | NO | false | — | I |
| `public_port` | `integer` | YES | — | — | I |
| `ip_allowlist` | `cidr[]` | NO | '{}' | — | I |
| `tls_enabled` | `boolean` | NO | false | — | I |
| `custom_config` | `text` | YES | — | — | I |
| `internal_port` | `integer` | NO | — | — | I |

### external_databases
Subtipo: DB no gestionada (F33).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `resource_id` | `uuid` | NO | — | PK, FK → resources.id ON DELETE CASCADE | I |
| `engine` | `db_engine` | NO | — | mismo enum | I |
| `host` | `text` | NO | — | — | C |
| `port` | `integer` | NO | — | — | I |
| `tls_mode` | `tls_mode` | NO | 'verify_full' | enum: disable, require, verify_ca, verify_full | I |
| `ca_cert_pem` | `text` | YES | — | — | I |
| `admin_user` | `text` | YES | — | si es NULL, no hay aprovisionamiento por binding | C |
| `admin_password_enc` | `bytea` | YES | — | nunca se inyecta en apps | S |
| `app_user` | `text` | YES | — | credencial de aplicación no-admin para weak_isolation | C |
| `app_password_enc` | `bytea` | YES | — | — | S |
| `default_database` | `text` | YES | — | — | I |
| `last_check_at` | `timestamptz` | YES | — | — | I |
| `last_check_result` | `jsonb` | YES | — | latencia, versión, tls | I |

### service_instances
Subtipo: servicio one-click.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `resource_id` | `uuid` | NO | — | PK, FK → resources.id ON DELETE CASCADE | I |
| `template_id` | `uuid` | NO | — | FK → service_templates.id ON DELETE RESTRICT | I |
| `template_version` | `text` | NO | — | — | I |
| `compose_spec` | `text` | NO | — | copia resuelta | I |

### service_templates
Catálogo (importado de Coolify o custom).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | YES | — | NULL = global | I |
| `slug` | `text` | NO | — | UNIQUE (organization_id, slug, version) | I |
| `name` | `text` | NO | — | — | P |
| `version` | `text` | NO | — | — | P |
| `category` | `text` | NO | — | — | P |
| `compose_spec` | `text` | NO | — | — | P |
| `source` | `template_source` | NO | — | enum: coolify, quadship, custom | P |
| `upstream_ref` | `text` | YES | — | commit pinneado | P |
| `software_license` | `text` | YES | — | licencia del software desplegado (RL-023) | P |
| `status` | `template_status` | NO | 'draft' | enum: draft, published, unsupported | P |
| `unsupported_reason` | `text` | YES | — | — | P |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### domains
Dominio servido por Caddy.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE CASCADE | I |
| `fqdn` | `text` | NO | — | UNIQUE (fqdn, path_prefix) global (RF-085) | I |
| `path_prefix` | `text` | NO | '/' | — | I |
| `target_port` | `integer` | NO | — | — | I |
| `is_primary` | `boolean` | NO | false | — | I |
| `www_redirect` | `www_redirect` | NO | 'none' | enum: none, to_www, to_apex | I |
| `tls_mode` | `domain_tls` | NO | 'acme' | enum: acme, acme_dns, on_demand, custom, none | I |
| `basic_auth_user` | `text` | YES | — | — | C |
| `basic_auth_hash` | `text` | YES | — | bcrypt (formato Caddy) | H |
| `ip_allowlist` | `cidr[]` | NO | '{}' | — | I |
| `custom_caddy_snippet` | `text` | YES | — | validado con caddy adapt | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### certificates
Certificados custom o metadatos de los ACME.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `domain_id` | `uuid` | YES | — | FK → domains.id ON DELETE CASCADE | I |
| `subject` | `text` | NO | — | — | I |
| `issuer` | `text` | NO | — | — | I |
| `not_before` | `timestamptz` | NO | — | — | I |
| `not_after` | `timestamptz` | NO | — | alerta < 14 días | I |
| `source` | `cert_source` | NO | — | enum: acme, custom, internal_ca | I |
| `cert_pem` | `text` | YES | — | solo custom | I |
| `key_enc` | `bytea` | YES | — | solo custom | S |
| `fingerprint_sha256` | `bytea` | NO | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### env_vars
Variables de un recurso.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE CASCADE | I |
| `key` | `text` | NO | — | ^[A-Za-z_][A-Za-z0-9_]{0,254}$ | I |
| `value_enc` | `bytea` | NO | — | siempre cifrado; is_secret controla la exposición | S |
| `is_secret` | `boolean` | NO | false | — | I |
| `is_build_time` | `boolean` | NO | false | — | I |
| `is_preview` | `boolean` | NO | false | — | I |
| `is_literal` | `boolean` | NO | false | — | I |
| `no_clone` | `boolean` | NO | false | RF-311 | I |
| `as_file` | `boolean` | NO | false | Podman secret (RF-143) | I |
| `source_binding_id` | `uuid` | YES | — | FK → database_bindings.id ON DELETE CASCADE; gestionada por el binding | I |
| `updated_by` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

Restricciones de tabla: UNIQUE (resource_id, key, is_preview).

### shared_env_vars
Variables compartidas por org, proyecto o entorno.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `scope_type` | `grant_scope` | NO | — | — | I |
| `scope_id` | `uuid` | NO | — | — | I |
| `key` | `text` | NO | — | — | I |
| `value_enc` | `bytea` | NO | — | — | S |
| `is_secret` | `boolean` | NO | false | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### volumes
Almacenamiento persistente.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE RESTRICT | I |
| `name` | `text` | NO | — | — | I |
| `kind` | `volume_kind` | NO | — | enum: named, bind, file | I |
| `mount_path` | `text` | NO | — | absoluto | I |
| `host_path` | `text` | YES | — | solo bind; dentro de /home/qs-p-<slug>/data/ (RF-291) | I |
| `file_content_enc` | `bytea` | YES | — | solo file | S |
| `read_only` | `boolean` | NO | false | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### scheduled_tasks
Cron en contenedor (timer de systemd).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | — | I |
| `command` | `text` | NO | — | se pasa como argv, sin shell salvo que el usuario lo pida explícitamente dentro de su contenedor | I |
| `cron` | `text` | NO | — | CronExpr validado | I |
| `container` | `text` | YES | — | servicio objetivo (compose) | I |
| `timeout_s` | `integer` | NO | 3600 | — | I |
| `enabled` | `boolean` | NO | true | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### scheduled_task_runs
Ejecuciones de tareas.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `task_id` | `uuid` | NO | — | FK → scheduled_tasks.id ON DELETE CASCADE | I |
| `status` | `run_status` | NO | — | enum: running, success, failed, timeout | I |
| `started_at` | `timestamptz` | NO | — | — | I |
| `finished_at` | `timestamptz` | YES | — | — | I |
| `exit_code` | `integer` | YES | — | — | I |
| `output_tail` | `text` | YES | — | últimos 8 KiB, redactado | C |

### replica_placements
Réplicas de una app en servers (clustering).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `application_id` | `uuid` | NO | — | FK → applications.resource_id ON DELETE CASCADE | I |
| `server_id` | `uuid` | NO | — | FK → servers.id ON DELETE RESTRICT | I |
| `replica_index` | `integer` | NO | — | UNIQUE (application_id, replica_index) | I |
| `slot` | `slot` | NO | 'blue' | enum: blue, green | I |
| `status` | `resource_status` | NO | — | — | I |
| `host_port` | `integer` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

## Bindings de bases de datos (F33)

### database_bindings
Vínculo app ↔ DB (gestionada o externa).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `database_resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE RESTRICT (kind database|external_database) | I |
| `consumer_resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE RESTRICT (kind application|service); resources.delete revoca antes los bindings | I |
| `privilege_profile` | `db_privilege` | NO | — | enum: read_only, read_write, owner, custom | I |
| `custom_grants` | `jsonb` | YES | — | validado contra allowlist por engine | I |
| `namespace` | `text` | NO | — | database/schema/prefijo/colección; ^qs_[a-z2-7]{16}$ | I |
| `owner_role` | `text` | NO | — | rol NOLOGIN dueño (Postgres) o equivalente | I |
| `active_slot` | `cred_slot` | NO | 'a' | enum: a, b | I |
| `env_prefix` | `text` | NO | '' | — | I |
| `env_mapping` | `jsonb` | NO | — | nombres de variables | I |
| `network_path` | `network_path` | NO | — | enum: container_dns, host_loopback, wireguard, external | I |
| `isolation` | `isolation` | NO | 'strong' | enum: strong, weak_isolation | I |
| `weak_accepted_by` | `uuid` | YES | — | humano que aceptó la excepción weak_isolation (auditado) | I |
| `status` | `binding_status` | NO | 'provisioning' | enum: provisioning, active, rotating, degraded, failed, revoking | I |
| `rotation_interval_days` | `integer` | YES | — | — | I |
| `last_rotated_at` | `timestamptz` | YES | — | — | I |
| `created_by` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

Restricciones de tabla: UNIQUE (database_resource_id, consumer_resource_id); CHECK misma organización (trigger).

### binding_credentials
Par de credenciales alternadas por binding.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `binding_id` | `uuid` | NO | — | FK → database_bindings.id ON DELETE CASCADE | I |
| `slot` | `cred_slot` | NO | — | PK (binding_id, slot) | I |
| `db_user` | `text` | NO | — | <namespace>_<slot> (≤ 21 caracteres) | I |
| `password_enc` | `bytea` | NO | — | — | S |
| `enabled` | `boolean` | NO | — | — | I |
| `rotated_at` | `timestamptz` | NO | now() | — | I |

## Git, CI y deploys

### git_providers
Conexión a GitHub App / GitLab / Gitea / Bitbucket.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `kind` | `git_kind` | NO | — | enum: github, gitlab, gitea, bitbucket, generic | I |
| `name` | `text` | NO | — | — | I |
| `base_url` | `text` | NO | — | validada anti-SSRF | I |
| `app_id` | `text` | YES | — | GitHub App | I |
| `client_id` | `text` | YES | — | — | I |
| `client_secret_enc` | `bytea` | YES | — | — | S |
| `private_key_enc` | `bytea` | YES | — | — | S |
| `webhook_secret_enc` | `bytea` | NO | — | HMAC | S |
| `installation_id` | `text` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### git_repositories
Repo accesible por un provider.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `git_provider_id` | `uuid` | NO | — | FK → git_providers.id ON DELETE CASCADE | I |
| `external_id` | `text` | NO | — | UNIQUE (git_provider_id, external_id) | I |
| `full_name` | `text` | NO | — | owner/repo | I |
| `default_branch` | `text` | NO | — | — | I |
| `is_private` | `boolean` | NO | — | — | I |
| `deploy_key_enc` | `bytea` | YES | — | — | S |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### oidc_trust_policies
Política para el modo Action/OIDC (ADR-0008).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `application_id` | `uuid` | NO | — | FK → applications.resource_id ON DELETE CASCADE | I |
| `issuer` | `text` | NO | 'https://token.actions.githubusercontent.com' | — | I |
| `repository` | `text` | NO | — | owner/repo exacto | I |
| `ref_pattern` | `text` | NO | — | ej. refs/heads/main | I |
| `environment` | `text` | YES | — | — | I |
| `workflow_ref_pattern` | `text` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### pull_requests
PRs cacheados.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `git_repository_id` | `uuid` | NO | — | FK → git_repositories.id ON DELETE CASCADE | I |
| `number` | `integer` | NO | — | UNIQUE (git_repository_id, number) | I |
| `title` | `text` | NO | — | — | I |
| `author_login` | `text` | NO | — | — | PII |
| `head_sha` | `char(40)` | NO | — | — | I |
| `head_ref` | `text` | NO | — | — | I |
| `state` | `pr_state` | NO | — | enum: open, closed, merged | I |
| `is_fork` | `boolean` | NO | — | — | I |
| `author_association` | `text` | NO | — | OWNER, MEMBER, COLLABORATOR… | I |
| `url` | `text` | NO | — | — | I |
| `synced_at` | `timestamptz` | NO | — | — | I |

### issues
Issues cacheados (F22).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `git_repository_id` | `uuid` | NO | — | FK → git_repositories.id ON DELETE CASCADE | I |
| `number` | `integer` | NO | — | UNIQUE (git_repository_id, number) | I |
| `title` | `text` | NO | — | — | I |
| `state` | `text` | NO | — | — | I |
| `labels` | `text[]` | NO | '{}' | — | I |
| `author_login` | `text` | NO | — | — | PII |
| `body_excerpt` | `text` | YES | — | ≤ 4 KiB; dato no confiable | I |
| `url` | `text` | NO | — | — | I |
| `synced_at` | `timestamptz` | NO | — | — | I |

### deployments
Intento de deploy (máquina de estados).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE CASCADE | I |
| `trigger` | `deploy_trigger` | NO | — | enum: manual, push, pull_request, api, mcp, rollback, ci_action, webhook, schedule | I |
| `status` | `deploy_status` | NO | 'queued' | enum: queued, waiting_ci, building, deploying, healthy, failed, cancelled, superseded, rolled_back | I |
| `commit_sha` | `char(40)` | YES | — | — | I |
| `commit_message` | `text` | YES | — | truncado | I |
| `commit_author` | `text` | YES | — | — | PII |
| `git_ref` | `text` | YES | — | — | I |
| `pull_request_id` | `uuid` | YES | — | FK → pull_requests.id ON DELETE SET NULL | I |
| `image_digest` | `text` | YES | — | sha256:… | I |
| `slot` | `slot` | YES | — | — | I |
| `rollback_of` | `uuid` | YES | — | FK → deployments.id ON DELETE SET NULL | I |
| `actor_type` | `actor_type` | NO | — | enum: user, token, mcp, agent, system, github | I |
| `actor_id` | `uuid` | YES | — | — | I |
| `idempotency_key` | `text` | YES | — | UNIQUE (resource_id, idempotency_key) | I |
| `runtime_fingerprint` | `bytea` | NO | — | huella del recurso al encolar | H |
| `human_authorized` | `boolean` | NO | false | true si lo disparó o aprobó un humano (gate MCP, RF-204) | I |
| `error_summary` | `text` | YES | — | — | I |
| `queued_at` | `timestamptz` | NO | now() | — | I |
| `started_at` | `timestamptz` | YES | — | — | I |
| `finished_at` | `timestamptz` | YES | — | — | I |

### deployment_logs
Líneas de log (particionada por mes).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `bigint` | NO | identity | PK (id, ts) | I |
| `deployment_id` | `uuid` | NO | — | FK → deployments.id ON DELETE CASCADE | I |
| `seq` | `integer` | NO | — | orden | I |
| `ts` | `timestamptz` | NO | — | clave de partición | I |
| `stream` | `log_stream` | NO | — | enum: stdout, stderr, system | I |
| `line` | `text` | NO | — | redactado, ≤ 8 KiB | C |

### ci_check_runs
Estado de checks requeridos por deploy.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `deployment_id` | `uuid` | NO | — | FK → deployments.id ON DELETE CASCADE | I |
| `provider_check_id` | `text` | NO | — | — | I |
| `name` | `text` | NO | — | — | I |
| `required` | `boolean` | NO | — | — | I |
| `status` | `text` | NO | — | queued | in_progress | completed | I |
| `conclusion` | `text` | YES | — | success | failure | … | I |
| `details_url` | `text` | YES | — | — | I |
| `updated_at` | `timestamptz` | NO | now() | — | I |

### preview_environments
Preview por PR.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `application_id` | `uuid` | NO | — | FK → applications.resource_id ON DELETE CASCADE | I |
| `pull_request_id` | `uuid` | NO | — | FK → pull_requests.id ON DELETE CASCADE | I |
| `domain` | `text` | NO | — | — | I |
| `status` | `resource_status` | NO | — | — | I |
| `last_deployment_id` | `uuid` | YES | — | FK → deployments.id ON DELETE SET NULL | I |
| `comment_id` | `text` | YES | — | comentario en el PR | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### oidc_jti_seen
Anti-replay de tokens OIDC de GitHub Actions (RF-104).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `jti` | `text` | NO | — | PK | I |
| `expires_at` | `timestamptz` | NO | — | se purga al vencer | I |

### webhook_deliveries
Dedup de webhooks entrantes (ventana de 7 días).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `provider_delivery_id` | `text` | NO | — | PK | I |
| `git_provider_id` | `uuid` | NO | — | FK → git_providers.id ON DELETE CASCADE | I |
| `event` | `text` | NO | — | — | I |
| `received_at` | `timestamptz` | NO | now() | — | I |

## Backups y notificaciones

### backup_destinations
Destino S3 compatible.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | — | I |
| `endpoint` | `text` | NO | — | validado anti-SSRF | I |
| `region` | `text` | YES | — | — | I |
| `bucket` | `text` | NO | — | — | I |
| `path_prefix` | `text` | NO | '' | — | I |
| `access_key_enc` | `bytea` | NO | — | — | S |
| `secret_key_enc` | `bytea` | NO | — | — | S |
| `age_recipient` | `text` | NO | — | clave pública age de la org | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### backup_policies
Programación de backups por recurso.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE CASCADE | I |
| `destination_id` | `uuid` | YES | — | FK → backup_destinations.id ON DELETE RESTRICT; NULL = solo local | I |
| `scope` | `backup_scope` | NO | — | enum: database, volumes | I |
| `cron` | `text` | NO | — | — | I |
| `retention_count` | `integer` | YES | — | — | I |
| `retention_days` | `integer` | YES | — | — | I |
| `test_restore_cron` | `text` | YES | — | RF-135 | I |
| `enabled` | `boolean` | NO | true | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### backup_runs
Ejecuciones de backup.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `policy_id` | `uuid` | YES | — | FK → backup_policies.id ON DELETE SET NULL | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE CASCADE | I |
| `status` | `run_status` | NO | — | — | I |
| `started_at` | `timestamptz` | NO | — | — | I |
| `finished_at` | `timestamptz` | YES | — | — | I |
| `size_bytes` | `bigint` | YES | — | — | I |
| `object_key` | `text` | YES | — | — | I |
| `sha256` | `bytea` | YES | — | verificado antes de restaurar | I |
| `is_test_restore` | `boolean` | NO | false | — | I |
| `error` | `text` | YES | — | — | I |

### notification_channels
Canal de notificación.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `kind` | `notif_kind` | NO | — | enum: email, slack, discord, telegram, mattermost, pushover, webhook | I |
| `name` | `text` | NO | — | — | I |
| `config_enc` | `bytea` | NO | — | URLs, tokens, chat ids | S |
| `enabled` | `boolean` | NO | true | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### notification_rules
Suscripción de un canal a eventos.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `channel_id` | `uuid` | NO | — | FK → notification_channels.id ON DELETE CASCADE | I |
| `event_kind` | `text` | NO | — | ej. deployment.failed | I |
| `filter` | `jsonb` | NO | '{}' | project/environment | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

## Plataforma (cola, auditoría, MCP, LLM, cripto)

### jobs
Cola de jobs (SKIP LOCKED).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `bigint` | NO | identity | PK | I |
| `kind` | `text` | NO | — | DeployJob, BackupJob… | I |
| `payload` | `jsonb` | NO | — | sin secrets | I |
| `idempotency_key` | `text` | YES | — | UNIQUE (kind, idempotency_key) | I |
| `status` | `job_status` | NO | 'queued' | enum: queued, running, succeeded, failed, dead | I |
| `run_at` | `timestamptz` | NO | now() | índice parcial (status='queued') | I |
| `attempts` | `integer` | NO | 0 | — | I |
| `max_attempts` | `integer` | NO | 10 | — | I |
| `locked_by` | `text` | YES | — | — | I |
| `locked_at` | `timestamptz` | YES | — | — | I |
| `last_error` | `text` | YES | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### outbox_events
Transactional outbox.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `bigint` | NO | identity | PK | I |
| `organization_id` | `uuid` | YES | — | — | I |
| `aggregate_type` | `text` | NO | — | — | I |
| `aggregate_id` | `uuid` | NO | — | — | I |
| `event_kind` | `text` | NO | — | — | I |
| `payload` | `jsonb` | NO | — | sin secrets | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `dispatched_at` | `timestamptz` | YES | — | — | I |
| `attempts` | `integer` | NO | 0 | — | I |

### audit_log
Auditoría append-only encadenada (particionada por mes).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `bigint` | NO | identity | PK (id, ts) | I |
| `ts` | `timestamptz` | NO | now() | UTC | I |
| `organization_id` | `uuid` | YES | — | NULL = instancia | I |
| `chain_id` | `uuid` | NO | — | organization_id o UUID nulo de instancia; append serializado con pg_advisory_xact_lock(chain_id) | I |
| `actor_type` | `actor_type` | NO | — | — | I |
| `actor_id` | `uuid` | YES | — | UUID, nunca email (RL-004) | I |
| `action` | `text` | NO | — | ej. deployment.create | I |
| `target_type` | `text` | YES | — | — | I |
| `target_id` | `uuid` | YES | — | — | I |
| `pii_commitment` | `bytea` | YES | — | SHA-256(salt ‖ ip ‖ user_agent); la PII vive en audit_pii | H |
| `request_id` | `text` | NO | — | — | I |
| `outcome` | `text` | NO | — | success | denied | error | pending_approval | I |
| `details` | `jsonb` | NO | '{}' | redactado; sin PII | C |
| `prev_hash` | `bytea` | NO | — | último hash de la misma chain_id | H |
| `hash` | `bytea` | NO | — | SHA-256(prev_hash ‖ canonical(entry)) | H |

### audit_pii
PII de auditoría separada de la cadena (borrable por RL-004, ADR-0017 §9).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `audit_id` | `bigint` | NO | — | PK; referencia lógica a audit_log.id | I |
| `salt` | `bytea` | NO | — | 16 bytes aleatorios | I |
| `ip` | `inet` | YES | — | — | PII |
| `user_agent` | `text` | YES | — | — | PII |
| `subject_user_id` | `uuid` | YES | — | para borrar por titular | I |

### audit_checkpoints
Checkpoints firmados de la cadena.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `bigint` | NO | identity | PK | I |
| `up_to_audit_id` | `bigint` | NO | — | — | I |
| `hash` | `bytea` | NO | — | — | H |
| `signature` | `bytea` | NO | — | Ed25519 | I |
| `exported_to` | `text[]` | NO | '{}' | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### approval_requests
Aprobaciones humanas (F21).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `requested_by_type` | `actor_type` | NO | — | — | I |
| `requested_by_id` | `uuid` | NO | — | grant MCP / token | I |
| `operation_id` | `text` | NO | — | id del Operation Registry | I |
| `target_type` | `text` | NO | — | — | I |
| `target_id` | `uuid` | NO | — | — | I |
| `arguments_enc` | `bytea` | NO | — | argumentos completos cifrados (se usan al ejecutar) | S |
| `arguments_redacted` | `jsonb` | NO | — | versión para mostrar | C |
| `preconditions` | `jsonb` | NO | — | estado esperado (RF-203) | I |
| `diff_summary` | `text` | NO | — | legible para humanos | I |
| `status` | `approval_status` | NO | 'pending' | enum: pending, approved, rejected, expired, executed, failed (la API responde pending_approval) | I |
| `decided_by` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `decided_at` | `timestamptz` | YES | — | — | I |
| `decision_reason` | `text` | YES | — | — | I |
| `expires_at` | `timestamptz` | NO | now()+24h | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### mcp_clients
Clientes OAuth registrados para MCP.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `name` | `text` | NO | — | — | I |
| `kind` | `mcp_client_kind` | NO | — | enum: preregistered, cimd, dcr (RS-087) | I |
| `client_id` | `text` | NO | — | UNIQUE; en CIMD es la URL del documento de metadata | I |
| `redirect_uris` | `text[]` | NO | — | exact match | I |
| `created_by` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### mcp_grants
Grant (consentimiento) de un usuario a un cliente MCP.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `mcp_client_id` | `uuid` | NO | — | FK → mcp_clients.id ON DELETE CASCADE | I |
| `user_id` | `uuid` | NO | — | FK → users.id ON DELETE CASCADE | I |
| `scopes` | `text[]` | NO | — | — | I |
| `access_token_hash` | `bytea` | NO | — | 1 h | H |
| `refresh_token_hash` | `bytea` | YES | — | rotativo | H |
| `expires_at` | `timestamptz` | NO | — | — | I |
| `rate_limit_per_min` | `integer` | NO | 60 | — | I |
| `revoked_at` | `timestamptz` | YES | — | kill switch | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### llm_providers
Proveedor LLM BYO-key (F23).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `kind` | `llm_kind` | NO | — | enum: anthropic, openai_compatible, ollama | I |
| `base_url` | `text` | NO | — | anti-SSRF salvo allowlist | I |
| `model` | `text` | NO | — | — | I |
| `api_key_enc` | `bytea` | YES | — | — | S |
| `monthly_token_budget` | `bigint` | NO | — | — | I |
| `enabled` | `boolean` | NO | true | — | I |
| `transfer_ack_by` | `uuid` | NO | — | usuario que aceptó la transferencia (RL-009) | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

### llm_interactions
Uso de LLM (sin contenido).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `provider_id` | `uuid` | NO | — | FK → llm_providers.id ON DELETE CASCADE | I |
| `user_id` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `purpose` | `text` | NO | — | explain_issue | summarize_pr | diagnose_deploy | I |
| `target_ref` | `text` | NO | — | — | I |
| `prompt_sha256` | `bytea` | NO | — | — | H |
| `input_tokens` | `integer` | NO | — | — | I |
| `output_tokens` | `integer` | NO | — | — | I |
| `created_at` | `timestamptz` | NO | now() | — | I |

### encryption_keys
DEKs por org envueltas con la KEK (ADR-0013).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `organization_id` | `uuid` | NO | — | FK → organizations.id ON DELETE CASCADE | I |
| `wrapped_key` | `bytea` | NO | — | AES-256-GCM con la KEK | S |
| `status` | `key_status` | NO | 'active' | enum: active, rotating, retired | I |
| `created_at` | `timestamptz` | NO | now() | — | I |
| `retired_at` | `timestamptz` | YES | — | — | I |

### terminal_sessions
Sesiones de terminal web (F24).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `id` | `uuid` | NO | UUIDv7 (app) | PK | I |
| `user_id` | `uuid` | YES | — | FK → users.id ON DELETE SET NULL | I |
| `resource_id` | `uuid` | NO | — | FK → resources.id ON DELETE CASCADE | I |
| `container` | `text` | NO | — | — | I |
| `started_at` | `timestamptz` | NO | now() | — | I |
| `ended_at` | `timestamptz` | YES | — | — | I |
| `recording_ref` | `text` | YES | — | asciicast cifrado | C |

### metric_samples
Métricas (particionada por día).

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `ts` | `timestamptz` | NO | — | clave de partición | I |
| `server_id` | `uuid` | NO | — | FK → servers.id ON DELETE CASCADE | I |
| `resource_id` | `uuid` | YES | — | FK → resources.id ON DELETE CASCADE | I |
| `cpu_pct` | `real` | NO | — | — | I |
| `mem_bytes` | `bigint` | NO | — | — | I |
| `disk_bytes` | `bigint` | YES | — | — | I |
| `net_rx_bytes` | `bigint` | YES | — | — | I |
| `net_tx_bytes` | `bigint` | YES | — | — | I |

### instance_settings
Configuración global de la instancia.

| Columna | Tipo | Nulo | Default | Restricciones / descripción | Sens. |
|---|---|---|---|---|---|
| `key` | `text` | NO | — | PK | I |
| `value` | `jsonb` | NO | — | — | I |
| `updated_at` | `timestamptz` | NO | now() | trigger de actualización | I |

_Total: 71 tablas, 659 columnas._
