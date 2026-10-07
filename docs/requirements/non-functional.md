# Requisitos no funcionales (RNF)

> Cada RNF es medible y tiene su prueba en [../testing/test-plan.md](../testing/test-plan.md). Hardware de referencia (HW-REF): VPS de 2 vCPU, 4 GB de RAM y SSD NVMe; el control plane y una app de prueba en el mismo host.

## Rendimiento
| ID | Requisito | Medición |
|---|---|---|
| RNF-001 | Latencia de la API: p95 ≤ 200 ms en lecturas y ≤ 500 ms en escrituras con 50 usuarios concurrentes en HW-REF. | k6 `perf/api_mixed.js` |
| RNF-002 | Overhead del control plane por deploy (trigger → healthy, sin build ni pull): p95 ≤ 15 s. | Métrica `quadship_deploy_phase_seconds` |
| RNF-003 | Latencia de logs en vivo (línea emitida → visible en el browser): p95 ≤ 1 s. | Test E2E con timestamp embebido |
| RNF-004 | RSS de `quadshipd` en idle ≤ 150 MB; del agente ≤ 30 MB. | `systemd-cgtop` / `ps` en la prueba de rendimiento |
| RNF-005 | Carga inicial de la SPA ≤ 300 KB gzip de JS en la ruta de entrada; LCP ≤ 2.5 s en 4G simulado. | Lighthouse CI |

## Escalabilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-010 | Un control plane gestiona ≥ 50 servers y ≥ 1000 recursos con RNF-001 cumplido. | k6 + agentes simulados (`agent-sim`) |
| RNF-011 | ≥ 20 deploys concurrentes en la cola sin pérdida ni duplicación. | Test de estrés de la cola |
| RNF-012 | Las tablas de crecimiento ilimitado están particionadas (`deployment_logs` y `audit_log` por mes, `metric_samples` por día) y tienen retención configurable. | Revisión de migraciones + test |

## Disponibilidad y confiabilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-020 | Si el control plane está caído, las apps siguen sirviendo y se reinician solas (systemd `Restart=on-failure`). | Test de caos: `systemctl stop quadshipd` + tráfico |
| RNF-021 | Ante un reinicio del control plane a mitad de un deploy, el deploy termina en un estado terminal coherente en ≤ 5 min (reanudado o `failed` con motivo). | Test de caos: kill -9 en cada fase |
| RNF-022 | Todo job es idempotente (clave de idempotencia) y se reintenta con backoff exponencial y jitter. | Tests de integración por job |
| RNF-023 | Si el agente se desconecta, reconecta con backoff (máx. 60 s) y re-sincroniza el estado sin duplicar comandos. | Test con corte de red (tc/iptables) |
| RNF-024 | Disponibilidad objetivo del control plane: 99.5 % mensual (en el host del operador; QuadShip no controla el hardware). | Healthcheck externo en el entorno de dogfooding |

## Recuperabilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-030 | RPO del control plane ≤ 24 h (backup diario por defecto, configurable a horario). | Configuración + test |
| RNF-031 | RTO del control plane ≤ 1 h siguiendo el runbook de restore en un host nuevo. | Simulacro trimestral + test E2E `restore_control_plane` |
| RNF-032 | El restore de una DB gestionada verifica el checksum y falla de forma segura (no deja la DB a medio restaurar: restaura en contenedor nuevo y luego hace switch). | Test de integración |

## Seguridad (resumen; detalle en [security.md](security.md))
| ID | Requisito | Medición |
|---|---|---|
| RNF-040 | Cumplir OWASP ASVS 5.0 nivel 2 global y nivel 3 en V6 (autenticación), V7 (sesiones), V11 (criptografía) y V13/V14 (configuración y protección de datos en lo que respecta a secrets). | [../security/asvs-checklist.md](../security/asvs-checklist.md) |
| RNF-041 | 0 vulnerabilidades críticas/altas abiertas en el release; SLA de remediación según [../testing/vulnerability-management.md](../testing/vulnerability-management.md). | Pipelines de seguridad + pentest |

## Usabilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-050 | El flujo "primera app desde GitHub" se completa en ≤ 5 pantallas y ≤ 10 min por un usuario nuevo (5 de 5 participantes en el test de usabilidad). | Test de usabilidad moderado |
| RNF-051 | WCAG 2.2 AA: contraste, foco visible, navegación por teclado y labels. | axe-core en Playwright + revisión manual |
| RNF-052 | Internacionalización es/en desde v1 (vue-i18n); ningún string hardcodeado en componentes. | Lint `@intlify/vue-i18n/no-raw-text` |
| RNF-053 | Todo error mostrado al usuario es accionable (qué pasó + qué hacer) y no expone stack traces. | Revisión UX + test DAST |

## Compatibilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-060 | Navegadores: Chrome, Firefox, Safari y Edge en sus 2 últimas versiones estables. | Playwright con matriz de browsers |
| RNF-061 | Compose spec: subset documentado, con ≥ 90 % de los templates upstream de Coolify traducibles. | Métrica del convertidor en CI |
| RNF-062 | MCP: spec 2025-06-18 o posterior; probado con Claude Code y el MCP Inspector. | Test de contrato MCP |
| RNF-063 | La API mantiene compatibilidad dentro de `/api/v1`; los cambios incompatibles van a `/api/v2` con 6 meses de convivencia. | Diff de OpenAPI en CI (oasdiff) |

## Portabilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-070 | Hosts soportados: Debian 13, Ubuntu 26.04 LTS, Fedora (actual y anterior), RHEL/AlmaLinux/Rocky ≥ 9.6 y 10; arquitecturas amd64 y arm64. Criterio de soporte: la distro trae Podman ≥ 5.4 en sus repos oficiales. | Matriz E2E en VMs (`e2e.yml`) |
| RNF-071 | Binarios estáticos (musl) o con glibc mínima declarada; sin dependencias dinámicas fuera de libc. | `ldd` en el pipeline de release |

## Mantenibilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-080 | Cobertura de líneas ≥ 80 % en `qs-domain` y `qs-app`, y ≥ 60 % global. | cargo-llvm-cov en CI (gate) |
| RNF-081 | Cero warnings de `clippy::pedantic` (con excepciones justificadas con `#[expect(..., reason = "...")]`). | CI |
| RNF-082 | Reglas de dependencia entre crates (architecture.md §5) verificadas automáticamente. | Test de arquitectura + cargo-deny |
| RNF-083 | Toda decisión estructural nueva requiere una ADR. | Checklist del PR template |
| RNF-084 | Complejidad cognitiva por función ≤ 25 (`clippy::cognitive_complexity`, lint de nursery, como guía con excepciones justificadas). | clippy (warn) |

## Observabilidad
| ID | Requisito | Medición |
|---|---|---|
| RNF-090 | Logs estructurados JSON con `request_id`, `org_id` y `actor` en cada línea relevante, sin PII ni secrets. | Test de redacción + revisión |
| RNF-091 | Métricas Prometheus de API, cola, deploys, agentes y Caddy. | Test de integración del endpoint |
| RNF-092 | Trazas OpenTelemetry opcionales (OTLP) desde la API hasta el agente. | Test manual con Jaeger |
