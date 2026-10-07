# Privacidad

> Complementa [legal.md](legal.md). Enfoque: privacidad desde el diseño y por defecto (GDPR art. 25), aplicable a Ley 1581/2012 y Ley 25.326.

## 1. Inventario de datos personales

| Dato | Dónde | Titular | Finalidad | Base legal típica del operador | Retención por defecto | Protección |
|---|---|---|---|---|---|---|
| Email, nombre visible | `users` | Usuario del panel | Identificación, avisos | Ejecución del contrato/relación laboral; autorización (CO) | Mientras la cuenta exista | TLS; acceso por RBAC |
| Hash de contraseña | `users.password_hash` | Usuario | Autenticación | Ídem | Mientras exista | argon2id |
| Secretos TOTP, credenciales WebAuthn | `mfa_factors` | Usuario | MFA | Ídem | Mientras exista | Cifrado (TOTP); clave pública (WebAuthn) |
| IP, user agent | `sessions`, `audit_log` | Usuario | Seguridad, trazabilidad | Interés legítimo / obligación de seguridad | Sesiones: 30 días tras expirar; auditoría: 1 año | Acceso restringido a `audit:read` |
| Autor y email de commits/PRs/issues | `deployments`, `pull_requests`, `issues` | Contribuidores de los repos | Trazabilidad de deploys | Interés legítimo | Mientras exista el recurso; issues/PRs cacheados: 90 días | Solo lectura; se obtiene de GitHub |
| Logs de build/deploy | `deployment_logs` | Pueden contener PII incidental | Diagnóstico | Interés legítimo | 30 días | Redacción de secrets; particionado y purga |
| Logs de runtime | journald en cada server (no se copian a la DB) | Usuarios finales de las apps | Diagnóstico | Responsabilidad del operador | Según la config de journald del host | Acceso por RBAC; lectura on-demand |
| Grabaciones de terminal | Almacenamiento cifrado | Usuario del panel | Auditoría | Interés legítimo / seguridad | 90 días | Cifradas, acceso `audit:read` |
| Interacciones con LLM | `llm_interactions` (sin contenido; solo hash del prompt, tokens y propósito) | Usuario | Control de costo | Interés legítimo | 1 año | No se guarda el contenido |
| Datos de las apps desplegadas | Contenedores y DBs gestionadas | Usuarios finales del operador | Los que defina el operador | Del operador | Del operador | Cifrado de backups, aislamiento |

QuadShip no trata **datos sensibles** (Ley 1581 art. 5; GDPR art. 9) por diseño. Si las apps del operador los tratan, quedan dentro de sus contenedores y backups (cifrados), y la obligación es del operador.

## 2. Privacidad por defecto
- Sin telemetría (RL-011). Sin llamadas salientes, salvo las que el operador configura (ACME, Git, S3, notificaciones, LLM, registries, chequeo de actualizaciones, este último desactivable).
- LLM apagado por defecto; al activarlo, solo se envía el texto mínimo necesario, redactado (RS-081).
- Las previews no heredan secrets de producción (RF-111).
- Retenciones cortas por defecto y configurables (tabla anterior).

## 3. Derechos de los titulares

| Derecho | Implementación | Plazo que la UI muestra al admin |
|---|---|---|
| Acceso / portabilidad | `POST /api/v1/me/privacy/export` → ZIP con JSON (perfil, sesiones, membresías, auditoría donde es actor) | CO: 10 días hábiles · AR: 10 días corridos · UE: 1 mes |
| Rectificación | Edición del perfil | CO: 15 días hábiles · AR: 5 días hábiles · UE: 1 mes |
| Supresión | `POST /api/v1/me/privacy/erasure` → cola de aprobación del owner de la org si el usuario es el último owner; si no, automático. Reemplaza el email por `deleted-<uuid>@invalid`, borra nombre, MFA y sesiones, y conserva el UUID en la auditoría. | CO: 15 días hábiles · AR: 5 días hábiles · UE: 1 mes |
| Revocación de la autorización (CO) | Igual que la supresión, o retiro de la aceptación del aviso (bloquea el acceso). | 15 días hábiles |
| Oposición (UE) | Se canaliza al admin de la instancia desde la UI. | 1 mes |

## 4. Evaluación de impacto (DPIA simplificada)

| Riesgo para los titulares | Probabilidad | Severidad | Mitigación |
|---|---|---|---|
| Exposición de secrets de terceros (API keys de las apps) | Media | Alta | Envelope encryption, nunca se devuelven, redacción en logs, auditoría del revelado |
| Exposición de datos de usuarios finales en backups | Baja | Alta | Backups cifrados con age, S3 con credenciales por org |
| Fuga de PII por logs enviados al LLM | Media | Media | Redacción previa, LLM opt-in, aviso de transferencia |
| Seguimiento de actividad de usuarios del panel | Baja | Baja | Auditoría solo de acciones; sin analítica de comportamiento |
| Acceso indebido entre orgs | Baja | Alta | Filtro por org en cada query, tests de BOLA, pentest |

## 5. Incidentes y brechas

Runbook (resumen; el detalle operativo vive en `docs/runbooks/incident-response.md`, que se crea en M6):
1. Detectar y contener (revocar tokens/grants, kill switch MCP, rotar la KEK si aplica).
2. Evaluar el alcance con el audit log (verificar la cadena de hashes).
3. Notificar:
   - **UE (GDPR art. 33)**: a la autoridad de control en ≤ 72 h desde que se conoce la brecha; a los titulares si hay riesgo alto (art. 34).
   - **Colombia**: reporte a la SIC por el Registro Nacional de Bases de Datos dentro de los 15 días hábiles siguientes a la detección (instrucción vigente de la SIC; verificar al momento del incidente).
   - **Argentina**: la AAIP recomienda notificar los incidentes (verificar la normativa vigente al momento del incidente).
4. Post-mortem, remediación y actualización del threat model.

Las plantillas de notificación se generan desde la UI de auditoría ("exportar evidencia del incidente").
