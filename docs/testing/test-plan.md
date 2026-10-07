# Plan de pruebas

> Cubre las pruebas funcionales, no funcionales, el escaneo de vulnerabilidades, SAST/DAST/IAST/SCA/AST, IaC, fuzzing, pentest y remediación. Cada tipo define: objetivo, alcance, herramientas, entorno, criterio de entrada/salida, frecuencia (etapa de CI) y evidencia. Los workflows están en `.github/workflows/`.

## 1. Entornos de prueba

| Entorno | Qué es | Se usa para |
|---|---|---|
| **LOCAL** | Máquina del dev: `cargo nextest`, `pnpm test`, Postgres por testcontainers (Podman) | Unitarias, integración rápida |
| **CI** | Runners de GitHub (ubuntu-24.04 y ubuntu-24.04-arm) | Unitarias, integración, SAST, SCA, IaC, build |
| **E2E-VM** | VMs efímeras con KVM en el runner, desde las cloud images oficiales de cada distro soportada; QuadShip instalado con el instalador real | Sistema, humo, aceptación automatizada, compatibilidad, portabilidad, DAST, IAST, tráfico, escaneo de vulnerabilidades |
| **STAGING** | VPS real del proyecto (2 vCPU / 4 GB = HW-REF) + 2 servers gestionados, dominio real y ACME staging | Rendimiento, escalabilidad, soak, caos, pentest, usabilidad |
| **DOGFOOD** | Instancia de producción del propio equipo desde M2 | Confiabilidad y disponibilidad reales |

Datos de prueba: fixtures sintéticas y **secrets canario** (valores únicos `QS_CANARY_<uuid>`) sembrados en variables, DBs y logs. Cualquier aparición de un canario fuera de su lugar autorizado es un hallazgo automático (redacción, tráfico, IAST). Nunca se usan datos reales.

## 2. Pruebas funcionales

| Tipo | Objetivo | Alcance / herramientas | Entrada → Salida | Frecuencia |
|---|---|---|---|---|
| **Unitarias** | Verificar cada unidad aislada | `qs-domain` (transiciones de estado, value objects), `qs-app` (casos de uso con ports fake), generadores (snapshots con `insta`), parsers (`proptest`). `cargo nextest`; Vitest para composables y stores de Vue | Compila → 100 % verde; cobertura ≥ 80 % en domain/app, ≥ 60 % global (cargo-llvm-cov) | Cada push/PR (`ci.yml`) |
| **Integración de módulos** | Verificar los adapters contra dependencias reales y entre módulos | `qs-db` con Postgres real (testcontainers); `qs-proxy` contra Caddy real; `qs-engine` + agente contra Podman ≥ 5.4 real (VM E2E Debian 13: el runner `ubuntu-24.04` trae Podman 4.9 y no sirve); `qs-git` con un servidor GitHub mock (wiremock) y tests de contrato por provider; `qs-mcp` con el cliente rmcp; `DbProvisioner` contra cada engine real (incluido el **test de aislamiento A no lee B**, RS-095) | Unitarias verdes → 100 % verde | Cada PR (`ci.yml`, job `integration`) |
| **Sistema** | Verificar el producto completo instalado como en producción | Escenarios E2E en E2E-VM: instalar → reclamar → enrolar server → app desde Git → dominio + TLS (ACME staging/Pebble) → deploy con CI gate → preview → DB + binding → backup/restore → MCP con aprobación → rollback. Playwright (UI) + CLI + API | Integración verde → todos los escenarios críticos verdes | PRs a `main` (subset) y nightly (completo) (`e2e.yml`) |
| **Regresión** | Que nada de lo que funcionaba se rompa | Suite completa (unit + integración + sistema) + corpus de bugs pasados (cada fix agrega su test) + snapshots de los generadores + diff de OpenAPI | — → 0 fallos; 0 snapshots cambiados sin aprobación | Nightly y antes de cada release |
| **Humo (smoke)** | Validar en < 5 min que el build es desplegable | Instalar el artefacto → login → deploy de `hello-world` → `curl https` 200 → desinstalar | Build OK → 5/5 checks | Cada artefacto de release y cada merge a `main` |
| **Sanidad (sanity)** | Validar rápido un fix o un cambio puntual | Subconjunto de tests etiquetado por área (`nextest -E 'test(/binding/)'`, `playwright --grep @bindings`) | Fix aplicado → el área verde | Al cerrar un bugfix / hotfix |
| **Aceptación** | Validar contra las HU y los criterios EARS | Automatizada: 1 escenario Playwright/API por HU (HU-01..HU-40). Manual (UAT): guía de migración desde Coolify (UAT-MIG-01) y flujo de primera app con usuarios reales | Sistema verde → 100 % de las HU P0/P1 aceptadas | Al cierre de cada hito |

## 3. Pruebas no funcionales

| Tipo | Objetivo y métrica | Herramientas / método | Criterio de salida | Frecuencia |
|---|---|---|---|---|
| **Rendimiento** | RNF-001..005 | k6 (`perf/api_mixed.js`, `perf/deploy_overhead.js`), criterion para micro-benchmarks (traductor, escapes), Lighthouse CI para la SPA | p95 dentro del umbral en HW-REF; sin regresión > 10 % contra la línea base | Nightly en STAGING + benchmarks por PR |
| **Usabilidad** | RNF-050..053 | Test moderado con 5 usuarios por persona (indie, equipo) en M2 y M5; SUS; tasa de éxito por tarea; axe-core en Playwright | SUS ≥ 75; 5/5 completan "primera app" en ≤ 10 min; 0 violaciones axe críticas | M2, M5 + axe en cada PR |
| **Escalabilidad** | RNF-010..012 | `agent-sim` (simulador de N agentes por gRPC) + k6; 50 servers / 1000 recursos / 20 deploys concurrentes | RNF-001 se sigue cumpliendo; sin pérdida ni duplicación de jobs | M4 y M6 |
| **Disponibilidad** | RNF-020/024 | Caos: `systemctl stop quadshipd` con tráfico a las apps; healthcheck externo en DOGFOOD | 0 errores en las apps con el panel caído; ≥ 99.5 % mensual en DOGFOOD | Nightly (caos) + continuo (DOGFOOD) |
| **Recuperabilidad** | RNF-030..032 | Simulacro de restore del control plane en un host nuevo (E2E `restore_control_plane`); restore de cada engine; reconexión de agentes | RTO ≤ 1 h; RPO ≤ 24 h; restore íntegro (checksum + conteos) | Nightly (automatizado) + trimestral (manual) |
| **Estrés** | Encontrar el punto de quiebre y verificar que se degrada con gracia | k6 en rampa hasta el fallo; cola con 10× la carga; agente con 500 contenedores; compose de 200 servicios | Degrada con 429/503 y sin corrupción; se recupera solo al bajar la carga | M4, M6 |
| **Compatibilidad** | RNF-060..063 | Playwright (Chromium, Firefox, WebKit); matriz de distros; corpus de templates de Coolify (% traducible); MCP Inspector + Claude Code; contrato por git provider | 100 % verde en la matriz; ≥ 90 % de templates traducibles | Nightly |
| **Confiabilidad** | RNF-021..023 | Soak de 72 h con deploys cada 5 min (fugas de memoria, conexiones); kill -9 en cada fase de deploy; cortes de red agente↔control plane (`tc`/nftables) | 0 deploys en estado no terminal; RSS estable (< 10 % de deriva); 0 jobs duplicados | M3, M6 (soak) + nightly (caos corto) |
| **Portabilidad** | RNF-070/071 | Build y E2E en amd64 y arm64; instalador en Debian 13, Ubuntu 26.04, Fedora N/N-1, Alma/Rocky 9.6+/10, y rechazo limpio en Ubuntu 24.04 (Podman 4.9) | 100 % verde en la matriz | Nightly |
| **Seguridad** | RNF-040/041 | Ver §4-§9 | 0 críticas/altas abiertas | Continua |

## 4. Análisis estático (SAST) — fase de implementación

| Herramienta | Qué detecta | Gate |
|---|---|---|
| `cargo clippy` (pedantic + lints de seguridad) | unwrap/panic, patrones inseguros, calidad | Bloquea el PR |
| **CodeQL** (Rust con build-mode `none`, JavaScript/TypeScript) | Flujos de datos inseguros, inyección | Alertas high/critical bloquean |
| **Semgrep** (reglas OWASP + reglas custom `qs-*`: SQL con `format!`, shell, comparación no constante, `reqwest` directo, `v-html`) | Patrones propios del proyecto | Bloquea el PR |
| `cargo geiger` | Uso de `unsafe` en el árbol | Reporte; nuevo `unsafe` propio bloquea |
| ESLint (security + vue) + `vue-tsc` | Frontend | Bloquea el PR |
| gitleaks | Secrets commiteados | Bloquea el PR |

## 5. Análisis de composición de software (SCA)

- `cargo-deny check` (advisories RustSec, licencias RL-021, bans, sources) y `cargo audit`.
- `osv-scanner` sobre `Cargo.lock` y `pnpm-lock.yaml`.
- Trivy sobre las imágenes que QuadShip distribuye (Postgres del control plane, registry, Caddy) y sobre el rootfs de la VM de E2E.
- SBOM CycloneDX por release (`cargo cyclonedx` + `syft` para imágenes), adjunto y firmado.
- Dependabot con alertas de seguridad.
- **Gate:** advisory crítica/alta sin mitigar bloquea el merge y el release.

## 6. Pruebas dinámicas (DAST)

- **OWASP ZAP** (full scan autenticado) contra la instancia E2E-VM, con contexto de 2 orgs y 3 roles para detectar BOLA. Se usa el OpenAPI como seed (`zap-api-scan`) y el crawl de la SPA.
- Escenarios dirigidos: rate limit de login, CSRF/CSWSH, headers, cookies, CORS, errores sin filtraciones, SSRF en los endpoints configurables (con un servidor canario interno), webhooks forjados.
- `testssl.sh` contra Caddy (TLS del panel y de las apps).
- Fuzzing de API con `schemathesis` desde el OpenAPI (propiedades: nunca 5xx, respuestas conformes al schema).
- **Gate:** 0 alertas High; las Medium se triagean según [vulnerability-management.md](vulnerability-management.md).
- Frecuencia: nightly + antes del release.

## 7. Pruebas interactivas (IAST)

**Limitación declarada:** no existe hoy un agente IAST comercial para Rust. QuadShip implementa **IAST por sensores** en una build instrumentada (`--features iast`, nunca en release):

| Sensor | Dónde | Qué detecta |
|---|---|---|
| Autorización | `OperationRegistry::dispatch` | Operaciones ejecutadas sin pasar por `Authorizer` (debe ser 0) o con org distinta a la del actor |
| Sumideros de config | `IniWriter`, `CaddyRender`, `DbProvisioner` | Valores rechazados por escape, con el request de origen (intentos de inyección) |
| Salida de red | `OutboundUrl` | Conexiones a rangos privados/metadata que no estén en la allowlist (SSRF) |
| Canarios | Capa de respuesta HTTP/MCP/SSE y logger | Aparición de cualquier `QS_CANARY_*` fuera de su sumidero autorizado |
| Procesos | Ejecutor del agente | Cualquier spawn fuera de la allowlist de binarios |

Durante el DAST (§6) y la suite de sistema, los sensores emiten eventos `iast.*` que se correlacionan con el request de ZAP o de Playwright por `request_id`. **Gate:** 0 eventos de severidad alta.

## 8. Escaneo de vulnerabilidades (infraestructura y tráfico)

| Objetivo | Herramientas | Qué se verifica | Evidencia |
|---|---|---|---|
| **Aislamiento de red en el host** | nmap/ncat desde contenedores de cada proyecto (VM con control plane y dos proyectos co-ubicados) | Default-deny por UID: un proyecto no alcanza puertos de otro, ni el registry, `/metrics` o el socket de Postgres (RS-092, T-46) | Reporte JSON |
| **Servidor de aplicación** (host del control plane y servers gestionados) | Trivy (rootfs), Lynis (hardening), nmap + nuclei (servicios expuestos), `systemd-analyze security quadshipd` | Solo 80/443/8443 expuestos; paquetes sin CVE críticas; score de `systemd-analyze` ≤ 2.0 ("OK") | Reportes JSON adjuntos al run |
| **Base de datos** (Postgres del control plane y las DBs gestionadas) | Benchmark CIS de PostgreSQL con cinc-auditor/InSpec, nmap `pgsql-*`, revisión de `pg_hba.conf` y roles | Sin superuser para la app; el Postgres del control plane sin escucha en red (solo unix socket); las DBs gestionadas expuestas con TLS; auth scram-sha-256; auditoría habilitada | Reportes adjuntos |
| **Capturas y análisis de tráfico** | `tcpdump` en cada salto durante la suite de sistema + `tshark` con asserts + revisión manual en Wireshark | Todos los flujos F1-F18 del DFD cifrados (TLS/mTLS/WireGuard), salvo el challenge ACME HTTP-01 y el redirect 80→443; ningún canario en claro; HSTS presente; mTLS con la CA correcta | pcaps + reporte `tshark` en el artefacto del run |

## 9. Infraestructura como código (IaC)

- Artefactos IaC del proyecto: instalador (`deploy/install.sh`), units de systemd y Quadlets del control plane (`deploy/`), Containerfiles de las imágenes propias, workflows de GitHub Actions y, si se publica, el módulo Terraform/Ansible de ejemplo.
- Herramientas: **KICS** (Dockerfile/compose/Ansible/Terraform), **hadolint** (Containerfiles), **ShellCheck** (instalador), **zizmor** + **actionlint** (workflows), `systemd-analyze verify` sobre las units y `podman-system-generator --dryrun` sobre los Quadlets generados.
- Gate: 0 hallazgos High; las units y Quadlets generados pasan la verificación.

## 10. Fuzzing

`cargo-fuzz` (libFuzzer), un target por parser de input externo, con corpus semilla versionado:

| Target | Input | Semilla |
|---|---|---|
| `compose_translate` | YAML de compose | Templates de Coolify + compose reales |
| `ini_escape` / `quadlet_render` | Valores arbitrarios | Casos de inyección conocidos |
| `caddy_render` | Rutas/dominios | Dominios IDN, paths raros |
| `webhook_github` / `webhook_gitlab` | Headers + body | Payloads reales anonimizados |
| `oidc_token` | JWT | Tokens válidos y mutados |
| `db_ident` / `provision_sql` | Identificadores y perfiles | Palabras reservadas, Unicode |
| `dotenv_import` | Archivos `.env` | `.env` reales con casos borde |
| `mcp_jsonrpc` | Mensajes JSON-RPC | Capturas del MCP Inspector |
| `agent_proto` | Mensajes protobuf | Capturas de la suite de sistema |
| `cron_expr` | Expresiones cron | Casos borde |

Frecuencia: 10 min por target en cada PR que toca el crate (`fuzz.yml`, modo smoke) y 1 h por target nightly. Gate: 0 crashes; todo crash se convierte en un test de regresión. Opcional: postular a OSS-Fuzz tras el 1.0.

## 11. Pruebas de penetración

Metodología: **OWASP WSTG** + PTES. Reglas de enfrentamiento escritas y firmadas (alcance, ventanas, contactos), por el marco legal de delitos informáticos ([../requirements/legal.md](../requirements/legal.md)). Solo sobre STAGING.

| Modalidad | Conocimiento | Enfoque | Cuándo |
|---|---|---|---|
| **Caja negra** | Solo la URL pública del panel y de una app | Superficie expuesta, auth, enumeración, TLS, takeover de la instalación, webhooks, ACME on-demand | M6 (externo o independiente) |
| **Caja gris** | Cuentas de 3 roles en 2 orgs, un PAT y un grant MCP | BOLA/BFLA, escalada de privilegios, bypass de aprobaciones, abuso de MCP (ASI01-ASI10), bindings cruzados, SSRF, terminal | M4 (interno) y M6 (externo) |
| **Caja blanca** | Código, threat model, acceso a los hosts | Agente (enum de comandos, root), traductor de compose, escapes, cripto, aislamiento rootless, escape de contenedor, cadena de suministro | M6 |

Entregable: informe con hallazgos puntuados por CVSS 4.0 + DREAD, evidencia y recomendación. Cada hallazgo genera un issue privado (GitHub Security Advisory) y una **re-prueba** tras la remediación.

## 12. AST — vista consolidada

AST (Application Security Testing) es el programa que integra SAST (§4) + SCA (§5) + DAST (§6) + IAST (§7) + fuzzing (§10) + pentest (§11). Todos los hallazgos de cualquier fuente van al mismo flujo de triage, deduplicados por CWE y ubicación, con un solo registro de riesgos ([vulnerability-management.md](vulnerability-management.md)). El tablero de seguridad del repo (GitHub Code Scanning) consolida SARIF de CodeQL, Semgrep, Trivy, KICS, zizmor y ZAP.

## 13. Remediación (objetivo: 0 % de vulnerabilidades críticas/altas)

Ver [vulnerability-management.md](vulnerability-management.md): SLA por severidad, criterios para aceptar riesgos, re-prueba obligatoria y gate de release.

## 14. Pruebas de privacidad

| Prueba | Verifica |
|---|---|
| Export de datos | RL-003: el ZIP contiene todos los datos personales del usuario y solo los suyos |
| Supresión | RL-004: tras borrar la cuenta no queda PII; la cadena de auditoría sigue verificando |
| Redacción hacia el LLM | RL-009/RS-081: ningún canario en el payload saliente |
| Retención | RL-006: los jobs de retención eliminan las particiones vencidas |

## 15. Matriz de trazabilidad (resumen)

| Requisitos | Tipos de prueba principales |
|---|---|
| RF de F1-F33 | Unitarias, integración, sistema, aceptación |
| RNF-001..005 | Rendimiento |
| RNF-010..012 | Escalabilidad, estrés |
| RNF-020..024 | Disponibilidad, confiabilidad |
| RNF-030..032 | Recuperabilidad |
| RNF-050..053 | Usabilidad |
| RNF-060..063 | Compatibilidad |
| RNF-070/071 | Portabilidad |
| RS-001..095 | SAST, DAST, IAST, fuzz, pentest, tests de seguridad dedicados |
| RL-001..011 | Pruebas de privacidad |
| T-01..T-42 | Al menos un test o escaneo por amenaza (columna "Prueba" de [../requirements/abuse-cases.md](../requirements/abuse-cases.md)) |
