# Requisitos de seguridad (RS)

> Cada RS se mapea a la propiedad que protege — **C** confidencialidad, **I** integridad, **D** disponibilidad, **T** trazabilidad, **A** autenticidad — y a la sección de OWASP ASVS 5.0 correspondiente (a nivel sección, `Vx.y`). Las amenazas que mitiga están en [../security/threat-model.md](../security/threat-model.md).

## Controles por propiedad

| Propiedad | Controles principales |
|---|---|
| Confidencialidad | TLS en todos los saltos, envelope encryption de secrets, RBAC deny-by-default, aislamiento rootless por proyecto, redacción de logs, backups cifrados |
| Integridad | Validación por value objects, queries parametrizadas (sqlx), firmas HMAC en webhooks, digest de imágenes fijado, binarios firmados (cosign), checksums de backups, AAD en el cifrado |
| Disponibilidad | systemd supervisa los workloads independientemente del panel, rate limiting, límites de recursos por contenedor, backups + restore probados, reintentos con backoff |
| Trazabilidad | Audit log append-only encadenado por hash, `request_id` de punta a punta, auditoría de MCP y de terminales |
| Autenticidad | MFA (TOTP/passkeys), OIDC, mTLS con el agente, OIDC de GitHub Actions, verificación de firma de webhooks, firma Ed25519 de los checkpoints de auditoría |

## Requisitos

### Autenticación y sesiones
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-001 | Las contraseñas se hashean con argon2id (m=19456 KiB, t=2, p=1 como mínimo), con política de longitud 12-128 y chequeo contra lista de contraseñas filtradas. | C/A | V6.2 |
| RS-002 | MFA con TOTP (ventana ±1, anti-replay del último código usado) y WebAuthn; los códigos de recuperación se guardan hasheados. | A | V6.4, V6.5 |
| RS-003 | Rate limit de login: 5 intentos/min por cuenta y 20/min por IP, con backoff progresivo; respuesta genérica (sin enumeración de usuarios). | A/D | V6.3, V2.4 |
| RS-004 | Cookie de sesión `__Host-qs_session`: `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/`; el token de sesión es de 256 bits aleatorios y se guarda hasheado (SHA-256). Las cookies transitorias de los flujos OIDC y del manifest de la GitHub App (state, nonce, PKCE) usan `SameSite=Lax`, `__Host-` y vida ≤ 10 min, porque el callback cross-site tiene que recibirlas. | C/A | V3.3, V7.2 |
| RS-005 | Timeout de sesión: 12 h absoluto y 2 h por inactividad (configurables); se rota al hacer login y al subir de nivel con MFA; logout invalida en el servidor. | A | V7.3 |
| RS-006 | Re-autenticación (step-up) para acciones sensibles si el factor fuerte tiene más de 15 min. | A | V7.5 |
| RS-007 | Los PATs y tokens MCP se guardan hasheados, se muestran una sola vez, tienen expiración obligatoria y scopes mínimos. | C/A | V13.3, V10.4 |
| RS-008 | OIDC: validación de `iss`, `aud`, `exp`, `nonce` y PKCE S256; la vinculación de cuentas solo se hace con email verificado. | A | V10.5, V6.8 |

### Autorización
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-010 | Autorización deny-by-default en la capa de casos de uso; cada operación declara los permisos requeridos en el Operation Registry. | C/I | V8.2 |
| RS-011 | Toda consulta de datos se filtra por `organization_id` del actor (contra IDOR/BOLA); los IDs son UUIDv7 no secuenciales; las respuestas 404 no revelan existencia entre orgs. | C | V8.2, V8.3 |
| RS-012 | Las operaciones `destructive` invocadas por MCP requieren aprobación humana; las `critical` no se exponen por MCP. | I | V8.1 |
| RS-013 | Separación de funciones opcional (four-eyes) en aprobaciones. | I | V8.1 |
| RS-014 | Las operaciones que cambian la huella de runtime de un recurso (`applications.update_runtime`, `compose.update`, `scheduled_tasks.create/update`) son `destructive`; un `deployments.create` de un actor MCP requiere aprobación si la huella difiere del último deploy autorizado por un humano (ADR-0017 §1). | I/C | V8.3 |

### Validación, codificación e inyección
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-020 | Toda entrada externa (HTTP, MCP, webhooks, compose, templates) se parsea a value objects con límites de tamaño; se rechaza lo desconocido (`deny_unknown_fields`). | I | V2.2, V1.5 |
| RS-021 | SQL solo con queries parametrizadas (macros de sqlx); prohibido construir SQL con `format!` (lint de Semgrep). | I | V1.2 |
| RS-022 | Prohibido invocar shells (`sh -c`) desde el control plane y el agente; los procesos externos se lanzan con `Command` y argumentos separados, validados contra allowlist. | I | V1.2 |
| RS-023 | La generación de Quadlet/INI y de JSON de Caddy escapa o rechaza los caracteres de control (`\n`, `\r`, `\0`) en todos los valores (contra la inyección de directivas). | I | V1.2 |
| RS-024 | YAML de compose: límites de profundidad, tamaño (1 MiB) y alias (contra billion laughs); sin tags custom. | D/I | V1.5 |
| RS-025 | Prevención de SSRF: los webhooks de notificación, los endpoints de S3, los providers OIDC/Git self-hosted y las URLs de LLM se validan contra una denylist de rangos privados/link-local/metadata (salvo allowlist explícita del admin), se re-validan después de resolver DNS y no se siguen redirects hacia rangos privados. | C | V1.3 |
| RS-026 | Frontend: sin `v-html` con datos no confiables; la salida del LLM y el Markdown de issues se sanitizan con DOMPurify. | I | V3.2 |

### Frontend y API web
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-030 | CSP estricta (`default-src 'self'`; sin `unsafe-inline` ni `unsafe-eval`; `frame-ancestors 'none'`), HSTS con preload, `X-Content-Type-Options`, `Referrer-Policy: same-origin`, `Permissions-Policy` restrictiva. | C/I | V3.4 |
| RS-031 | CSRF: `SameSite=Strict` + header custom obligatorio (`X-QS-CSRF`) en las mutaciones de la SPA; verificación de `Origin`. | I | V3.5 |
| RS-032 | CORS cerrado (sin orígenes externos) salvo los endpoints OAuth/MCP, que se configuran explícitamente. | C | V3.5 |
| RS-033 | WebSocket (terminal) y SSE validan `Origin`, la sesión y los permisos al conectarse, y se cortan si la sesión se revoca. | A | V4.4 |
| RS-034 | Límites de tamaño de body (1 MiB por defecto; 50 MiB en uploads de backup en streaming), timeouts y rate limits por ruta. | D | V4.1 |
| RS-035 | Errores RFC 9457 sin stack traces, versiones ni rutas internas. | C | V16.5 |

### Criptografía y secrets
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-040 | Envelope encryption AES-256-GCM con DEK por org y KEK en systemd-creds (ADR-0013); AAD = `tabla:columna:id`. | C/I | V11.3, V13.3 |
| RS-041 | Los secrets nunca se devuelven por API/MCP, salvo "revelar" con step-up, solo en UI y auditado; nunca se escriben en logs (redacción). | C | V14.2 |
| RS-042 | CSPRNG del SO (`getrandom`) para todo token, password y nonce. | C | V11.5 |
| RS-043 | TLS 1.2+ (preferido 1.3) con suites modernas en todo salto de red: Caddy, el listener mTLS de agentes en `quadshipd` (rustls, :8443 directo) y las DBs expuestas. El Postgres del control plane no escucha en red: solo unix socket con `scram-sha-256`. | C/I | V12.1 |
| RS-044 | La CA interna del agente: clave Ed25519/ECDSA P-256 cifrada con la KEK; certificados de 30 días; CRL en DB. | A | V12.3 |
| RS-045 | Los backups se cifran con age antes de salir del server. | C | V14.2 |
| RS-046 | Prohibido implementar primitivas criptográficas propias; solo RustCrypto/ring/aws-lc-rs auditados. | C/I | V11.2 |

### Integridad de la cadena de suministro y la plataforma
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-050 | Los releases se firman con cosign (keyless OIDC), con provenance SLSA y SBOM CycloneDX adjuntos. | I/A | V15.2 |
| RS-051 | cargo-deny bloquea advisories RustSec, licencias no permitidas, crates yanked y fuentes no-crates.io; `pnpm audit`/OSV para JS. | I | V15.2 |
| RS-052 | Las GitHub Actions del repo se pinnean por SHA, con `permissions` mínimos y linteadas con zizmor. | I | V15.2 |
| RS-053 | Los webhooks entrantes verifican HMAC-SHA256 en tiempo constante y descartan duplicados por delivery ID (ventana de 7 días). | A/I | V4.1 |
| RS-054 | Las imágenes se despliegan fijadas por digest; opcionalmente se verifica la firma cosign de la imagen (política por org). | I | V15.2 |
| RS-055 | El auto-update y el instalador verifican firma (identidad cosign exacta, sin regex) y checksum antes de reemplazar binarios (ADR-0017 §12). | I | V15.2 |

### Aislamiento de workloads
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-060 | Podman rootless con un usuario Linux por proyecto y subuid/subgid disjuntos. | C/I | — (CIS Benchmark / Podman hardening) |
| RS-061 | Contenedores con `NoNewPrivileges`, seccomp por defecto, sin `--privileged`, capabilities mínimas y allowlist de `cap_add`. | I | — (CIS Benchmark / Podman hardening) |
| RS-062 | Hardening de systemd para `quadshipd`: `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp`, `NoNewPrivileges`, `CapabilityBoundingSet=` vacío, `SystemCallFilter=@system-service`, `RestrictAddressFamilies`. | I | — (systemd hardening) |
| RS-063 | Caddy corre como el usuario de sistema `caddy` (sin root, con `CAP_NET_BIND_SERVICE`); la admin API solo en un unix socket 0600; el storage de certificados es 0700 (ADR-0017). | I | V13.4 |
| RS-064 | El agente solo acepta comandos del enum cerrado; no existe un comando "shell"; `ExecSession` solo hace `podman exec` en contenedores del proyecto autorizado. | I | V8.3 |
| RS-065 | El agente re-valida cada comando con independencia del control plane: usuarios solo `qs-p-*` con UID ≥ 100000, units sin opciones privilegiadas, schema restringido para la config de Caddy, y `SelfUpdate` verificado contra una identidad cosign pinneada localmente que el control plane no puede cambiar (ADR-0017 §3). | I/A | V15.2, V8.3 |
| RS-066 | Los snippets custom de Caddy se validan contra una allowlist de handlers (sin `file_server`, `import`, `reverse_proxy`, upstreams unix ni `tls` custom). | I/C | V13.4, V1.2 |

### Logging, auditoría y manejo de errores
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-070 | Audit log append-only encadenado por hash, una cadena por org serializada con advisory lock, checkpoint diario firmado; la PII (IP, user agent) va en `audit_pii` y la cadena solo guarda un commitment (ADR-0015, ADR-0017 §9). | T/I | V16.2, V16.4 |
| RS-071 | Se registran los eventos de seguridad: login OK/fallido, MFA, cambios de permisos, uso de tokens, aprobaciones, revelado de secrets, exports, terminales, cambios de configuración. | T | V16.3 |
| RS-072 | Los logs no contienen secrets, tokens, contraseñas ni PII innecesaria (test automático de redacción). | C | V16.2 |
| RS-073 | Fail-closed: ante un error de autorización, de verificación de firma o de descifrado, la operación se rechaza (nunca fail-open). En Rust: prohibido `unwrap`/`expect` en código de producción fuera de invariantes documentadas (lint de clippy). | I | V16.5, V15.3 |
| RS-074 | Sincronización horaria (chrony/timesyncd) verificada por el agente; los timestamps de auditoría están en UTC. | T | V16.2 |

### Database bindings (F33)
| ID | Requisito | Prop. | ASVS |
|---|---|---|---|
| RS-090 | Cada binding usa un usuario de DB propio con mínimo privilegio sobre su espacio; nunca se inyectan en una app las credenciales de admin de la DB. Si el engine no permite usuarios propios, se usa una credencial de aplicación distinta de la de admin o, como excepción explícita, aceptada y auditada, solo control por red (`weak_isolation`). | C/I | V8.2, V13.2 |
| RS-091 | Las credenciales de admin de DBs externas se cifran con envelope encryption, solo las usa el worker en el aprovisionamiento y nunca se exponen por API/MCP. | C | V13.3 |
| RS-092 | Default-deny nftables por UID en cada host: los puertos publicados por un proyecto solo los alcanzan el UID de `caddy` y el del propio proyecto; los servicios del control plane no son alcanzables desde UIDs de proyecto; los bindings abren reglas puntuales por UID o peer WireGuard, y el consumidor usa el forward explícito de pasta (`-T <puerto>`), nunca `--map-host-loopback` (ADR-0017 §6). | C | V13.2 |
| RS-093 | Las conexiones a DBs externas exigen TLS con verificación de certificado (`verify-full` o equivalente) salvo override explícito auditado. | C/I | V12.2 |
| RS-094 | Los identificadores generados se validan contra `^qs_[a-z2-7]{16}(_[ab])?$` y se citan por engine mediante un único builder de DDL; las contraseñas son alfanuméricas aleatorias (sin caracteres que requieran escape). | I | V1.2 |
| RS-095 | Probe de aislamiento obligatorio por engine: el binding A no puede leer, escribir, borrar, listar nombres, hacer flush, conectarse a la base de B ni suscribirse a sus canales; si falla, el binding se degrada a `weak_isolation`. | C/I | V8.2 |
| RS-096 | Redis/KeyDB/Dragonfly: perfil ACL por binding con `resetkeys`/`resetchannels` por prefijo, `-@all` + allowlist de familias y denegación explícita (`-keys -scan -flushall -flushdb -swapdb -select -move -migrate -randomkey -debug -config`) de `FLUSHALL`, `FLUSHDB`, `SWAPDB`, `SELECT`, `KEYS`, `SCAN`, `RANDOMKEY`, `MOVE`, `MIGRATE`, `SCRIPT/FUNCTION FLUSH` y `@dangerous`/`@admin`/`@scripting`. | C/I | V8.2 |
| RS-097 | PostgreSQL: al crear el espacio, `REVOKE ALL ON DATABASE … FROM PUBLIC` y `REVOKE ALL ON SCHEMA public/<ns> FROM PUBLIC`; `CONNECT` solo al rol del binding. | C | V8.2 |
| RS-098 | Registry interno con repos por `org/proyecto` y tokens de pull por proyecto; los secrets de build se pasan con `buildah --secret`, nunca como `ARG` ni en capas (ADR-0017 §7). | C | V13.3, V14.2 |
| RS-099 | El mTLS de agentes termina en `quadshipd` (rustls, :8443 directo); la revocación y el binding a `machine-id` se verifican contra la DB, sin depender de headers de un proxy. | A | V12.3 |

### LLM y agentes
| ID | Requisito | Prop. | ASVS / OWASP |
|---|---|---|---|
| RS-080 | El LLM no tiene tools ni capacidad de acción; su salida es texto sanitizado. | I | LLM06, LLM05 |
| RS-081 | El input al LLM se redacta (secrets y patrones de alta entropía) y se delimita como dato no confiable. | C | LLM01, LLM02 |
| RS-082 | Presupuesto de tokens y timeout por org (contra el consumo no acotado). | D | LLM10 |
| RS-083 | Los grants MCP tienen identidad propia, scopes mínimos, expiración corta, rate limit y kill switch. | A | ASI03, ASI10 |
| RS-084 | Las descripciones de tools MCP son estáticas (no se arman con datos de usuario) y los resultados de las tools marcan el contenido no confiable (logs, issues). | I | ASI01, ASI06 |
| RS-085 | Los tokens de MCP se emiten con audience ligado al recurso (RFC 8707 resource indicators): el servidor MCP rechaza tokens emitidos para otro recurso. | A | V10.3, V10.4 |
| RS-086 | `/mcp` valida el header `Origin` (contra DNS rebinding) y rechaza orígenes no permitidos. | A/I | V3.5, V4.1 |
| RS-087 | Política de registro de clientes MCP: clientes pre-registrados por org y Client ID Metadata Documents (CIMD) con allowlist de dominios; el registro dinámico (DCR) está apagado por defecto y solo lo habilita un owner. | A | V10.4 |
