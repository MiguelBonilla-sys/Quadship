# Modelo Entidad-Relación (MER)

> Motor: PostgreSQL 17. Generado desde la misma definición que el [diccionario de datos](data-dictionary.md) (no editar a mano por separado).
> Convenciones: PK `uuid` (UUIDv7 generado en la app) salvo tablas de alto volumen (`bigint identity`); `timestamptz` en UTC; todos los datos de tenant cuelgan de `organization_id`; los valores sensibles van cifrados (`*_enc bytea`).
> Herencia: `resources` es el supertipo y `applications`, `database_instances`, `external_databases` y `service_instances` son subtipos 1:1 (tabla por clase).

## Resumen de agregados

```mermaid
flowchart LR
  ORG[organizations] --> ID[Identidad: users, memberships, teams, roles, sessions, mfa, tokens]
  ORG --> INF[Infra: servers, agent_certificates, wireguard_peers, network_access_rules]
  ORG --> PRJ[projects] --> ENV[environments] --> RES[resources]
  RES --> SUB[applications / database_instances / external_databases / service_instances]
  RES --> CFG[domains, env_vars, volumes, scheduled_tasks]
  RES --> DEP[deployments, deployment_logs, ci_check_runs]
  RES --> BND[database_bindings, binding_credentials]
  RES --> BKP[backup_policies, backup_runs]
  ORG --> GIT[git_providers, git_repositories, pull_requests, issues]
  ORG --> PLT[approval_requests, mcp_*, llm_*, encryption_keys]
  AUD[audit_log + audit_checkpoints] -.-> ORG
```

## Identidad y acceso

```mermaid
erDiagram
  organizations {
    uuid id PK
    text name
    citext slug UK
    boolean require_mfa
    boolean four_eyes_approvals
    timestamptz created_at
    timestamptz updated_at
  }
  users {
    uuid id PK
    citext email UK
    text display_name
    text password_hash
    user_status status
    timestamptz email_verified_at
    timestamptz last_login_at
    text locale
    timestamptz created_at
    timestamptz updated_at
  }
  memberships {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid role_id FK
    timestamptz created_at
  }
  teams {
    uuid id PK
    uuid organization_id FK
    text name UK
    timestamptz created_at
    timestamptz updated_at
  }
  team_members {
    uuid team_id FK
    uuid user_id FK
    timestamptz created_at
  }
  roles {
    uuid id PK
    uuid organization_id FK
    text name UK
    boolean is_builtin
    timestamptz created_at
  }
  role_permissions {
    uuid role_id FK
    text permission
  }
  resource_grants {
    uuid id PK
    uuid organization_id FK
    uuid team_id FK
    uuid role_id FK
    grant_scope scope_type
    uuid scope_id
    timestamptz created_at
  }
  invitations {
    uuid id PK
    uuid organization_id FK
    citext email
    uuid role_id FK
    bytea token_hash UK
    timestamptz expires_at
    timestamptz accepted_at
    uuid invited_by FK
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    bytea token_hash UK
    inet ip
    text user_agent
    timestamptz mfa_verified_at
    timestamptz expires_at
    timestamptz last_seen_at
    timestamptz revoked_at
    timestamptz created_at
  }
  mfa_factors {
    uuid id PK
    uuid user_id FK
    mfa_kind kind
    bytea totp_secret_enc
    bigint totp_last_step
    bytea webauthn_credential_id UK
    bytea webauthn_public_key
    bigint sign_count
    text label
    timestamptz last_used_at
    timestamptz created_at
  }
  recovery_codes {
    uuid id PK
    uuid user_id FK
    text code_hash
    timestamptz used_at
    timestamptz created_at
  }
  oidc_providers {
    uuid id PK
    uuid organization_id FK
    text issuer
    text client_id
    bytea client_secret_enc
    text_arr allowed_email_domains
    boolean jit_provisioning
    uuid default_role_id FK
    timestamptz created_at
    timestamptz updated_at
  }
  api_tokens {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    text name
    text prefix
    bytea token_hash UK
    text_arr scopes
    timestamptz expires_at
    timestamptz last_used_at
    inet last_used_ip
    timestamptz revoked_at
    timestamptz created_at
  }
  privacy_consents {
    uuid id PK
    uuid user_id FK
    text notice_version
    timestamptz accepted_at
    inet ip
  }
  privacy_requests {
    uuid id PK
    uuid user_id FK
    privacy_kind kind
    privacy_status status
    timestamptz due_at
    timestamptz completed_at
    text artifact_ref
    timestamptz created_at
  }
  organizations ||--o{ memberships : "tiene"
  users ||--o{ memberships : "pertenece"
  roles ||--o{ memberships : "asigna"
  organizations ||--o{ teams : "agrupa"
  teams ||--o{ team_members : "incluye"
  users ||--o{ team_members : "es"
  roles ||--o{ role_permissions : "otorga"
  teams ||--o{ resource_grants : "recibe"
  roles ||--o{ resource_grants : "define"
  organizations ||--o{ invitations : "emite"
  users ||--o{ sessions : "abre"
  users ||--o{ mfa_factors : "registra"
  users ||--o{ recovery_codes : "posee"
  organizations ||--o{ oidc_providers : "configura"
  users ||--o{ api_tokens : "crea"
  users ||--o{ privacy_consents : "acepta"
  users ||--o{ privacy_requests : "solicita"
```

## Infraestructura

```mermaid
erDiagram
  servers {
    uuid id PK
    uuid organization_id FK
    text name UK
    text hostname
    inet public_ipv4
    inet public_ipv6
    inet wireguard_ip UK
    text wildcard_domain
    server_status status
    boolean is_build_server
    text agent_version
    jsonb os_info
    bytea machine_id_hash
    timestamptz last_seen_at
    jsonb labels
    timestamptz created_at
    timestamptz updated_at
  }
  agent_enrollments {
    uuid id PK
    uuid server_id FK
    bytea token_hash UK
    timestamptz expires_at
    timestamptz used_at
    uuid created_by FK
    timestamptz created_at
  }
  agent_certificates {
    uuid id PK
    uuid server_id FK
    numeric_40 serial UK
    bytea fingerprint_sha256 UK
    timestamptz not_before
    timestamptz not_after
    timestamptz revoked_at
    timestamptz created_at
  }
  wireguard_peers {
    uuid id PK
    uuid organization_id FK
    uuid server_id FK
    text public_key UK
    text endpoint
    cidr_arr allowed_ips
    timestamptz created_at
    timestamptz updated_at
  }
  network_access_rules {
    uuid id PK
    uuid server_id FK
    access_source source_kind
    text source_ref
    integer dest_port
    text proto
    uuid binding_id FK
    uuid replica_placement_id FK
    timestamptz applied_at
    timestamptz created_at
  }
  registry_credentials {
    uuid id PK
    uuid organization_id FK
    text registry
    text username
    bytea password_enc
    timestamptz created_at
    timestamptz updated_at
  }
  organizations ||--o{ servers : "posee"
  servers ||--o{ agent_enrollments : "enrola"
  servers ||--o{ agent_certificates : "usa"
  servers ||--o| wireguard_peers : "es"
  servers ||--o{ network_access_rules : "aplica"
  organizations ||--o{ registry_credentials : "guarda"
```

## Workloads

```mermaid
erDiagram
  projects {
    uuid id PK
    uuid organization_id FK
    text name
    text slug UK
    text description
    timestamptz created_at
    timestamptz updated_at
  }
  project_server_users {
    uuid project_id FK
    uuid server_id FK
    text linux_user
    integer uid UK
    bigint subuid_start
    integer subuid_count
    timestamptz created_at
  }
  environments {
    uuid id PK
    uuid project_id FK
    text name UK
    env_kind kind
    timestamptz created_at
  }
  resources {
    uuid id PK
    uuid environment_id FK
    uuid server_id FK
    resource_kind kind
    text name
    text slug UK
    resource_status status
    text_arr tags
    bytea runtime_fingerprint
    numeric_5_2 cpu_limit
    integer memory_limit_mb
    integer pids_limit
    timestamptz created_at
    timestamptz updated_at
  }
  applications {
    uuid resource_id PK, FK
    app_source source_kind
    uuid git_repository_id FK
    text branch
    text base_directory
    build_pack build_pack
    text dockerfile_path
    text dockerfile_inline
    text image_ref
    text compose_spec
    text install_cmd
    text build_cmd
    text start_cmd
    integer_arr ports_exposed
    text_arr watch_paths
    jsonb health_check
    text pre_deploy_cmd
    text post_deploy_cmd
    boolean auto_deploy
    ci_gate ci_gate_mode
    boolean require_checks
    integer ci_timeout_min
    boolean preview_enabled
    text preview_url_template
    boolean allow_public_pr_previews
    integer replicas
    jsonb placement
    integer drain_seconds
  }
  database_instances {
    uuid resource_id PK, FK
    db_engine engine
    text version
    text image_ref
    text admin_user
    bytea admin_password_enc
    text_arr extensions
    boolean is_public
    integer public_port
    cidr_arr ip_allowlist
    boolean tls_enabled
    text custom_config
    integer internal_port
  }
  external_databases {
    uuid resource_id PK, FK
    db_engine engine
    text host
    integer port
    tls_mode tls_mode
    text ca_cert_pem
    text admin_user
    bytea admin_password_enc
    text app_user
    bytea app_password_enc
    text default_database
    timestamptz last_check_at
    jsonb last_check_result
  }
  service_instances {
    uuid resource_id PK, FK
    uuid template_id FK
    text template_version
    text compose_spec
  }
  service_templates {
    uuid id PK
    uuid organization_id
    text slug UK
    text name
    text version
    text category
    text compose_spec
    template_source source
    text upstream_ref
    text software_license
    template_status status
    text unsupported_reason
    timestamptz created_at
    timestamptz updated_at
  }
  domains {
    uuid id PK
    uuid resource_id FK
    text fqdn UK
    text path_prefix
    integer target_port
    boolean is_primary
    www_redirect www_redirect
    domain_tls tls_mode
    text basic_auth_user
    text basic_auth_hash
    cidr_arr ip_allowlist
    text custom_caddy_snippet
    timestamptz created_at
  }
  certificates {
    uuid id PK
    uuid domain_id FK
    text subject
    text issuer
    timestamptz not_before
    timestamptz not_after
    cert_source source
    text cert_pem
    bytea key_enc
    bytea fingerprint_sha256
    timestamptz created_at
  }
  env_vars {
    uuid id PK
    uuid resource_id FK
    text key
    bytea value_enc
    boolean is_secret
    boolean is_build_time
    boolean is_preview
    boolean is_literal
    boolean no_clone
    boolean as_file
    uuid source_binding_id FK
    uuid updated_by FK
    timestamptz created_at
    timestamptz updated_at
  }
  shared_env_vars {
    uuid id PK
    uuid organization_id FK
    grant_scope scope_type
    uuid scope_id
    text key
    bytea value_enc
    boolean is_secret
    timestamptz created_at
    timestamptz updated_at
  }
  volumes {
    uuid id PK
    uuid resource_id FK
    text name
    volume_kind kind
    text mount_path
    text host_path
    bytea file_content_enc
    boolean read_only
    timestamptz created_at
  }
  scheduled_tasks {
    uuid id PK
    uuid resource_id FK
    text name
    text command
    text cron
    text container
    integer timeout_s
    boolean enabled
    timestamptz created_at
    timestamptz updated_at
  }
  scheduled_task_runs {
    uuid id PK
    uuid task_id FK
    run_status status
    timestamptz started_at
    timestamptz finished_at
    integer exit_code
    text output_tail
  }
  replica_placements {
    uuid id PK
    uuid application_id FK
    uuid server_id FK
    integer replica_index UK
    slot slot
    resource_status status
    integer host_port
    timestamptz created_at
    timestamptz updated_at
  }
  organizations ||--o{ projects : "contiene"
  projects ||--o{ project_server_users : "corre como"
  servers ||--o{ project_server_users : "aloja"
  projects ||--o{ environments : "tiene"
  environments ||--o{ resources : "contiene"
  servers ||--o{ resources : "aloja"
  resources ||--o| applications : "es"
  resources ||--o| database_instances : "es"
  resources ||--o| external_databases : "es"
  resources ||--o| service_instances : "es"
  service_templates ||--o{ service_instances : "instancia"
  resources ||--o{ domains : "expone"
  domains ||--o{ certificates : "usa"
  resources ||--o{ env_vars : "configura"
  resources ||--o{ volumes : "monta"
  resources ||--o{ scheduled_tasks : "programa"
  scheduled_tasks ||--o{ scheduled_task_runs : "ejecuta"
  applications ||--o{ replica_placements : "replica"
  servers ||--o{ replica_placements : "aloja"
```

## Bindings de bases de datos (F33)

```mermaid
erDiagram
  database_bindings {
    uuid id PK
    uuid database_resource_id FK
    uuid consumer_resource_id FK
    db_privilege privilege_profile
    jsonb custom_grants
    text namespace
    text owner_role
    cred_slot active_slot
    text env_prefix
    jsonb env_mapping
    network_path network_path
    isolation isolation
    uuid weak_accepted_by
    binding_status status
    integer rotation_interval_days
    timestamptz last_rotated_at
    uuid created_by FK
    timestamptz created_at
    timestamptz updated_at
  }
  binding_credentials {
    uuid binding_id FK
    cred_slot slot PK
    text db_user
    bytea password_enc
    boolean enabled
    timestamptz rotated_at
  }
  resources ||--o{ database_bindings : "DB vinculada"
  resources ||--o{ database_bindings : "app consumidora"
  database_bindings ||--|{ binding_credentials : "credenciales a/b"
  database_bindings ||--o{ env_vars : "inyecta"
  database_bindings ||--o{ network_access_rules : "abre"
```

## Git, CI y deploys

```mermaid
erDiagram
  git_providers {
    uuid id PK
    uuid organization_id FK
    git_kind kind
    text name
    text base_url
    text app_id
    text client_id
    bytea client_secret_enc
    bytea private_key_enc
    bytea webhook_secret_enc
    text installation_id
    timestamptz created_at
    timestamptz updated_at
  }
  git_repositories {
    uuid id PK
    uuid git_provider_id FK
    text external_id UK
    text full_name
    text default_branch
    boolean is_private
    bytea deploy_key_enc
    timestamptz created_at
    timestamptz updated_at
  }
  oidc_trust_policies {
    uuid id PK
    uuid application_id FK
    text issuer
    text repository
    text ref_pattern
    text environment
    text workflow_ref_pattern
    timestamptz created_at
  }
  pull_requests {
    uuid id PK
    uuid git_repository_id FK
    integer number UK
    text title
    text author_login
    char_40 head_sha
    text head_ref
    pr_state state
    boolean is_fork
    text author_association
    text url
    timestamptz synced_at
  }
  issues {
    uuid id PK
    uuid git_repository_id FK
    integer number UK
    text title
    text state
    text_arr labels
    text author_login
    text body_excerpt
    text url
    timestamptz synced_at
  }
  deployments {
    uuid id PK
    uuid resource_id FK
    deploy_trigger trigger
    deploy_status status
    char_40 commit_sha
    text commit_message
    text commit_author
    text git_ref
    uuid pull_request_id FK
    text image_digest
    slot slot
    uuid rollback_of FK
    actor_type actor_type
    uuid actor_id
    text idempotency_key UK
    bytea runtime_fingerprint
    boolean human_authorized
    text error_summary
    timestamptz queued_at
    timestamptz started_at
    timestamptz finished_at
  }
  deployment_logs {
    bigint id PK
    uuid deployment_id FK
    integer seq
    timestamptz ts
    log_stream stream
    text line
  }
  ci_check_runs {
    uuid id PK
    uuid deployment_id FK
    text provider_check_id
    text name
    boolean required
    text status
    text conclusion
    text details_url
    timestamptz updated_at
  }
  preview_environments {
    uuid id PK
    uuid application_id FK
    uuid pull_request_id FK
    text domain
    resource_status status
    uuid last_deployment_id FK
    text comment_id
    timestamptz created_at
    timestamptz updated_at
  }
  oidc_jti_seen {
    text jti PK
    timestamptz expires_at
  }
  webhook_deliveries {
    text provider_delivery_id PK
    uuid git_provider_id FK
    text event
    timestamptz received_at
  }
  organizations ||--o{ git_providers : "conecta"
  git_providers ||--o{ git_repositories : "accede"
  git_repositories ||--o{ applications : "origen"
  git_repositories ||--o{ pull_requests : "tiene"
  git_repositories ||--o{ issues : "tiene"
  applications ||--o{ oidc_trust_policies : "confía"
  resources ||--o{ deployments : "despliega"
  deployments ||--o{ deployment_logs : "emite"
  deployments ||--o{ ci_check_runs : "espera"
  pull_requests ||--o{ deployments : "dispara"
  applications ||--o{ preview_environments : "crea"
  pull_requests ||--o| preview_environments : "origina"
  git_providers ||--o{ webhook_deliveries : "recibe"
```

## Backups y notificaciones

```mermaid
erDiagram
  backup_destinations {
    uuid id PK
    uuid organization_id FK
    text name
    text endpoint
    text region
    text bucket
    text path_prefix
    bytea access_key_enc
    bytea secret_key_enc
    text age_recipient
    timestamptz created_at
    timestamptz updated_at
  }
  backup_policies {
    uuid id PK
    uuid resource_id FK
    uuid destination_id FK
    backup_scope scope
    text cron
    integer retention_count
    integer retention_days
    text test_restore_cron
    boolean enabled
    timestamptz created_at
    timestamptz updated_at
  }
  backup_runs {
    uuid id PK
    uuid policy_id FK
    uuid resource_id FK
    run_status status
    timestamptz started_at
    timestamptz finished_at
    bigint size_bytes
    text object_key
    bytea sha256
    boolean is_test_restore
    text error
  }
  notification_channels {
    uuid id PK
    uuid organization_id FK
    notif_kind kind
    text name
    bytea config_enc
    boolean enabled
    timestamptz created_at
    timestamptz updated_at
  }
  notification_rules {
    uuid id PK
    uuid channel_id FK
    text event_kind
    jsonb filter
    timestamptz created_at
  }
  organizations ||--o{ backup_destinations : "define"
  resources ||--o{ backup_policies : "respalda"
  backup_destinations ||--o{ backup_policies : "destino"
  backup_policies ||--o{ backup_runs : "ejecuta"
  organizations ||--o{ notification_channels : "configura"
  notification_channels ||--o{ notification_rules : "suscribe"
```

## Plataforma (cola, auditoría, MCP, LLM, cripto)

```mermaid
erDiagram
  jobs {
    bigint id PK
    text kind
    jsonb payload
    text idempotency_key UK
    job_status status
    timestamptz run_at
    integer attempts
    integer max_attempts
    text locked_by
    timestamptz locked_at
    text last_error
    timestamptz created_at
  }
  outbox_events {
    bigint id PK
    uuid organization_id
    text aggregate_type
    uuid aggregate_id
    text event_kind
    jsonb payload
    timestamptz created_at
    timestamptz dispatched_at
    integer attempts
  }
  audit_log {
    bigint id PK
    timestamptz ts
    uuid organization_id
    uuid chain_id
    actor_type actor_type
    uuid actor_id
    text action
    text target_type
    uuid target_id
    bytea pii_commitment
    text request_id
    text outcome
    jsonb details
    bytea prev_hash
    bytea hash
  }
  audit_pii {
    bigint audit_id PK
    bytea salt
    inet ip
    text user_agent
    uuid subject_user_id
  }
  audit_checkpoints {
    bigint id PK
    bigint up_to_audit_id
    bytea hash
    bytea signature
    text_arr exported_to
    timestamptz created_at
  }
  approval_requests {
    uuid id PK
    uuid organization_id FK
    actor_type requested_by_type
    uuid requested_by_id
    text operation_id
    text target_type
    uuid target_id
    bytea arguments_enc
    jsonb arguments_redacted
    jsonb preconditions
    text diff_summary
    approval_status status
    uuid decided_by FK
    timestamptz decided_at
    text decision_reason
    timestamptz expires_at
    timestamptz created_at
  }
  mcp_clients {
    uuid id PK
    uuid organization_id FK
    text name
    mcp_client_kind kind
    text client_id UK
    text_arr redirect_uris
    uuid created_by FK
    timestamptz created_at
  }
  mcp_grants {
    uuid id PK
    uuid mcp_client_id FK
    uuid user_id FK
    text_arr scopes
    bytea access_token_hash
    bytea refresh_token_hash
    timestamptz expires_at
    integer rate_limit_per_min
    timestamptz revoked_at
    timestamptz created_at
  }
  llm_providers {
    uuid id PK
    uuid organization_id FK
    llm_kind kind
    text base_url
    text model
    bytea api_key_enc
    bigint monthly_token_budget
    boolean enabled
    uuid transfer_ack_by
    timestamptz created_at
    timestamptz updated_at
  }
  llm_interactions {
    uuid id PK
    uuid provider_id FK
    uuid user_id FK
    text purpose
    text target_ref
    bytea prompt_sha256
    integer input_tokens
    integer output_tokens
    timestamptz created_at
  }
  encryption_keys {
    uuid id PK
    uuid organization_id FK
    bytea wrapped_key
    key_status status
    timestamptz created_at
    timestamptz retired_at
  }
  terminal_sessions {
    uuid id PK
    uuid user_id FK
    uuid resource_id FK
    text container
    timestamptz started_at
    timestamptz ended_at
    text recording_ref
  }
  metric_samples {
    timestamptz ts
    uuid server_id FK
    uuid resource_id FK
    real cpu_pct
    bigint mem_bytes
    bigint disk_bytes
    bigint net_rx_bytes
    bigint net_tx_bytes
  }
  instance_settings {
    text key PK
    jsonb value
    timestamptz updated_at
  }
  organizations ||--o{ approval_requests : "recibe"
  users ||--o{ approval_requests : "decide"
  organizations ||--o{ mcp_clients : "registra"
  mcp_clients ||--o{ mcp_grants : "emite"
  users ||--o{ mcp_grants : "consiente"
  organizations ||--o{ llm_providers : "configura"
  llm_providers ||--o{ llm_interactions : "registra"
  organizations ||--o{ encryption_keys : "cifra con"
  audit_log ||--o{ audit_checkpoints : "sella"
  audit_log ||--o| audit_pii : "PII separada"
  users ||--o{ terminal_sessions : "abre"
  servers ||--o{ metric_samples : "reporta"
```

## Reglas de integridad transversales

- **Aislamiento por organización**: todo agregado de tenant llega a `organization_id`; los repositorios de `qs-db` lo exigen como parámetro (no existe un `find_by_id` sin org).
- **Mismo tenant en relaciones cruzadas**: trigger `enforce_same_org` en `database_bindings`, `resource_grants` y `backup_policies` (la DB y la app, o el recurso y el destino, son de la misma org).
- **Subtipos**: trigger que valida que `resources.kind` coincida con la tabla de subtipo que lo referencia.
- **Auditoría append-only**: `REVOKE UPDATE, DELETE ON audit_log FROM quadship_app;` + trigger `BEFORE UPDATE OR DELETE … RAISE EXCEPTION`.
- **Roles de DB**: `quadship_migrator` (DDL, solo en migraciones) y `quadship_app` (DML mínimo); ninguno es superuser.
- **Particionado**: `deployment_logs` y `audit_log` por mes, `metric_samples` por día; la retención se hace con `DROP PARTITION` (previo checkpoint en el caso de la auditoría).
- **Índices clave**: `jobs (run_at) WHERE status='queued'`, `deployments (resource_id, queued_at DESC)`, `audit_log (organization_id, ts DESC)`, `domains (fqdn)`, `sessions (token_hash)`, `api_tokens (token_hash)`.
