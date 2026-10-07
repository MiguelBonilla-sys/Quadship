# Spec: QuadShip

> Versión del documento: 1.0 · Fecha: 2026-10-07 · Estado: aprobado para M1
> Documentos hermanos: [architecture.md](architecture.md) · [tasks.md](tasks.md) · [requirements/](requirements/) · [design/](design/) · [security/](security/) · [testing/](testing/) · [adr/](adr/)

## Problema

Quien despliega en su propio VPS hoy elige entre Coolify (PHP/Laravel, Docker rootful, Traefik) y Dokploy (Node, Docker Swarm). Los dos corren un daemon con privilegios de root y montan el socket de Docker en el panel: si comprometen el panel, el atacante es root en todos los servers. Ninguno de los dos condiciona el deploy al CI: el push dispara el build aunque el workflow de GitHub Actions esté en rojo. Y el panel solo se puede automatizar por REST, sin un contrato que un agente IA pueda usar con permisos acotados y aprobación humana.

QuadShip resuelve esto para **devs indie y equipos chicos (2-10 personas) que operan sus propios VPS**. Es un PaaS self-hosted en Rust: Podman rootless con un usuario Linux por proyecto, supervisión nativa con systemd/Quadlet, Caddy con HTTPS automático, deploy que solo avanza cuando el CI está en verde y un servidor MCP de primera clase con aprobaciones humanas para las acciones destructivas.

## Success Metrics (v1)

| Métrica | Target | Cómo se mide |
|---|---|---|
| Tiempo de instalación → primer deploy de una app desde GitHub | ≤ 10 min en un VPS limpio (HW-REF: 2 vCPU / 4 GB) | Test E2E cronometrado en CI (`e2e.yml`) sobre una VM Debian 13 / Ubuntu 26.04 / Fedora |
| Migración desde Coolify (1 app web + 1 Postgres con datos) | ≤ 30 min siguiendo la guía | Prueba de aceptación manual documentada (UAT-MIG-01) |
| Paridad funcional con Coolify | ≥ 95 % de la matriz de paridad (`requirements/functional.md` §Paridad) | Checklist versionado, revisado en cada hito |
| Overhead del control plane por deploy (sin contar el build) | p95 ≤ 15 s desde el trigger hasta healthy | Métrica `quadship_deploy_phase_seconds` en k6 + Prometheus |
| Memoria del control plane en idle | ≤ 150 MB RSS (sin contar Postgres) | `systemd-cgtop` en la prueba de rendimiento |
| Deploys en producción con CI rojo | 0 cuando el CI gate está activo | Test de integración + auditoría de `deployments.trigger` vs `ci_check_runs` |
| Vulnerabilidades críticas/altas abiertas al release | 0 | SAST + SCA + DAST + pentest ([testing/vulnerability-management.md](testing/vulnerability-management.md)) |
| Cobertura MCP de operaciones REST no `critical` | 100 % | Test que compara el spec OpenAPI con el registro de tools MCP (las `critical` se excluyen por diseño) |

## Users

- **Primario A — Dev indie con 1-3 VPS**: despliega side projects y apps de clientes chicos. Viene de Coolify/Dokploy/Heroku. Le duele: el panel consume mucha RAM, los upgrades rompen cosas, no sabe qué está corriendo como root.
- **Primario B — Equipo/agencia de 2-10 personas**: varios clientes con varios servers cada uno. Necesita RBAC por proyecto, previews por PR, backups verificables y trazabilidad de quién desplegó qué. Le duele: el CI y el CD están desconectados y los accesos se comparten como claves SSH.
- **Secundario — Agente IA operado por A o B**: Claude Code, Codex u otro cliente MCP que consulta estado, lee logs, abre deploys y propone cambios. Siempre actúa con un token con scopes y bajo la política de aprobación.

## Core Features (v1)

Prioridad: **P0** = núcleo usable (M1-M2) · **P1** = M3-M4 · **P2** = M5-M6. Todas son parte de v1; si el plazo se corre, se recorta de P2 hacia atrás.

| ID | Feature | Prio | Acceptance Criteria (EARS) |
|---|---|---|---|
| F1 | Instalador y bootstrap | P0 | When el operador ejecuta el instalador en un host soportado, QuadShip shall instalar o verificar Podman ≥ 5.4, Caddy, Postgres, las units de systemd y el usuario admin inicial, y mostrar la URL del panel en < 5 min. |
| F2 | Autenticación (password + MFA TOTP/passkeys + OIDC SSO) | P0 (SSO: P1) | When un usuario con MFA activo envía credenciales válidas, QuadShip shall exigir el segundo factor antes de emitir la sesión. |
| F3 | Organizaciones, equipos y RBAC | P0 | When un miembro sin permiso `app:deploy` sobre un proyecto pide un deploy, QuadShip shall responder 403 y registrar el intento en auditoría. |
| F4 | Servers y agente (`quadship-agent`) con mTLS | P0 | When se registra un server con un token de enrolamiento válido y no expirado, QuadShip shall emitir un certificado de cliente y marcarlo `online` en ≤ 30 s. |
| F5 | Proyectos y entornos | P0 | When se crea un proyecto, QuadShip shall crear un usuario Linux dedicado (UID único) en cada server donde se despliegue. |
| F6 | Apps desde Git (GitHub App) con build packs | P0 | When llega un push a la rama configurada y auto-deploy está activo, QuadShip shall encolar un deploy con el SHA exacto del push. |
| F7 | Apps desde imagen, Dockerfile y docker-compose | P0 | When el usuario sube un compose válido, QuadShip shall traducirlo a units de Quadlet y rechazar con un error por clave las opciones que no son soportadas. |
| F8 | Engine Podman rootless + Quadlet | P0 | When un deploy pasa a `deploying`, QuadShip shall hacer el pull de la imagen antes de arrancar la unit y nunca depender del timeout de arranque de systemd. |
| F9 | Proxy Caddy, dominios y TLS | P0 | When se asigna un dominio cuyo DNS apunta al server, QuadShip shall servirlo por HTTPS con certificado ACME válido en ≤ 2 min. |
| F10 | Deploys sin downtime, historial, rollback y logs en vivo | P0 | When el nuevo slot no pasa el healthcheck en el tiempo configurado, QuadShip shall mantener el slot anterior sirviendo tráfico y marcar el deploy `failed`. |
| F11 | Gate de CI (webhooks + Action con OIDC) | P1 | While el CI gate está activo, when llega un push, QuadShip shall dejar el deploy en `waiting_ci` y desplegar solo si todos los required checks del SHA terminaron en `success`. |
| F12 | Preview deployments por PR | P1 | When se abre un PR en un repo con previews activas, QuadShip shall desplegarlo en `{{pr_id}}.{{domain}}` y comentar la URL en el PR. |
| F13 | Bases de datos one-click (SQL, NoSQL y vectoriales) | P0 (vectoriales: P2) | When se crea una base de datos, QuadShip shall generar credenciales aleatorias de ≥ 32 bytes y no exponer ningún puerto público salvo que se active explícitamente. |
| F14 | Backups programados a S3 y restore | P1 | When un backup termina, QuadShip shall guardar su SHA-256 y verificarlo antes de cualquier restore. |
| F15 | Variables de entorno y secrets (incluidas magic vars) | P0 | When se guarda una variable marcada como secret, QuadShip shall cifrarla en reposo y nunca devolverla en claro por API, MCP ni logs. |
| F16 | Catálogo one-click (importa templates de Coolify) | P2 | When se importa el catálogo upstream, QuadShip shall convertir cada template a Quadlet y marcar como `unsupported` los que no traducen, sin publicarlos. |
| F17 | Monitoreo, métricas y healthchecks | P1 | When un recurso supera el umbral configurado de CPU/RAM/disco durante N minutos, QuadShip shall emitir el evento `resource.threshold_exceeded`. |
| F18 | Notificaciones (email, Slack, Discord, Telegram, webhook) | P1 | When un deploy falla, QuadShip shall notificar a los canales suscritos en ≤ 60 s y reintentar con backoff hasta 24 h. |
| F19 | API REST, tokens y webhooks salientes | P1 | When se usa un token, QuadShip shall autorizar solo las operaciones incluidas en sus scopes. |
| F20 | Servidor MCP | P1 | When un cliente MCP llama a una tool, QuadShip shall aplicar los mismos scopes, RBAC y auditoría que la REST equivalente. |
| F21 | Cola de aprobación humana | P1 | When una tool clasificada como destructiva la invoca un actor MCP, QuadShip shall crear un `approval_request` y no ejecutar nada hasta que un humano con permiso la apruebe. |
| F22 | Panel de issues y PRs | P2 | When se abre un proyecto vinculado a un repo, QuadShip shall listar sus issues y PRs abiertos con el estado de CI y del preview. |
| F23 | Asistente LLM opcional (BYO-key) | P2 | When el operador no configuró ningún proveedor LLM, QuadShip shall ocultar toda función LLM y no hacer ninguna llamada saliente a proveedores. |
| F24 | Terminal web en contenedores | P2 | When un usuario abre una terminal, QuadShip shall exigir re-autenticación MFA si pasaron más de 15 min y grabar la sesión en auditoría. |
| F25 | GitLab, Gitea y Bitbucket | P2 | When se conecta un provider no-GitHub, QuadShip shall soportar push-to-deploy y previews con la misma máquina de estados que GitHub. |
| F26 | Multi-server y clustering (réplicas en N servers) | P1 (clustering: P2) | When una app tiene réplicas en N servers y uno cae, QuadShip shall sacarlo del upstream de Caddy en ≤ 30 s. |
| F27 | Auditoría inmutable | P0 | When ocurre una acción que cambia estado, QuadShip shall escribir una entrada de auditoría encadenada por hash en la misma transacción. |
| F28 | CLI `quadship` | P1 | When se ejecuta `quadship deploy <app>` con un token válido, la CLI shall seguir los logs del deploy hasta un estado terminal y salir con código ≠ 0 si falla. |
| F29 | Tareas programadas (cron en contenedores) | P1 | When llega la hora de una tarea, QuadShip shall ejecutarla con un timer de systemd en el contenedor objetivo y guardar el exit code. |
| F30 | Almacenamiento persistente (volúmenes, bind mounts, file mounts) | P0 | When se borra un recurso, QuadShip shall preguntar explícitamente si borra también sus volúmenes y por defecto conservarlos. |
| F31 | Auto-actualización y backup del propio QuadShip | P1 | When hay una versión nueva firmada, QuadShip shall verificar la firma cosign antes de aplicarla y respaldar su DB antes de migrar. |
| F32 | Tags, clonar y mover recursos | P2 | When se clona un recurso a otro entorno, QuadShip shall copiar la configuración pero nunca los valores de secrets marcados como `no-clone`. |
| F33 | Vinculación de bases de datos (database bindings) gestionadas o externas | P1 | When se vincula una app a una base de datos, QuadShip shall crear un usuario dedicado con contraseña aleatoria, limitado a su propia base/schema/namespace con el perfil de privilegios elegido, inyectar las variables de conexión como secrets en la app y nunca inyectar las credenciales de admin de la DB (si el engine no admite usuarios propios, credencial de app separada o excepción `weak_isolation` aceptada y auditada). |

El detalle de cada feature está en [requirements/functional.md](requirements/functional.md) (RF-xxx), las historias en [requirements/user-stories.md](requirements/user-stories.md) y los casos de uso/abuso en sus archivos.

## Non-Functional Requirements

Resumen; el detalle medible está en [requirements/non-functional.md](requirements/non-functional.md) y [requirements/security.md](requirements/security.md).

| Área | Requisito |
|---|---|
| Rendimiento | API p95 ≤ 200 ms en lecturas y ≤ 500 ms en escrituras con 50 usuarios concurrentes; logs en vivo con latencia ≤ 1 s. |
| Escalabilidad | Un control plane maneja ≥ 50 servers y ≥ 1000 recursos sin cambiar la arquitectura. |
| Disponibilidad | Si el control plane se cae, las apps desplegadas siguen sirviendo (la supervisión es de systemd, no del panel). |
| Recuperabilidad | RPO ≤ 24 h y RTO ≤ 1 h del control plane con backup + restore documentado y probado en CI. |
| Seguridad | ASVS 5.0 nivel 2 en todo el producto y nivel 3 en autenticación, sesiones, secrets y criptografía. 0 críticas/altas abiertas al release. |
| Privacidad | Minimización de datos, export y borrado de datos de usuario, logs con PII redactada (Ley 1581/2012, Ley 25.326, GDPR). |
| Portabilidad | Debian 13, Ubuntu 26.04 LTS, Fedora (actual y anterior), RHEL/AlmaLinux/Rocky ≥ 9.6 y 10, en amd64 y arm64 (las distros con Podman < 5.4 en sus repos oficiales, como Debian 12 y Ubuntu 22.04/24.04, no se soportan). |
| Compatibilidad | Chrome, Firefox, Safari y Edge en sus 2 últimas versiones; compose spec v3 (subset documentado); MCP spec 2025-06-18 o posterior. |
| Usabilidad | WCAG 2.2 AA; flujo "primera app" en ≤ 5 pantallas; i18n es/en desde v1. |
| Mantenibilidad | Arquitectura hexagonal, cobertura ≥ 80 % en `qs-domain` y `qs-app`, clippy pedantic sin warnings, ADR por cada decisión estructural. |
| Confiabilidad | Jobs idempotentes con reintentos; ningún deploy queda en estado no terminal después de un reinicio del control plane. |

## Out of Scope (v1)

- Kubernetes como destino de deploy (QuadShip no genera manifests de k8s; `podman kube play` solo se usa internamente si aplica).
- Docker como engine alternativo: solo Podman. Los compose de Docker se traducen.
- Nginx Proxy Manager y Traefik como proxies gestionados: solo Caddy ([ADR-0004](adr/0004-caddy-unico-proxy.md)).
- Windows y macOS como hosts de destino.
- Hosting multi-tenant de QuadShip como SaaS (facturación, cuotas por cliente pago).
- Scheduler tipo Swarm/k8s con bin-packing automático: el clustering de v1 usa placement explícito o round-robin simple ([ADR-0010](adr/0010-clustering-propio.md)).
- Fine-tuning o entrenamiento de modelos: el LLM es solo inferencia BYO-key.
- Edición de código de los repos desde QuadShip: el panel de issues y PRs es de lectura, más comentarios y labels.

## Assumptions

| Supuesto | Riesgo | Mitigación |
|---|---|---|
| Una persona + agentes IA llega a paridad con Coolify en 6 meses | H | Hitos con núcleo usable en M2; recorte de P2 hacia atrás; conversión automática del catálogo en vez de escribirlo a mano |
| Podman ≥ 5.4 viene en los repos oficiales de las distros soportadas (Debian 13: 5.4.2, Ubuntu 26.04: 5.7.0, RHEL 9.6/10: 5.4.0) | M | Se soportan solo las distros que lo traen de fábrica; el instalador rechaza las demás con un mensaje claro (no se instala Podman desde repos de terceros); matriz de portabilidad en CI |
| La traducción compose → Quadlet cubre ≥ 90 % de los templates de Coolify | H | Spike en M1 midiendo la tasa sobre el catálogo real; lo que no traduce queda `unsupported` |
| Rootless por proyecto con red pasta rinde lo suficiente para producción | M | Benchmark en M1; si no rinde, cada proyecto puede elegir red rootful documentando el trade-off (ADR-0003) |
| Los templates de Coolify (Apache-2.0) se pueden redistribuir convertidos | L | Atribución en NOTICE y conservación del header de licencia; revisión legal en [requirements/legal.md](requirements/legal.md) |
| Los usuarios aceptan Caddy como único proxy | M | Soporte de config Caddy custom por dominio (snippets validados) para los casos avanzados |
| No hay IAST comercial para Rust | M | IAST implementado con instrumentación propia (tracing + aserciones) durante el DAST; documentado como limitación |

## Open Questions

- [ ] Dominio y org pública definitivos en GitHub (los docs usan `OWNER/quadship` como placeholder). Owner: Miguel. Antes de hacer público el repo.
- [ ] Email de contacto para el Code of Conduct y avisos de privacidad. Owner: Miguel. Antes de hacer público el repo.
- [ ] Postgres del control plane: ¿contenedor Quadlet gestionado o paquete del sistema? Default propuesto: contenedor Quadlet rootful dedicado (ADR-0006). Validar en el spike de M1.
