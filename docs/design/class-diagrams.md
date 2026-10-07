# Diagramas de clases

> En Rust no hay clases: los diagramas usan los estereotipos `«struct»`, `«enum»` y `«trait»`. Las flechas de realización (`..|>`) significan `impl Trait for Type`. Las variantes de los enums se escriben `Variante: payload`. Cada diagrama corresponde a un bounded context o a una capa ([../architecture.md](../architecture.md) §5-6).

## 1. Dominio: value objects y errores (`qs-domain`)

```mermaid
classDiagram
  direction LR
  class Fqdn {
    <<struct>>
    -value: String
    +parse(s) Result~Fqdn~
    +as_str() str
  }
  class Slug {
    <<struct>>
    -value: String
    +parse(s) Result~Slug~
  }
  class EnvKey {
    <<struct>>
    -value: String
    +parse(s) Result~EnvKey~
  }
  class ImageRef {
    <<struct>>
    +registry: Option~String~
    +repository: String
    +tag: Option~String~
    +digest: Option~Digest~
    +parse(s) Result~ImageRef~
  }
  class GitSha {
    <<struct>>
    -bytes: u8 x 20
    +parse(hex) Result~GitSha~
  }
  class CronExpr {
    <<struct>>
    -raw: String
    +parse(s) Result~CronExpr~
    +next_after(t) DateTime
  }
  class DbIdent {
    <<struct>>
    -value: String
    +generate(prefix) DbIdent
    +parse(s) Result~DbIdent~
  }
  class SecretString {
    <<struct>>
    -inner: Zeroizing~String~
    +expose() str
  }
  class DomainError {
    <<enum>>
    InvalidValue: field, reason
    InvalidTransition: from, to
    Forbidden
    Conflict: String
    PreconditionFailed: String
  }
  Fqdn ..> DomainError : parse falla con
  ImageRef ..> DomainError
  DbIdent ..> DomainError
  note for DbIdent "qs_ + 16 base32; usuarios _a/_b; max 21 chars (RF-333)"
  note for SecretString "Debug y Display imprimen [REDACTED]; zeroize al dropear"
```

`Result~T~` abrevia `Result<T, DomainError>`. Los IDs (`OrgId`, `ProjectId`, `ResourceId`, `DeploymentId`, `BindingId`…) son newtypes sobre `Uuid` y no se dibujan.

## 2. Dominio: workloads y máquina de estados de deploy

```mermaid
classDiagram
  direction TB
  class Organization {
    <<struct>>
    +id: OrgId
    +slug: Slug
    +require_mfa: bool
    +four_eyes: bool
  }
  class Project {
    <<struct>>
    +id: ProjectId
    +org: OrgId
    +slug: Slug
  }
  class Environment {
    <<struct>>
    +id: EnvironmentId
    +project: ProjectId
    +kind: EnvKind
  }
  class Resource {
    <<struct>>
    +id: ResourceId
    +environment: EnvironmentId
    +server: Option~ServerId~
    +kind: ResourceKind
    +limits: ResourceLimits
    +status: ResourceStatus
  }
  class ResourceKind {
    <<enum>>
    Application: Application
    Database: DatabaseInstance
    ExternalDatabase: ExternalDatabase
    Service: ServiceInstance
  }
  class Application {
    <<struct>>
    +source: AppSource
    +build_pack: Option~BuildPack~
    +ci_gate: CiGateMode
    +replicas: u16
    +preview: PreviewConfig
  }
  class DatabaseInstance {
    <<struct>>
    +engine: DbEngine
    +version: String
    +is_public: bool
  }
  class ExternalDatabase {
    <<struct>>
    +engine: DbEngine
    +host: String
    +port: u16
    +tls: TlsMode
    +has_admin: bool
  }
  class Deployment {
    <<struct>>
    +id: DeploymentId
    +resource: ResourceId
    +trigger: DeployTrigger
    +sha: Option~GitSha~
    +digest: Option~Digest~
    +state: DeployState
    +transition(event) Result~DeployState~
  }
  class DeployState {
    <<enum>>
    Queued
    WaitingCi
    Building
    Deploying: Slot
    Healthy: Slot
    Failed: reason
    Cancelled: CancelReason
    Superseded
    RolledBack
  }
  class DeployEvent {
    <<enum>>
    CiRequired
    StartBuild
    ChecksPassed
    ChecksFailed: check
    CiTimeout
    Superseded
    ImageBuilt: Digest
    BuildFailed: reason
    HealthOk
    HealthFailed
    Cancel
    NewerDeployHealthy
    RollbackRequested
  }
  Organization "1" --> "*" Project
  Project "1" --> "*" Environment
  Environment "1" --> "*" Resource
  Resource *-- ResourceKind
  ResourceKind --> Application
  ResourceKind --> DatabaseInstance
  ResourceKind --> ExternalDatabase
  Resource "1" --> "*" Deployment
  Deployment *-- DeployState
  Deployment ..> DeployEvent : transition()
```

## 3. Dominio: database bindings (F33)

```mermaid
classDiagram
  direction LR
  class DatabaseBinding {
    <<struct>>
    +id: BindingId
    +database: ResourceId
    +consumer: ResourceId
    +profile: PrivilegeProfile
    +namespace: DbIdent
    +owner_role: DbIdent
    +active_slot: CredSlot
    +network: NetworkPath
    +isolation: Isolation
    +status: BindingStatus
    +begin_rotation() Result~CredSlot~
    +complete_rotation() Result
  }
  class PrivilegeProfile {
    <<enum>>
    ReadOnly
    ReadWrite
    Owner
    Custom: Vec~Grant~
  }
  class CredSlot {
    <<enum>>
    A
    B
    +other() CredSlot
  }
  class NetworkPath {
    <<enum>>
    ContainerDns
    HostLoopback
    Wireguard
    External
  }
  class Isolation {
    <<enum>>
    Strong
    WeakIsolation
  }
  class BindingStatus {
    <<enum>>
    Provisioning
    Active
    Rotating
    Degraded
    Failed
    Revoking
  }
  class EnvMapping {
    <<struct>>
    +prefix: String
    +url_key: EnvKey
    +host_key: EnvKey
    +port_key: EnvKey
    +name_key: EnvKey
    +user_key: EnvKey
    +password_key: EnvKey
  }
  DatabaseBinding *-- PrivilegeProfile
  DatabaseBinding *-- CredSlot
  DatabaseBinding *-- NetworkPath
  DatabaseBinding *-- Isolation
  DatabaseBinding *-- BindingStatus
  DatabaseBinding *-- EnvMapping
  note for DatabaseBinding "Invariantes: database y consumer de la misma org; Strong requiere engine con RBAC y credenciales de admin"
```

## 4. Aplicación: Operation Registry y casos de uso (`qs-app`)

```mermaid
classDiagram
  direction TB
  class Operation {
    <<trait>>
    +ID: str
    +RISK: RiskClass
    +required_permissions() Permissions
    +execute(ctx, input) Result~Output~
  }
  class RiskClass {
    <<enum>>
    Read
    Write
    Destructive
    Critical
  }
  class OperationRegistry {
    <<struct>>
    -ops: BTreeMap~str, OpDescriptor~
    +register(op)
    +descriptors() Iter~OpDescriptor~
    +dispatch(id, ctx, json) Result~Value~
  }
  class OpDescriptor {
    <<struct>>
    +id: str
    +risk: RiskClass
    +permissions: Permissions
    +input_schema: JsonSchema
    +output_schema: JsonSchema
  }
  class Ctx {
    <<struct>>
    +actor: Actor
    +org: OrgId
    +request_id: String
    +uow: UnitOfWork
    +clock: Clock
  }
  class Actor {
    <<enum>>
    User: UserId, mfa_at
    Token: TokenId, scopes
    Mcp: GrantId, scopes
    Agent: ServerId
    Github: InstallationId
    System
  }
  class Authorizer {
    <<struct>>
    +check(actor, perms, scope) Result
  }
  class ApprovalGate {
    <<struct>>
    +intercept(ctx, op, input) Result~GateDecision~
  }
  class GateDecision {
    <<enum>>
    Proceed
    PendingApproval: ApprovalId
    Rejected
  }
  class CreateDeployment {
    <<struct>>
  }
  class DeleteResource {
    <<struct>>
  }
  class CreateBinding {
    <<struct>>
  }
  class RotateBinding {
    <<struct>>
  }
  Operation <|.. CreateDeployment
  Operation <|.. DeleteResource
  Operation <|.. CreateBinding
  Operation <|.. RotateBinding
  OperationRegistry o-- OpDescriptor
  OperationRegistry ..> Authorizer
  OperationRegistry ..> ApprovalGate
  ApprovalGate ..> GateDecision
  Operation ..> Ctx
  Ctx *-- Actor
  Operation ..> RiskClass
  note for ApprovalGate "Mcp + Destructive ⇒ PendingApproval; Mcp + deploy con huella de runtime cambiada ⇒ PendingApproval; Critical nunca se registra en MCP"
```

### Ports (traits que implementan los adapters)

```mermaid
classDiagram
  direction LR
  class UnitOfWork {
    <<trait>>
    +deployments() DeploymentRepo
    +resources() ResourceRepo
    +bindings() BindingRepo
    +audit() AuditSink
    +outbox() Outbox
    +commit() Result
  }
  class DeploymentRepo {
    <<trait>>
    +get(org, id) Result~Deployment~
    +insert(deployment) Result
    +update_state(id, expected, new) Result
  }
  class AuditSink {
    <<trait>>
    +append(entry) Result
  }
  class Outbox {
    <<trait>>
    +publish(event) Result
  }
  class JobQueue {
    <<trait>>
    +enqueue(job, idempotency_key) Result
  }
  class AgentGateway {
    <<trait>>
    +send(server, command) Result~CommandResult~
    +stream_logs(server, unit) LogStream
  }
  class SecretVault {
    <<trait>>
    +encrypt(org, aad, plain) Result~Bytes~
    +decrypt(org, aad, cipher) Result~SecretString~
  }
  class GitProvider {
    <<trait>>
    +repos() Result~Vec~
    +required_checks(repo, sha) Result~Vec~
    +comment_pr(repo, number, body) Result
    +set_status(repo, sha, state) Result
    +verify_webhook(headers, body) Result~Event~
  }
  class BuildStrategy {
    <<trait>>
    +plan(app, sha) BuildPlan
  }
  class DbProvisioner {
    <<trait>>
    +supports_rbac() bool
    +plan_create(binding) Vec~ProvisionOp~
    +plan_rotate(binding, slot) Vec~ProvisionOp~
    +plan_revoke(binding) Vec~ProvisionOp~
    +isolation_probe(a, b) ProvisionOp
  }
  class Notifier {
    <<trait>>
    +send(channel, event) Result
  }
  class LlmProvider {
    <<trait>>
    +complete(prompt, budget) Result~LlmText~
  }
  class BackupDumper {
    <<trait>>
    +dump_cmd(db) AgentCommand
    +restore_cmd(db, artifact) AgentCommand
  }
  class ProxyConfigurator {
    <<trait>>
    +render(routes) CaddyConfig
  }
  UnitOfWork --> DeploymentRepo
  UnitOfWork --> AuditSink
  UnitOfWork --> Outbox
```

## 5. Adapters: Strategy por engine y por provider

```mermaid
classDiagram
  direction TB
  class DbProvisioner {
    <<trait>>
  }
  class PostgresProvisioner {
    <<struct>>
    +scram_verifier(password) String
  }
  class MysqlProvisioner {
    <<struct>>
  }
  class MongoProvisioner {
    <<struct>>
  }
  class RedisAclProvisioner {
    <<struct>>
    +key_pattern(namespace) String
  }
  class ClickhouseProvisioner {
    <<struct>>
  }
  class QdrantProvisioner {
    <<struct>>
    +jwt_for_collection(namespace) SecretString
  }
  class WeaviateProvisioner {
    <<struct>>
  }
  class MilvusProvisioner {
    <<struct>>
  }
  class SharedCredentialProvisioner {
    <<struct>>
    +supports_rbac() false
  }
  DbProvisioner <|.. PostgresProvisioner
  DbProvisioner <|.. MysqlProvisioner
  DbProvisioner <|.. MongoProvisioner
  DbProvisioner <|.. RedisAclProvisioner
  DbProvisioner <|.. ClickhouseProvisioner
  DbProvisioner <|.. QdrantProvisioner
  DbProvisioner <|.. WeaviateProvisioner
  DbProvisioner <|.. MilvusProvisioner
  DbProvisioner <|.. SharedCredentialProvisioner
  note for SharedCredentialProvisioner "Chroma OSS, engines sin RBAC o externas sin admin ⇒ WeakIsolation"
```

```mermaid
classDiagram
  direction TB
  class GitProvider {
    <<trait>>
  }
  class GithubApp {
    <<struct>>
  }
  class Gitlab {
    <<struct>>
  }
  class Gitea {
    <<struct>>
  }
  class Bitbucket {
    <<struct>>
  }
  class GenericGit {
    <<struct>>
  }
  GitProvider <|.. GithubApp
  GitProvider <|.. Gitlab
  GitProvider <|.. Gitea
  GitProvider <|.. Bitbucket
  GitProvider <|.. GenericGit

  class BuildStrategy {
    <<trait>>
  }
  class DockerfileBuild {
    <<struct>>
  }
  class RailpackBuild {
    <<struct>>
  }
  class StaticBuild {
    <<struct>>
  }
  class PrebuiltImage {
    <<struct>>
  }
  BuildStrategy <|.. DockerfileBuild
  BuildStrategy <|.. RailpackBuild
  BuildStrategy <|.. StaticBuild
  BuildStrategy <|.. PrebuiltImage

  class Notifier {
    <<trait>>
  }
  class Email {
    <<struct>>
  }
  class Slack {
    <<struct>>
  }
  class Discord {
    <<struct>>
  }
  class Telegram {
    <<struct>>
  }
  class SignedWebhook {
    <<struct>>
  }
  Notifier <|.. Email
  Notifier <|.. Slack
  Notifier <|.. Discord
  Notifier <|.. Telegram
  Notifier <|.. SignedWebhook

  class LlmProvider {
    <<trait>>
  }
  class Anthropic {
    <<struct>>
  }
  class OpenAiCompatible {
    <<struct>>
  }
  class Ollama {
    <<struct>>
  }
  LlmProvider <|.. Anthropic
  LlmProvider <|.. OpenAiCompatible
  LlmProvider <|.. Ollama
```

## 6. Engine: Quadlet y traductor de compose (`qs-engine`)

```mermaid
classDiagram
  direction LR
  class ComposeTranslator {
    <<struct>>
    +limits: ParseLimits
    +translate(yaml, ctx) Result~UnitSet~
  }
  class ParseLimits {
    <<struct>>
    +max_bytes: 1 MiB
    +max_depth: 32
    +max_aliases: 0
  }
  class TranslateError {
    <<struct>>
    +yaml_path: String
    +key: String
    +reason: UnsupportedReason
  }
  class UnsupportedReason {
    <<enum>>
    Privileged
    HostNetwork
    HostPid
    DisallowedCap
    BindOutsideHome
    Device
    UnknownKey
  }
  class UnitSet {
    <<struct>>
    +containers: Vec~ContainerUnit~
    +networks: Vec~NetworkUnit~
    +volumes: Vec~VolumeUnit~
    +pod: Option~PodUnit~
    +render() BTreeMap~FileName, Bytes~
  }
  class ContainerUnit {
    <<struct>>
    +image: ImageRef
    +exec: Vec~String~
    +env: BTreeMap~EnvKey, String~
    +publish: Vec~PortMap~
    +health: Option~Health~
    +limits: ResourceLimits
  }
  class IniWriter {
    <<struct>>
    +escape_value(v) Result~String~
  }
  class Reconciler {
    <<struct>>
    +diff(desired, observed) Vec~AgentCommand~
  }
  ComposeTranslator *-- ParseLimits
  ComposeTranslator ..> TranslateError : errores por clave
  TranslateError *-- UnsupportedReason
  ComposeTranslator ..> UnitSet
  UnitSet *-- ContainerUnit
  UnitSet ..> IniWriter : render()
  Reconciler ..> UnitSet
  note for IniWriter "Rechaza saltos de línea, retorno de carro y NUL en valores (RS-023); salida determinística (RF-070)"
```

## 7. Protocolo del agente (`qs-agent`, gRPC)

```mermaid
classDiagram
  direction LR
  class ControlCommand {
    <<enum>>
    EnsureProjectUser: slug, uid, subuid
    WriteQuadletUnits: user, files
    SystemdAction: user, unit, action
    PullImage: user, image_ref, auth
    BuildImage: user, plan
    CaddyApplyConfig: json
    StreamLogs: user, unit, since
    ExecSession: user, container, tty
    RunDump: user, db, target
    RunRestore: user, db, artifact
    DbProvision: engine, target, ops
    FirewallApply: rules
    CollectMetrics
    ConfigureWireGuard: peers
    SelfUpdate: artifact, signature
  }
  class AgentEvent {
    <<enum>>
    Hello: version, machine_id
    CommandResult: id, result
    LogChunk
    Metrics
    StateReport
    Heartbeat
  }
  class ProvisionOp {
    <<enum>>
    CreateOwnerRole
    CreateLoginUser: slot, verifier
    CreateNamespace
    Grant: profile
    EnableUser
    DisableUser
    DropUser
    ProbeIsolation
  }
  class CommandExecutor {
    <<struct>>
    -allowlist: Allowlist
    +execute(command) Result~CommandResult~
  }
  class Allowlist {
    <<struct>>
    +validate(command) Result
  }
  ControlCommand ..> ProvisionOp
  CommandExecutor ..> ControlCommand
  CommandExecutor ..> AgentEvent : emite
  CommandExecutor *-- Allowlist
  note for CommandExecutor "Sin variante Shell. Procesos con Command::new y argumentos separados (RS-022)"
```
