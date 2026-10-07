# ADR-0017: Endurecimiento tras la revisión de seguridad del diseño
**Estado:** Aceptada · **Fecha:** 2026-10-07 · **Complementa:** ADR-0003, ADR-0004, ADR-0007, ADR-0008, ADR-0009, ADR-0010, ADR-0015, ADR-0016

## Contexto
Una revisión externa del bundle (con contexto limpio) encontró cuatro caminos de escalada que el diseño inicial no cerraba:
1. **Un agente MCP con operaciones `write` puede ejecutar código igual.** Le alcanza con cambiar `image_ref`, `pre_deploy_cmd` o `start_cmd`, crear una tarea cron, editar variables o crear una app nueva (que hereda variables compartidas) y después disparar un deploy. Obtiene exec dentro del contenedor con todos sus secrets sin pasar por ninguna aprobación (T-45).
2. **Los snippets de Caddy por dominio corren en un Caddy privilegiado.** `caddy adapt` valida la sintaxis, no el alcance: `file_server root /`, `import`, `reverse_proxy` a un unix socket (incluida la admin API) o la lectura del storage de certificados de otros tenants (T-43).
3. **"El control plane comprometido solo emite comandos tipados" es engañoso.** Esos comandos alcanzan para ejecutar código (imagen arbitraria, `ExecSession`, JSON libre de Caddy), y `SelfUpdate` con una firma que provee el mismo control plane da root en cada host (T-44).
4. **El aislamiento de bindings es incompleto.** En Redis/KeyDB/Dragonfly el ACL por prefijo no limita `FLUSHALL`/`FLUSHDB`/`SWAPDB`/`SELECT`/`KEYS`/`SCAN`/`RANDOMKEY` ni pub/sub. En PostgreSQL, `CONNECT` y `TEMP` quedan otorgados a `PUBLIC` por defecto (T-26).

La misma revisión dejó ajustes de diseño en el CI gate, el modo OIDC, el aislamiento de red, el registry, el mTLS de agentes, la auditoría, los identificadores de DB, el clustering y la verificación de releases (§5-§12).

## Decisión

### 1. Gate de huella de runtime para actores MCP (complementa ADR-0009)
- Cada recurso tiene una **huella de runtime**: SHA-256 de la config que determina qué código corre y con qué secrets (source/imagen/digest, comandos de build, start, pre y post, compose, tareas programadas, conjunto de variables con sus valores cifrados, volúmenes y bindings).
- Las operaciones que modifican la huella se separan en su propio id y quedan como `destructive`: `applications.update_runtime`, `compose.update`, `scheduled_tasks.create`, `scheduled_tasks.update`. Editar metadatos (nombre, tags, dominios) sigue siendo `write`.
- `deployments.create` sigue siendo `write`, pero **cuando el actor es MCP y la huella difiere de la del último deploy disparado o aprobado por un humano** (o no existe ninguno, como en una app creada por MCP), el `ApprovalGate` crea un `approval_request` igual que en una operación `destructive`. El riesgo de la operación sigue siendo fijo; la regla adicional vive en el gate y queda documentada en el registro de la operación (`gate_rule: runtime_fingerprint`).

### 2. Caddy sin root y snippets acotados (complementa ADR-0004)
- Caddy corre como el usuario de sistema `caddy` con `AmbientCapabilities=CAP_NET_BIND_SERVICE` y hardening de systemd. Su storage de certificados (`/var/lib/caddy`) es 0700, y la admin API es un unix socket 0600 propiedad de `caddy` en el grupo `quadship-agent`.
- Los snippets custom se parsean a JSON con `caddy adapt` y se validan contra una **allowlist de handlers y directivas**: `header`, `redir`, `respond` (solo códigos 2xx-4xx y body estático), `encode`, `request_header`, `rewrite`/`uri` y `rate_limit`. Se rechazan `file_server`, `import`, `php_fastcgi`, `reverse_proxy` (los upstreams los genera QuadShip, nunca el usuario), cualquier upstream unix o fuera de `127.0.0.1:<puertos del recurso>`, los `tls` custom y los handlers no listados.

### 3. Validación del lado del agente y confianza anclada en el host (complementa ADR-0007)
- **Corrección de alcance:** si comprometen el control plane, el atacante puede ejecutar workloads arbitrarios **dentro de los usuarios rootless de los proyectos** de todos los servers (impacto alto). El diseño garantiza que **no** obtiene root en los hosts, y por eso el agente valida todo por su cuenta (defensa en profundidad):
  - `SelfUpdate`: el agente verifica la firma cosign contra una **identidad pinneada localmente** en la instalación (`/etc/quadship/agent-trust.json`: issuer OIDC + identidad del workflow de release + hash del root de Sigstore). El control plane no puede cambiarla; para rotarla hace falta root en el host.
  - `CaddyApplyConfig`: el agente valida el JSON contra un schema restringido (solo rutas hacia `127.0.0.1` o IPs de WireGuard de la org, sin `file_server`, sin admin remota, sin `storage` alternativo) antes de aplicarlo.
  - `WriteQuadletUnits` y `SystemdAction`: el agente re-valida que el usuario destino sea `qs-p-*`, que las units no tengan `--privileged`, `PodmanArgs` libres, `Network=host` ni bind mounts fuera del home, y que no se toquen units de sistema.
  - `ExecSession`: solo sobre contenedores de las units de ese usuario de proyecto.
  - `EnsureProjectUser`: no puede crear usuarios fuera del prefijo `qs-p-` ni con UID < 100000.
- Kill switch local: `quadship-agent --lockdown` (requiere root en el host) suspende la ejecución de comandos del control plane salvo `Heartbeat`.

### 4. Aislamiento real de bindings (complementa ADR-0016)
- **Redis/KeyDB:** perfil ACL por binding `resetkeys ~<ns>:* resetchannels &<ns>:* -@all +@read +@write +@string +@hash +@list +@set +@sortedset +@stream +@transaction +@connection -@scripting -@dangerous -@admin -select -swapdb -flushdb -flushall -keys -scan -randomkey -move -migrate -script|flush -function|flush` (los read_only usan solo `+@read` y las familias de lectura). **Dragonfly:** se usa el mismo perfil si su soporte de ACL lo admite según el probe; si no, el binding queda en `weak_isolation`.
- **PostgreSQL:** al crear el espacio, `REVOKE ALL ON DATABASE <ns> FROM PUBLIC`, `REVOKE ALL ON SCHEMA public FROM PUBLIC` dentro de esa base, `GRANT CONNECT` solo al rol dueño del binding, y en modo schema `REVOKE ALL ON SCHEMA <ns> FROM PUBLIC`.
- **Probe de aislamiento ampliado** (obligatorio por engine en CI y opcional on-demand): A no puede leer, escribir, borrar, listar nombres de claves/tablas/colecciones, hacer flush, conectarse a la base de B, suscribirse a sus canales ni crear objetos fuera de su espacio. Si algún chequeo falla en un engine o versión, el binding se degrada a `weak_isolation` automáticamente.

### 5. CI gate y modo OIDC precisados (complementa ADR-0008)
- **Eventos:** además de `check_suite`, `check_run` y `workflow_run`, se escucha `status`, porque un required check puede ser un *commit status* clásico.
- **Conclusiones:** `success`, `neutral` y `skipped` cuentan como aprobadas (igual que GitHub para los required checks). `failure`, `cancelled`, `timed_out`, `action_required`, `stale` y `startup_failure` cancelan el deploy.
- **Fuente del check:** cada required check se matchea por nombre **y** por la integración esperada (el `integration_id`/app de la regla de branch protection o ruleset). Un check con el mismo nombre publicado por otra app o workflow se ignora.
- **OIDC:** `aud` = URL canónica de la instancia (en todos los documentos). Además de `iss`, `exp`, `nbf`, `repository`, `ref`, `environment` y `workflow_ref`, se valida `job_workflow_ref` (workflows reutilizables). El claim `sha` tiene que ser igual al SHA a desplegar, y `jti` se guarda hasta `exp` para rechazar replays.

### 6. Aislamiento de red por defecto y co-ubicación (complementa ADR-0003 y ADR-0016)
- **Default-deny nftables por UID** en cada host: los puertos publicados por un proyecto en `127.0.0.1` solo los alcanzan el UID de `caddy` y el UID del propio proyecto. Los servicios del control plane (registry, `/metrics`, socket de Postgres, admin de Caddy, gRPC de agentes) no son alcanzables desde ningún UID de proyecto. Los bindings agregan reglas puntuales (`meta skuid <consumidor>`).
- **Bindings en el mismo host:** el contenedor consumidor usa el port forwarding explícito de pasta (`-T <puerto>`), que expone solo el puerto de la DB vinculada, en lugar de `--map-host-loopback`, que abriría todo el loopback. Se valida en el spike TK-005.
- **Co-ubicación** (el caso típico de un solo VPS, donde las apps corren junto al control plane): se modela como amenaza propia (T-46). Mitigación: default-deny por UID + `quadshipd` sin root + socket de Postgres accesible solo por `quadship`.
- **Bind mounts:** solo dentro de `/home/qs-p-<slug>/data/`. `~/.config` del usuario del proyecto pertenece a root (0755) para que ningún contenedor pueda escribir units en `~/.config/containers/systemd` ni en `~/.config/systemd/user`.

### 7. Confidencialidad del registry y de los builds (complementa ADR-0010)
- El registry interno organiza los repos por `org/proyecto` y emite **tokens de pull por proyecto** (solo lectura de su repo). Ningún proyecto puede bajar imágenes de otro.
- Los secrets de build se pasan con `buildah --secret` (montados en tiempo de build, fuera de las capas) y **nunca como `ARG`**. Las variables `is_build_time` no secretas pueden ir como `ARG`. Se cubre como amenaza T-47.

### 8. Terminación del mTLS de agentes (complementa ADR-0007)
- `quadshipd` escucha **directamente** en `:8443` con rustls (verificación de cliente contra la CA interna, CRL en DB y binding a la huella de `machine-id`). Caddy no interviene en ese tráfico, así que la revocación no depende de headers.

### 9. Auditoría: PII fuera de la cadena y serialización (complementa ADR-0015)
- La IP y el user agent se guardan en `audit_pii` (borrable). La entrada encadenada guarda solo `pii_commitment = SHA-256(salt ‖ ip ‖ user_agent)`. Borrar la fila de `audit_pii` (RL-004) no rompe la cadena. `details` no admite PII (redacción obligatoria).
- **Una cadena por organización** (más una de instancia). El append toma `pg_advisory_xact_lock(chain_id)` para serializar `prev_hash`. Techo esperado: miles de eventos por segundo por org, holgado para el target.

### 10. Identificadores de DB compatibles con todos los engines (complementa ADR-0016)
- `DbIdent` = `qs_` + 16 caracteres base32 (minúsculas, alfabeto `a-z2-7`) derivados del id del binding. Usuarios: `<ident>_a` / `<ident>_b` (21 caracteres). Entra en el límite de 32 de MySQL y en todos los demás. El regex pasa a ser `^qs_[a-z2-7]{16}(_[ab])?$`.
- **Credencial en `weak_isolation`:** el binding nunca inyecta la credencial de admin. Si el engine no tiene RBAC, se usa una **credencial de aplicación** separada (columna `external_databases.app_user`/`app_password_enc`, o el token de app del engine). Si el engine solo tiene una credencial (por ejemplo, Chroma sin auth nativa), el acceso se limita por red (nftables por UID) y el binding queda como **excepción explícita, aceptada por un humano y auditada**.
- **Aprovisionamiento de DBs externas:** lo ejecuta el **agente del server consumidor** (`DbProvision`), no el worker del control plane, para que funcione con DBs alcanzables solo desde la red privada de la app.

### 11. Clustering sin re-scheduling (corrige ADR-0010)
- Se elimina `auto_replace`: en v1 QuadShip **no** mueve réplicas automáticamente (TD2). Ante la caída de un server, lo saca del upstream y alerta.

### 12. Integridad de releases (complementa RF-002 y RS-055)
- La verificación cosign usa `--certificate-identity` **exacto** (`https://github.com/<OWNER>/quadship/.github/workflows/release.yml@refs/tags/<tag>`) y el issuer de GitHub Actions. Se prohíben los regex que aceptan cualquier dueño. La misma regla aplica al instalador, al auto-update y a `agent-trust.json`.

## Consecuencias
+ Ningún actor no humano puede llegar a exec con secrets sin una aprobación humana.
+ Comprometer el control plane deja de implicar root en los hosts.
+ Los snippets dejan de ser un vector para leer certificados o la admin API.
+ El aislamiento de F33 se prueba contra operaciones destructivas y de metadatos, no solo contra lecturas.
− Los agentes MCP necesitan aprobaciones más seguido (cada cambio de runtime). Es intencional.
− Los snippets custom pierden capacidades avanzadas; quien necesite más tiene que abrir un issue para ampliar la allowlist.
− Hay que mantener una allowlist de ACL por engine y una validación de schema de Caddy en el agente.
