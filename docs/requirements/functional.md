# Requisitos funcionales (RF)

> Convención: `RF-<NNN>`; cada uno referencia su feature (`F<n>` de [../spec.md](../spec.md)). Prioridad heredada de la feature. Verificación: **U** unitaria, **I** integración, **S** sistema/E2E, **A** aceptación manual.
> Redacción EARS: *When* (evento), *While* (estado), *Where* (feature opcional), *If… then* (no deseado).

## F1 — Instalación y bootstrap
| ID | Requisito | Verif. |
|---|---|---|
| RF-001 | When se ejecuta `install.sh` como root en un host soportado, el instalador shall verificar distro, arquitectura, cgroups v2 y Podman ≥ 5.4 desde los repos oficiales de la distro (o instalarlo desde ellos), puertos 80/443/8443 libres y espacio en disco ≥ 10 GB, y abortar con un mensaje accionable si algo falla. | S |
| RF-002 | El instalador shall descargar los binarios firmados y verificar la firma cosign con la identidad exacta del workflow de release del repo oficial (sin regex abiertos) + el checksum SHA-256 antes de instalarlos (ADR-0017 §12). | S |
| RF-003 | El instalador shall crear el usuario de sistema `quadship`, la KEK en systemd-creds, el Quadlet de Postgres, Caddy, `quadshipd.service` y el agente local, y habilitarlos. | S |
| RF-004 | When el panel arranca sin usuarios, QuadShip shall exigir crear el admin inicial con un token de setup de un solo uso impreso en la consola del instalador (nadie más puede reclamar la instancia). | S |
| RF-005 | QuadShip shall permitir configurar el dominio del panel y obtener su certificado ACME desde la UI de setup. | S |

## F2 — Autenticación
| ID | Requisito | Verif. |
|---|---|---|
| RF-010 | QuadShip shall autenticar con email + contraseña (mínimo 12 caracteres, máximo 128, chequeo contra lista de contraseñas filtradas offline) y hashearla con argon2id. | U/I |
| RF-011 | QuadShip shall soportar TOTP (RFC 6238) y passkeys WebAuthn como segundo factor, y 10 códigos de recuperación de un solo uso. | I |
| RF-012 | Where el operador lo configura, QuadShip shall soportar SSO OIDC (authorization code + PKCE) por org, con restricción por dominio de email y aprovisionamiento JIT opcional. | I |
| RF-013 | Where la org lo exige, QuadShip shall forzar MFA para todos sus miembros. | I |
| RF-014 | QuadShip shall permitir listar y revocar las sesiones activas propias, y a los admins de la org, las de los miembros. | I |
| RF-015 | QuadShip shall ofrecer recuperación de contraseña por email con un token de un solo uso válido 30 min, sin revelar si el email existe. | I |
| RF-016 | When se ejecuta una acción sensible (aprobar, revelar secret, abrir terminal, borrar recurso, cambiar MFA), QuadShip shall exigir re-autenticación si el último factor fuerte tiene más de 15 min. | I |

## F3 — Organizaciones, equipos y RBAC
| ID | Requisito | Verif. |
|---|---|---|
| RF-020 | QuadShip shall soportar múltiples organizaciones por instancia y múltiples orgs por usuario. | I |
| RF-021 | QuadShip shall proveer los roles built-in `owner`, `admin`, `developer`, `deployer` y `viewer`, y roles custom como conjuntos de permisos `recurso:acción`. | U |
| RF-022 | QuadShip shall permitir asignar roles a equipos sobre un alcance (org, proyecto o entorno) mediante `resource_grants`. | I |
| RF-023 | QuadShip shall evaluar la autorización en el caso de uso (`qs-app`), nunca solo en la UI, y deny-by-default. | U |
| RF-024 | QuadShip shall invitar miembros por email con un link de un solo uso que expira en 72 h. | I |

## F4 — Servers y agente
| ID | Requisito | Verif. |
|---|---|---|
| RF-030 | QuadShip shall generar tokens de enrolamiento de un solo uso (TTL 1 h) con el comando de instalación del agente. | I |
| RF-031 | When un agente se enrola, QuadShip shall emitir un certificado de cliente X.509 de 30 días y registrar su fingerprint. | I |
| RF-032 | El agente shall renovar su certificado al llegar a 2/3 de su vida, sin intervención. | I |
| RF-033 | QuadShip shall mostrar el estado del server (online/offline/degraded), la versión del agente, el SO, CPU/RAM/disco y la última conexión. | S |
| RF-034 | When se revoca un server, QuadShip shall cortar su stream gRPC en ≤ 5 s y rechazar reconexiones con ese certificado. | I |
| RF-035 | QuadShip shall validar los prerequisitos del server (Podman, cgroups v2, linger, subuid, Caddy) e informar qué falta. | S |
| RF-036 | QuadShip shall permitir marcar un server como build server dedicado. | I |
| RF-037 | QuadShip shall ejecutar limpieza programada de imágenes, contenedores y build cache sin uso (umbral de disco configurable). | I |

## F5 — Proyectos y entornos
| ID | Requisito | Verif. |
|---|---|---|
| RF-040 | QuadShip shall organizar los recursos en proyecto → entorno (`production`, `staging`, `preview`, custom). | I |
| RF-041 | When un proyecto despliega por primera vez en un server, el agente shall crear el usuario Linux `qs-p-<slug>` con subuid/subgid disjuntos y linger. | S |
| RF-042 | QuadShip shall soportar variables compartidas a nivel org, proyecto y entorno, con precedencia recurso > entorno > proyecto > org. | U |

## F6 — Aplicaciones desde Git
| ID | Requisito | Verif. |
|---|---|---|
| RF-050 | QuadShip shall crear y conectar una GitHub App (flujo de manifest) por org, con los permisos mínimos documentados. | S |
| RF-051 | QuadShip shall soportar repos públicos por URL, privados por GitHub App y privados por deploy key. | I |
| RF-052 | QuadShip shall construir con los build packs `dockerfile`, `railpack` (compat Nixpacks), `static` (con o sin build step) e `image` (imagen preconstruida). | I |
| RF-053 | QuadShip shall permitir configurar base directory, comandos install/build/start, puertos expuestos, build args y watch paths (solo despliega si el push cambia esas rutas). | I |
| RF-054 | When llega un push a la rama configurada con auto-deploy activo, QuadShip shall encolar un deploy con el SHA del push (sin re-resolver la rama). | I |
| RF-055 | QuadShip shall permitir el deploy manual de un commit, tag o rama específicos. | I |
| RF-056 | QuadShip shall reportar el estado del deploy como commit status / check run en GitHub. | I |

## F7 — Imagen, Dockerfile y compose
| ID | Requisito | Verif. |
|---|---|---|
| RF-060 | QuadShip shall desplegar una imagen de registry público o privado (credenciales por org). | I |
| RF-061 | QuadShip shall aceptar un Dockerfile pegado en la UI, sin repo. | I |
| RF-062 | QuadShip shall traducir docker-compose (subset documentado de compose spec) a Quadlet: services, images, build, ports, volumes, env, env_file, healthcheck, depends_on (incl. `service_healthy`), networks, command/entrypoint, labels, restart, resources.limits. | U/I + fuzz |
| RF-063 | If el compose contiene una clave no soportada (`privileged`, `network_mode: host`, `pid: host`, `cap_add` fuera de la allowlist, devices), then QuadShip shall rechazarlo con un error por clave y su ruta YAML. | U |
| RF-064 | QuadShip shall mostrar los Quadlet generados (solo lectura) para que el usuario los audite. | S |

## F8 — Engine Podman + Quadlet
| ID | Requisito | Verif. |
|---|---|---|
| RF-070 | QuadShip shall generar `.container`, `.pod`, `.network`, `.volume` e `.image` determinísticos (misma entrada → mismos bytes). | U (snapshot) |
| RF-071 | El agente shall hacer `PullImage` antes de iniciar cualquier unit y fijar la imagen por digest. | I |
| RF-072 | QuadShip shall aplicar límites de CPU, memoria y PIDs por contenedor (defaults seguros configurables). | I |
| RF-073 | QuadShip shall reconciliar cada 5 min (y on-demand) el estado deseado vs el observado en cada server y corregir el drift, registrando la corrección. | I |
| RF-074 | QuadShip shall ejecutar los contenedores con `NoNewPrivileges`, sin `--privileged`, con capabilities mínimas y read-only rootfs opcional. | I |

## F9 — Proxy, dominios y TLS
| ID | Requisito | Verif. |
|---|---|---|
| RF-080 | QuadShip shall asignar uno o más dominios por recurso/servicio, con path prefix, redirect www↔apex y redirect HTTP→HTTPS. | I |
| RF-081 | QuadShip shall obtener certificados por HTTP-01/TLS-ALPN-01 y, opcionalmente, por DNS-01 (Cloudflare, Route53, DigitalOcean, Hetzner) para wildcards. | S |
| RF-082 | QuadShip shall permitir subir certificados custom (PEM) y validar que la cadena y la clave coincidan. | U |
| RF-083 | QuadShip shall generar dominios automáticos `<app>.<wildcard del server>` cuando el server tiene un dominio wildcard configurado. | I |
| RF-084 | QuadShip shall permitir basic auth, headers custom, rate limit y allowlist de IPs por dominio. | I |
| RF-087 | If un snippet custom de Caddy usa un handler fuera de la allowlist (`file_server`, `import`, `reverse_proxy`, upstreams unix, `tls` custom u otros no listados), then QuadShip shall rechazarlo indicando el handler (RS-066). | U |
| RF-085 | Before de crear un dominio, QuadShip shall verificar que el FQDN no esté asignado a otro recurso en ninguna org de la instancia. | U |
| RF-086 | QuadShip shall alertar cuando un certificado vence en < 14 días sin haberse renovado. | I |

## F10 — Deploys
| ID | Requisito | Verif. |
|---|---|---|
| RF-090 | QuadShip shall desplegar sin downtime con slots blue/green: arrancar el nuevo, esperar healthcheck, mover el upstream en Caddy, drenar (default 30 s) y parar el viejo. | S |
| RF-091 | QuadShip shall guardar el historial de deploys con trigger, actor, SHA, mensaje, digest, duración y estado. | I |
| RF-092 | QuadShip shall permitir rollback a cualquier deploy `healthy` cuyo digest siga disponible (retención configurable, default las últimas 10 imágenes). | S |
| RF-093 | QuadShip shall transmitir los logs de build y deploy en vivo por SSE y persistirlos (retención default 30 días). | I |
| RF-094 | QuadShip shall mostrar logs de runtime (journald) con filtro por texto, rango de tiempo y follow. | S |
| RF-095 | QuadShip shall permitir cancelar un deploy en `queued`, `waiting_ci` o `building`. | I |
| RF-096 | When se encola un deploy nuevo de la misma app y la misma rama, QuadShip shall pasar los anteriores en `queued`/`waiting_ci` a `cancelled` con `reason=superseded` (el estado `superseded` se reserva para deploys `healthy` reemplazados). | U |
| RF-097 | QuadShip shall soportar comandos pre-deploy y post-deploy (ej. migraciones) ejecutados en un contenedor efímero con la imagen nueva. | I |
| RF-098 | QuadShip shall permitir restart, stop y start de un recurso sin redeploy. | I |

## F11 — CI gate
| ID | Requisito | Verif. |
|---|---|---|
| RF-100 | While el modo `webhook` está activo, QuadShip shall dejar los deploys de push en `waiting_ci` y evaluar los required checks del SHA ante cada evento `check_suite`/`check_run`/`workflow_run`/`status`, matcheando cada check por nombre **y** por la integración (app) esperada; `success`, `neutral` y `skipped` cuentan como aprobadas (ADR-0017 §5). | I |
| RF-101 | If algún required check termina en `failure`, `cancelled`, `timed_out`, `action_required`, `stale` o `startup_failure`, then QuadShip shall cancelar el deploy con motivo y link al check. | I |
| RF-102 | If no hay required checks configurados en el repo, then QuadShip shall advertirlo en la app y, si la app tiene `require_checks=true`, bloquear el deploy. | I |
| RF-103 | QuadShip shall publicar la action `quadship/deploy` (repo aparte) que se autentica con OIDC de GitHub y sigue los logs del deploy. | S |
| RF-104 | QuadShip shall validar el token OIDC (firma por JWKS, `iss`, `aud` = URL canónica de la instancia, `exp`, `nbf`), la trust policy (`repository`, `ref`, `environment`, `workflow_ref`, `job_workflow_ref`), que el claim `sha` sea el SHA a desplegar, y rechazar `jti` ya usados hasta su expiración (anti-replay). | U/I |
| RF-105 | QuadShip shall reconciliar por polling cada 5 min los deploys en `waiting_ci` (por si se pierden webhooks) y expirarlos al timeout (default 60 min). | I |

## F12 — Preview deployments
| ID | Requisito | Verif. |
|---|---|---|
| RF-110 | When se abre o actualiza un PR, QuadShip shall desplegar un preview en el entorno `preview` con template de dominio `{{pr_id}}.{{domain}}` (configurable, con `{{random}}`). | S |
| RF-111 | QuadShip shall usar variables de preview separadas de producción y nunca copiar secrets de producción a previews. | U |
| RF-112 | If el PR viene de un fork y el autor no es owner/member/collaborator, then QuadShip shall no desplegarlo salvo `allow_public_pr_previews=true`. | I |
| RF-113 | QuadShip shall comentar y actualizar en el PR la URL y el estado del preview. | I |
| RF-114 | When el PR se cierra o mergea, QuadShip shall destruir el preview y sus volúmenes en ≤ 10 min. | I |

## F13 — Bases de datos
| ID | Requisito | Verif. |
|---|---|---|
| RF-120 | QuadShip shall desplegar PostgreSQL, MySQL, MariaDB, MongoDB, Redis, KeyDB, Dragonfly y ClickHouse con versión elegible. | S |
| RF-125 | QuadShip shall desplegar las bases vectoriales Qdrant, Weaviate, Milvus (standalone) y Chroma, y habilitar la extensión pgvector en PostgreSQL bajo demanda. | S |
| RF-121 | QuadShip shall generar credenciales aleatorias (≥ 32 bytes de entropía) y URLs de conexión interna. | U |
| RF-122 | QuadShip shall exponer públicamente una DB solo bajo acción explícita, con puerto elegido, TLS opcional y allowlist de IPs. | I |
| RF-123 | QuadShip shall permitir config custom por engine (ej. `postgresql.conf`) y scripts de init. | I |
| RF-124 | QuadShip shall habilitar TLS en la DB con certificado emitido por la CA interna, con modos de verificación documentados. | I |

## F14 — Backups
| ID | Requisito | Verif. |
|---|---|---|
| RF-130 | QuadShip shall programar backups por cron con retención por cantidad y por días, a destino local y/o S3 compatible. | I |
| RF-131 | QuadShip shall usar dumps nativos por engine: `pg_dump -Fc`, `mysqldump --single-transaction`, `mongodump --archive`, `clickhouse-backup`, RDB/AOF para los de tipo Redis, snapshots de la API de Qdrant, el módulo de backup de Weaviate, `milvus-backup` para Milvus y archivo del volumen (con el servicio detenido o en snapshot) para Chroma. | I |
| RF-132 | QuadShip shall cifrar los backups antes de subirlos (age, con clave por org) y guardar su SHA-256. | U/I |
| RF-133 | QuadShip shall restaurar desde un backup de la lista o desde un archivo subido, verificando el checksum antes. | S |
| RF-134 | QuadShip shall permitir backups de volúmenes (tar + cifrado) para apps y servicios. | I |
| RF-135 | QuadShip shall ejecutar un restore de prueba programable (en un contenedor efímero) y reportar el resultado. | S |

## F15 — Variables y secrets
| ID | Requisito | Verif. |
|---|---|---|
| RF-140 | QuadShip shall gestionar variables por recurso con flags `is_secret`, `is_build_time`, `is_preview` y `is_literal` (sin interpolación). | U |
| RF-141 | QuadShip shall soportar magic vars: `SERVICE_FQDN_<SVC>`, `SERVICE_URL_<SVC>`, `SERVICE_USER_<X>`, `SERVICE_PASSWORD_<X>`, `SERVICE_PASSWORD_64_<X>`, `SERVICE_BASE64_<X>`, generadas una vez y persistidas cifradas. | U |
| RF-142 | QuadShip shall importar y exportar `.env` (el export de secrets requiere re-autenticación y queda auditado). | I |
| RF-143 | QuadShip shall inyectar los secrets como archivos (Podman secrets) cuando el recurso lo pide, en lugar de variables de entorno. | I |
| RF-144 | QuadShip shall redactar los valores de secrets conocidos en todo log de build, deploy y runtime antes de persistirlo o transmitirlo. | U |

## F16 — Catálogo one-click
| ID | Requisito | Verif. |
|---|---|---|
| RF-150 | QuadShip shall ofrecer un catálogo con búsqueda, categorías y versión de cada template. | S |
| RF-151 | QuadShip shall importar los templates upstream de Coolify desde un commit pinneado y convertirlos (ADR-0014). | I |
| RF-152 | QuadShip shall permitir templates custom por org (compose + metadata). | I |
| RF-153 | QuadShip shall marcar `unsupported` y no publicar los templates que no traducen. | U |

## F17 — Monitoreo y métricas
| ID | Requisito | Verif. |
|---|---|---|
| RF-160 | El agente shall recolectar CPU, memoria, disco y red por server y por contenedor cada 30 s, con retención de 7 días a resolución completa y 90 días agregada por hora. | I |
| RF-161 | QuadShip shall soportar healthchecks HTTP/TCP/comando por recurso con intervalo, timeout, reintentos y start period. | I |
| RF-162 | QuadShip shall emitir eventos `resource.unhealthy`, `server.offline`, `resource.threshold_exceeded`, `disk.low` y `certificate.expiring`. | I |
| RF-163 | QuadShip shall exponer `/metrics` en formato Prometheus (solo interno, con token) para quien use Grafana. | I |

## F18 — Notificaciones
| ID | Requisito | Verif. |
|---|---|---|
| RF-170 | QuadShip shall notificar por email (SMTP o Resend), Slack, Discord, Telegram, Mattermost, Pushover y webhook genérico firmado (HMAC-SHA256). | I |
| RF-171 | QuadShip shall permitir reglas por canal: eventos suscritos y filtros por proyecto/entorno. | U |
| RF-172 | QuadShip shall entregar con outbox, reintentos exponenciales hasta 24 h y dead-letter visible. | I |
| RF-173 | QuadShip shall permitir enviar una notificación de prueba por canal. | S |

## F19 — API REST, tokens y webhooks
| ID | Requisito | Verif. |
|---|---|---|
| RF-180 | QuadShip shall exponer una API REST versionada `/api/v1` con OpenAPI 3.1 publicado. | I |
| RF-181 | QuadShip shall emitir PATs con prefijo `qs_pat_`, scopes, expiración obligatoria (máx. 1 año) y "visto por última vez". | I |
| RF-182 | QuadShip shall exponer webhooks de deploy por recurso (URL + token) para disparar deploys desde sistemas externos. | I |
| RF-183 | QuadShip shall aplicar rate limit por token e IP con headers `RateLimit-*`. | I |

## F20 — Servidor MCP
| ID | Requisito | Verif. |
|---|---|---|
| RF-190 | QuadShip shall exponer `/mcp` (Streamable HTTP) con una tool por cada operación `read`/`write`/`destructive` del Operation Registry. | I (test de paridad) |
| RF-191 | QuadShip shall actuar como OAuth 2.1 Authorization Server para clientes MCP (authorization code + PKCE S256, consentimiento con scopes, tokens de 1 h, refresh rotativo). | I |
| RF-192 | QuadShip shall exponer resources MCP de solo lectura (logs del último deploy, estado del server) y al menos los prompts `diagnose_failed_deploy`, `explain_resource_state` y `plan_rollback`, cada uno con su test de contrato. | I |
| RF-193 | QuadShip shall registrar cada llamada MCP en auditoría con `actor_type=mcp`, grant, tool y argumentos (con secrets redactados). | I |
| RF-194 | QuadShip shall ofrecer un kill switch que revoca todos los grants MCP de una org en un clic. | I |

## F21 — Aprobaciones
| ID | Requisito | Verif. |
|---|---|---|
| RF-200 | When un actor MCP invoca una operación `destructive`, QuadShip shall crear un `approval_request` (estado `pending`) con un diff legible de lo que va a pasar y responder al agente `{status: "pending_approval", approval_request_id}`; los argumentos se guardan cifrados y se muestran redactados. | I |
| RF-201 | QuadShip shall notificar las aprobaciones pendientes a los canales configurados y en la UI (badge). | I |
| RF-202 | QuadShip shall exigir que quien aprueba sea humano, tenga el permiso `approval:decide` sobre el alcance y MFA reciente, y no sea el dueño del grant si la org activa el "four-eyes". | I |
| RF-203 | QuadShip shall expirar las aprobaciones a las 24 h (configurable) y re-validar precondiciones al ejecutar (si el estado cambió, falla). | I |
| RF-204 | When un actor MCP pide un deploy y la huella de runtime del recurso difiere de la del último deploy autorizado por un humano (o no existe ninguno), QuadShip shall crear un `approval_request` con el diff de la huella en lugar de desplegar (RS-014). | I |

## F22 — Panel de issues y PRs
| ID | Requisito | Verif. |
|---|---|---|
| RF-210 | QuadShip shall listar issues y PRs del repo vinculado con labels, autor, estado de CI y del preview. | S |
| RF-211 | QuadShip shall permitir comentar, poner labels y cerrar issues desde el panel (con los permisos de la GitHub App). | I |
| RF-212 | QuadShip shall vincular deploys ↔ PRs ↔ issues (por `Fixes #N` en el commit/PR) y mostrar "este deploy incluye estos cambios". | I |

## F23 — Asistente LLM (opcional)
| ID | Requisito | Verif. |
|---|---|---|
| RF-220 | Where hay un proveedor LLM configurado, QuadShip shall ofrecer "Explicar este issue", "Resumir este PR" y "Diagnosticar este deploy fallido". | I |
| RF-221 | QuadShip shall redactar secrets y PII detectable del input antes de enviarlo y registrar tokens consumidos por org. | U |
| RF-222 | QuadShip shall cortar las llamadas al superar el presupuesto mensual de la org. | U |
| RF-223 | QuadShip shall marcar visualmente toda salida LLM como "generada por IA, puede ser incorrecta". | S |

## F24 — Terminal web
| ID | Requisito | Verif. |
|---|---|---|
| RF-230 | QuadShip shall abrir una terminal (xterm.js sobre WebSocket) dentro de un contenedor, como el usuario del proyecto, vía `ExecSession` del agente. | S |
| RF-231 | QuadShip shall exigir el permiso `terminal:open`, MFA reciente y origen same-site, y cerrar la sesión tras 15 min de inactividad. | I |
| RF-232 | QuadShip shall grabar la sesión (asciicast) cifrada y referenciarla en auditoría. | I |
| RF-233 | QuadShip shall no ofrecer terminal al host. | A |

## F25 — Otros providers Git
| ID | Requisito | Verif. |
|---|---|---|
| RF-240 | QuadShip shall soportar GitLab (cloud y self-hosted), Gitea/Forgejo y Bitbucket Cloud con push-to-deploy, previews y estados de commit. | I (contrato por provider) |
| RF-241 | QuadShip shall soportar cualquier repo Git por URL + deploy key (sin webhooks, con polling opcional). | I |

## F26 — Multi-server y clustering
| ID | Requisito | Verif. |
|---|---|---|
| RF-250 | QuadShip shall desplegar cada recurso en el server elegido y permitir moverlo a otro (con migración de volúmenes opcional). | S |
| RF-251 | QuadShip shall crear una malla WireGuard entre servers de la misma org. | S |
| RF-252 | QuadShip shall desplegar N réplicas de una app en N servers con placement `explicit` o `spread` y balancear con Caddy con health checks activos. | S |
| RF-253 | When un server con réplicas cae, QuadShip shall sacarlo del upstream en ≤ 30 s y alertar. | S |
| RF-254 | QuadShip shall usar un build server y distribuir la imagen por el registry interno. | S |

## F27 — Auditoría
| ID | Requisito | Verif. |
|---|---|---|
| RF-260 | QuadShip shall auditar login/logout/fallos, cambios de RBAC, de secrets (sin valores), deploys, aprobaciones, llamadas MCP, terminales, exports y cambios de configuración. | I |
| RF-261 | QuadShip shall encadenar las entradas por hash y verificar la cadena diariamente (ADR-0015). | U/I |
| RF-262 | QuadShip shall permitir filtrar y exportar la auditoría (CSV/JSON) por rango, actor y acción. | S |

## F28 — CLI
| ID | Requisito | Verif. |
|---|---|---|
| RF-270 | La CLI shall soportar login (device flow o PAT), contextos de instancia y todas las operaciones del registry. | I |
| RF-271 | La CLI shall producir salida legible y `--output json` estable para scripting. | U |

## F29 — Tareas programadas
| ID | Requisito | Verif. |
|---|---|---|
| RF-280 | QuadShip shall programar comandos cron en un contenedor del recurso (generando `.timer` de systemd) y guardar exit code, duración y la cola del output. | I |

## F30 — Almacenamiento
| ID | Requisito | Verif. |
|---|---|---|
| RF-290 | QuadShip shall gestionar volúmenes nombrados, bind mounts (dentro del home del usuario del proyecto) y file mounts con contenido editable en la UI. | I |
| RF-291 | If un bind mount apunta fuera de `/home/qs-p-<slug>/data/`, then QuadShip shall rechazarlo; `~/.config` del usuario del proyecto pertenece a root y no se puede montar (ADR-0017 §6). | U |
| RF-292 | When se borra un recurso, QuadShip shall conservar sus volúmenes salvo confirmación explícita. | I |

## F31 — Auto-actualización y backup de QuadShip
| ID | Requisito | Verif. |
|---|---|---|
| RF-300 | QuadShip shall detectar versiones nuevas, mostrar el changelog y actualizar a demanda o automáticamente (canal stable/beta), verificando la firma cosign. | S |
| RF-303 | El agente shall verificar sus propios updates contra la identidad cosign pinneada en `/etc/quadship/agent-trust.json` y rechazar cualquier artefacto firmado por otra identidad, aunque el control plane lo envíe (RS-065). | I |
| RF-301 | Before de migrar la DB, QuadShip shall hacer un backup de sí mismo y revertir el binario si la migración falla. | S |
| RF-302 | QuadShip shall programar backups de su propia DB (+ KEK exportada cifrada con passphrase) a S3. | I |

## F32 — Tags, clonar y mover
| ID | Requisito | Verif. |
|---|---|---|
| RF-310 | QuadShip shall permitir tags en recursos y operaciones masivas por tag (deploy, restart). | I |
| RF-311 | QuadShip shall clonar un recurso a otro entorno/server sin copiar los secrets marcados `no-clone`. | I |
| RF-312 | QuadShip shall mover un recurso entre proyectos y entornos manteniendo historial y auditoría. | I |

## F33 — Vinculación de bases de datos (database bindings)
| ID | Requisito | Verif. |
|---|---|---|
| RF-320 | QuadShip shall registrar bases de datos externas (no gestionadas) como recurso `external_database` con engine, host, puerto, modo TLS, CA opcional y, opcionalmente, credenciales de administración cifradas. | I |
| RF-321 | When se registra o edita una `external_database`, QuadShip shall probar la conexión desde el server donde corren las apps consumidoras (vía su agente) y mostrar el resultado (latencia, versión, TLS verificado); el aprovisionamiento de usuarios también corre en ese agente (ADR-0017 §10). | I |
| RF-322 | QuadShip shall vincular una app (consumidora) a una base gestionada o externa de la misma organización, eligiendo perfil de privilegios `read_only`, `read_write`, `owner` (DDL en su propio espacio) o `custom` (lista de grants validada). | I |
| RF-323 | When se crea un binding sobre una DB con credenciales de admin disponibles, QuadShip shall crear un usuario dedicado `<DbIdent>_a` (formato de RF-333) con contraseña aleatoria de ≥ 32 caracteres, un espacio aislado (database o schema en SQL, database en MongoDB, prefijo de claves vía ACL en Redis/KeyDB/Dragonfly, colección/tenant en vectoriales) y solo los privilegios del perfil. | I |
| RF-324 | If el engine no soporta usuarios con permisos por espacio (Chroma, Memcached) o no hay credenciales de admin, then QuadShip shall usar una credencial de aplicación distinta de la de admin (o, si el engine no tiene ninguna, solo el control por red), marcar el binding `weak_isolation`, exigir la aceptación explícita de un humano, auditarla y mostrar la advertencia. | U/I |
| RF-325 | QuadShip shall inyectar en la app consumidora las variables de conexión como secrets (por defecto `DATABASE_URL`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`; nombres y prefijo configurables) y detectar colisiones con variables existentes antes de guardar. | U |
| RF-326 | QuadShip shall resolver el host de conexión según la topología: nombre DNS del contenedor (mismo proyecto), loopback del host + puerto asignado (otro proyecto, mismo server) o IP de WireGuard (otro server); nunca la IP pública salvo en DBs externas. | I |
| RF-327 | When el binding cruza proyectos o servers, QuadShip shall abrir el acceso de red solo para el UID del proyecto consumidor (regla nftables `meta skuid`) o el peer WireGuard correspondiente, y cerrarlo al eliminar el binding. | S |
| RF-328 | QuadShip shall rotar las credenciales de un binding sin downtime usando un par de usuarios alternados (`_a`/`_b`) que heredan de un rol dueño de los objetos: activa el inactivo con una contraseña nueva, redespliega la app y luego deshabilita el anterior. | S |
| RF-329 | QuadShip shall permitir rotación programada por binding (por ejemplo cada 90 días) y rotación inmediata ante la revocación de un miembro o un incidente. | I |
| RF-330 | When se elimina un binding, o se borra la app consumidora (`resources.delete` revoca primero todos sus bindings), QuadShip shall revocar el login del usuario (en Qdrant, invalidando el `value_exists` del JWT), retirar las variables y cerrar las reglas de red; borrar el espacio de datos requiere confirmación explícita aparte (por defecto se conserva). | I |
| RF-331 | If se intenta borrar una base de datos con bindings activos, then QuadShip shall bloquear la operación y listar las apps consumidoras, salvo un borrado forzado con step-up que deja auditados los bindings afectados. | I |
| RF-332 | QuadShip shall mostrar en cada base de datos la lista de apps vinculadas, su perfil, la última rotación y la última conexión observada (cuando el engine lo expone). | S |
| RF-333 | QuadShip shall generar los identificadores de usuario y espacio con el patrón `^qs_[a-z2-7]{16}(_[ab])?$` (≤ 21 caracteres, compatible con el límite de 32 de MySQL) y ejecutar el aprovisionamiento con el comando tipado del agente `DbProvision` (sin shell), construyendo el DDL solo con el builder de identificadores citados por engine. | U + fuzz |
| RF-334 | Where el engine es PostgreSQL, QuadShip shall enviar la contraseña como verificador SCRAM-SHA-256 precomputado, de modo que la contraseña en claro nunca aparezca en el SQL ni en los logs del servidor. | U/I |
| RF-335 | QuadShip shall prohibir bindings entre organizaciones distintas y exigir los permisos `database:bind` sobre la DB y `app:write` sobre la app consumidora. | U |
| RF-336 | When se crea o rota un binding, QuadShip shall ejecutar el probe de aislamiento ampliado (RS-095) y, si algún chequeo falla, marcar el binding `weak_isolation` y notificar. | I |

---

## Matriz de paridad con Coolify

Fuente: documentación pública de Coolify (databases, preview deployments, servicios, multi-server) y comparativas Coolify vs Dokploy de 2026. Estado objetivo para v1.

| Capacidad de Coolify | QuadShip | Hito | Nota |
|---|---|---|---|
| Instalación con un comando | F1 | M1 | + verificación de firma con identidad exacta |
| Apps desde GitHub/GitLab/Bitbucket/Gitea/Git | F6, F25 | M2 / M5 | |
| Build packs Nixpacks, Dockerfile, Compose, Static | F6, F7 | M2 | Railpack con compat Nixpacks |
| Deploy de imagen Docker | F7 | M2 | |
| Push-to-deploy y webhooks manuales | F6, F19 | M2 | |
| Preview deployments con comentario en el PR | F12 | M3 | + bloqueo de forks por defecto |
| Rolling updates / zero downtime | F10 | M2 | blue/green |
| Rollback por imagen | F10 | M3 | |
| DBs: Postgres, MySQL, MariaDB, MongoDB, Redis, Dragonfly, KeyDB, ClickHouse | F13 | M2 | + vectoriales (Qdrant, Weaviate, Milvus, Chroma, pgvector) en M5 |
| Backups programados a S3 + restore | F14 | M3 | + cifrado y restore de prueba |
| ~290 servicios one-click | F16 | M5 | conversión automática |
| Magic vars SERVICE_FQDN / PASSWORD… | F15 | M2 | |
| Variables compartidas (team/project/env) | F5, F15 | M2 | |
| Traefik o Caddy como proxy | F9 | M2 | solo Caddy (ADR-0004) |
| SSL automático + wildcard + custom | F9 | M2-M3 | |
| Multi-server ilimitado | F26 | M4 | |
| Docker Swarm | F26 | M6 | clustering propio (ADR-0010) |
| Build server separado | F26 | M4 | |
| Terminal en el browser | F24 | M5 | |
| Logs en tiempo real | F10 | M2 | |
| Métricas CPU/RAM y alertas | F17 | M3 | |
| Notificaciones (Email, Discord, Slack, Telegram, Pushover, webhook) | F18 | M4 | |
| Equipos y roles | F3 | M2-M3 | + roles custom |
| API REST + tokens | F19 | M4 | |
| CLI | F28 | M4 | |
| MCP server | F20, F21 | M4 | + aprobaciones |
| Tareas programadas | F29 | M3 | timers de systemd |
| Almacenamiento persistente / file mounts | F30 | M2 | |
| Health checks | F17 | M2 | |
| Resource limits | F8 | M2 | |
| Clonar/mover recursos, tags | F32 | M5 | |
| Auto-update de la plataforma | F31 | M4 | + firma |
| OAuth/SSO de login | F2 | M3 | OIDC genérico |
| 2FA | F2 | M1 | + passkeys |
| **Extras de QuadShip** | CI gate (F11), rootless por proyecto (ADR-0003), auditoría encadenada (F27), LLM (F23), panel de issues (F22), database bindings con usuario por app y DBs externas (F33) | | |

## API/MCP — cobertura

Cada operación del Operation Registry figura en el OpenAPI y como tool MCP (salvo `critical`). El test `tests/parity_openapi_mcp.rs` falla si una operación existe en una fachada y no en la otra. Agrupación por dominio: `auth.*`, `orgs.*`, `teams.*`, `members.*`, `servers.*`, `projects.*`, `environments.*`, `applications.*`, `databases.*`, `external_databases.*`, `bindings.*`, `services.*`, `deployments.*`, `domains.*`, `certificates.*`, `env.*`, `volumes.*`, `backups.*`, `scheduled_tasks.*`, `notifications.*`, `tokens.*`, `approvals.*`, `audit.*`, `git.*`, `issues.*`, `pulls.*`, `templates.*`, `llm.*`, `instance.*`.
