# Threat Model — QuadShip

> Metodología: DFD con trust boundaries → **STRIDE** por elemento → priorización con **DREAD** → mitigaciones trazadas a requisitos (RS/RF), casos de abuso (CA) y tasks. Se revisa en cada hito y ante cada ADR nueva. Versión 1.0 · 2026-10-07.

## 1. Alcance y supuestos
- **En alcance:** control plane (`quadshipd`: API, MCP, worker, SPA), agente, Caddy gestionado, Postgres del control plane, registry interno, workloads rootless, integraciones (Git, ACME, S3, notificaciones, LLM, DBs externas).
- **Fuera de alcance:** vulnerabilidades del código de las apps del usuario (QuadShip las aísla pero no las audita), seguridad física del host y del proveedor del VPS, y el kernel de Linux (se asume parcheado por el operador; el agente avisa sobre parches pendientes).
- **Supuestos:** el host del control plane no está comprometido al instalar; el operador protege su cuenta de GitHub; el reloj del sistema está sincronizado.

## 2. Activos
| Activo | Por qué importa | Propiedad |
|---|---|---|
| KEK y DEKs | Descifran todos los secrets | C |
| Secrets de apps (env, credenciales de DB, keys) | Acceso a sistemas de los clientes | C |
| Clave privada de la CA interna | Permite emitir certificados de agente | A/I |
| Sesiones, PATs, grants MCP | Suplantación | A |
| Código y artefactos desplegados (imágenes) | Integridad de producción | I |
| Datos de las DBs gestionadas y sus backups | Datos de los usuarios finales | C/I/D |
| Audit log | Trazabilidad y no repudio | T/I |
| Disponibilidad de las apps | Negocio del operador | D |

## 3. DFD

```mermaid
flowchart LR
  subgraph TB0[TB0 Internet]
    E1[E1 Usuario browser]
    E2[E2 Cliente MCP]
    E3[E3 GitHub]
    E8[E8 Usuarios finales]
  end
  subgraph EXT[Terceros salientes]
    E4[E4 ACME]
    E5[E5 S3]
    E6[E6 LLM]
    E7[E7 Notificaciones]
    E9[E9 DB externa]
  end
  subgraph TB1[TB1 Host control plane]
    P1([P1 Caddy CP])
    subgraph TB2[TB2 usuario quadship]
      P2([P2 API + SPA])
      P3([P3 MCP])
      P4([P4 Worker / reconciliador])
    end
    D1[(D1 Postgres)]
    D2[(D2 Registry)]
    D3[(D3 KEK systemd-creds)]
  end
  subgraph TB3[TB3 Host gestionado]
    P5([P5 Agente root])
    P6([P6 Caddy server])
    subgraph TB4[TB4 usuario de proyecto]
      P7([P7 Contenedores])
      P8([P8 Build buildah])
      D6[(D6 Volúmenes)]
    end
    D4[(D4 journald)]
  end
  D5[(D5 Backups S3)]

  E1 -- F1 HTTPS sesión --> P1 --> P2
  E2 -- F2 HTTPS OAuth/PAT --> P1 --> P3
  E3 -- F3 webhooks HMAC / OIDC --> P1
  P2 & P3 -- F4 SQL --> D1
  P4 -- F5 SQL / SKIP LOCKED --> D1
  P2 -.-> D3
  P5 -- F6 gRPC mTLS saliente --> P1
  P4 -- F7 comandos --> P5
  P5 -- F8 systemctl user --> P7
  P5 -- F9 admin API socket --> P6
  P8 -- F10 push --> D2
  P7 -- F11 pull --> D2
  E8 -- F12 HTTPS --> P6 --> P7
  P6 -- F13 ACME --> E4
  P5 -- F14 backups cifrados --> D5
  P4 -- F15 eventos --> E7
  P4 -- F16 prompts redactados --> E6
  P4 -- F17 aprovisionamiento DB --> E9
  P7 -- F18 conexión DB --> E9
  P7 --> D6
  P7 --> D4
```

## 4. Escala DREAD

Cada factor se puntúa de 1 a 10: **D**amage (daño), **R**eproducibility (reproducibilidad), **E**xploitability (explotabilidad), **A**ffected users (usuarios afectados), **Di**scoverability (descubribilidad). **Score = promedio**. Nivel: **Crítico ≥ 8**, **Alto 6-7.9**, **Medio 4-5.9**, **Bajo < 4**. Se puntúa el riesgo *inherente* (sin mitigaciones); el residual se estima con las mitigaciones aplicadas.

## 5. STRIDE por elemento + DREAD

| ID | Elemento | STRIDE | Amenaza | D | R | E | A | Di | Score | Nivel | Mitigación (refs) | Residual |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T-01 | P2 API | S | Robo de cuenta por credential stuffing | 8 | 8 | 7 | 6 | 9 | 7.6 | Alto | RS-001..003, MFA (RF-011/013), CA-02 | Bajo |
| T-02 | P2 API | S | Secuestro de sesión (cookie robada vía XSS o red) | 9 | 5 | 5 | 6 | 6 | 6.2 | Alto | RS-004/005/030, HttpOnly, CSP, HSTS | Bajo |
| T-03 | P2 API | T | Inyección SQL | 10 | 7 | 5 | 10 | 6 | 7.6 | Alto | RS-021, sqlx macros, Semgrep, DAST | Bajo |
| T-04 | P2 API | E | BOLA/IDOR entre orgs o proyectos | 9 | 9 | 7 | 8 | 8 | 8.2 | **Crítico** | RS-010/011, filtro por org en los repos, tests por operación, CA-07 | Bajo |
| T-05 | P2 API | E | Escalada de privilegios por mass assignment en roles | 9 | 7 | 6 | 7 | 6 | 7.0 | Alto | DTOs explícitos con `deny_unknown_fields`, RF-021, CA-08 | Bajo |
| T-06 | P2 API | I | Fuga de secrets por API, export o logs | 9 | 7 | 6 | 8 | 7 | 7.4 | Alto | RS-041/072, RF-144, CA-09 | Bajo |
| T-07 | P2 API | D | DoS por requests grandes, slowloris o rate | 6 | 9 | 8 | 10 | 8 | 8.2 | **Crítico** | RS-034, rate limits, timeouts en Caddy y tower | Medio |
| T-08 | P2 API | T | CSRF / CSWSH en mutaciones y en el WebSocket de terminal | 8 | 6 | 6 | 6 | 6 | 6.4 | Alto | RS-031/033, CA-23 | Bajo |
| T-09 | P2 API | I | SSRF desde endpoints configurables (webhooks, S3, OIDC, LLM, DB externa) | 8 | 7 | 6 | 7 | 6 | 6.8 | Alto | RS-025, CA-12 | Bajo |
| T-10 | P2 SPA | T | XSS almacenado (Markdown de issues, nombres, salida del LLM) | 8 | 7 | 6 | 7 | 7 | 7.0 | Alto | RS-026/030, DOMPurify, CA-22 | Bajo |
| T-11 | F3 webhooks | S | Webhook forjado o repetido dispara un deploy, o un check falso del mismo nombre publicado por otra app aprueba el CI gate | 9 | 7 | 6 | 7 | 7 | 7.2 | Alto | RS-053, dedup, matcheo de checks por app de origen (RF-100), CA-04 | Bajo |
| T-12 | F3 OIDC | S | Token OIDC de otro repo/rama aceptado, reusado (replay) o usado para otro SHA | 9 | 6 | 5 | 6 | 5 | 6.2 | Alto | RF-104 (aud, job_workflow_ref, sha, jti), trust policy, CA-05 | Bajo |
| T-13 | P3 MCP | E | Agente manipulado (prompt injection) ejecuta acciones destructivas | 9 | 7 | 7 | 7 | 7 | 7.4 | Alto | RS-012, aprobaciones, `critical` fuera de MCP, CA-17/20 | Bajo |
| T-14 | P3 MCP | I | Exfiltración de secrets o logs vía tools | 8 | 7 | 7 | 7 | 6 | 7.0 | Alto | RS-041/084, redacción, CA-18 | Bajo |
| T-15 | P3 MCP | S | Token MCP robado o emitido para otro recurso reutilizado; DNS rebinding contra `/mcp` | 8 | 6 | 6 | 6 | 5 | 6.2 | Alto | Tokens de 1 h, audience por recurso (RFC 8707), validación de Origin, refresh rotativo con detección de reúso, kill switch (RS-083, RS-085..087) | Bajo |
| T-16 | P3 MCP | D | Ráfaga de llamadas de un agente en loop | 5 | 9 | 9 | 6 | 7 | 7.2 | Alto | Rate limit por grant, circuit breaker (ASI08) | Bajo |
| T-17 | F6 agente | S | Agente falso o control plane falso (MITM) | 10 | 4 | 4 | 9 | 4 | 6.2 | Alto | mTLS terminado en `quadshipd` (no en un proxy), pinning de la CA, certs de 30 días, revocación contra la DB (ADR-0007, RS-099), CA-24 | Bajo |
| T-18 | P5 agente | E | Comando del agente abusado para obtener root (inyección de args) | 10 | 5 | 5 | 9 | 4 | 6.6 | Alto | Enum cerrado, sin shell, argv separado, validación (RS-022/064) | Bajo |
| T-19 | P5 agente | R | Acción en el host sin rastro | 6 | 6 | 5 | 6 | 4 | 5.4 | Medio | Cada comando lleva `request_id` y se audita en el control plane y en journald del host | Bajo |
| T-20 | P4 worker | T | Inyección de directivas en Quadlet o en el JSON de Caddy | 9 | 7 | 6 | 7 | 6 | 7.0 | Alto | RS-023, escape determinístico, fuzzing, CA-11 | Bajo |
| T-21 | P4 worker | E | Compose malicioso (privileged, host net/pid, bind de `/`) | 10 | 9 | 8 | 7 | 8 | 8.4 | **Crítico** | RF-063/291, RS-060/061, fuzz, CA-10/28 | Bajo |
| T-22 | P4 worker | D | Billion laughs / YAML gigante en compose o template | 5 | 9 | 8 | 6 | 7 | 7.0 | Alto | RS-024 (límites, sin alias) | Bajo |
| T-23 | P7 contenedores | E | Escape de contenedor hacia el host | 10 | 3 | 3 | 8 | 3 | 5.4 | Medio | Rootless por proyecto, seccomp, NoNewPrivileges, kernel parcheado (ADR-0003), CA-15 | Bajo |
| T-24 | P7 contenedores | I | Movimiento lateral entre proyectos por la red | 8 | 6 | 6 | 6 | 6 | 6.4 | Alto | Redes por proyecto, nftables por UID, WireGuard con reglas por peer (RS-092), CA-14 | Bajo |
| T-25 | P7 contenedores | D | Agotamiento de recursos (fork bomb, disco) | 7 | 8 | 8 | 8 | 7 | 7.6 | Alto | Límites CPU/mem/PIDs, alertas de disco, limpieza (RF-037/072), CA-16 | Medio |
| T-26 | F18 bindings | I | Una app lee, borra (FLUSHALL/FLUSHDB) o lista los datos de otra en una DB compartida | 9 | 7 | 6 | 6 | 6 | 6.8 | Alto | Usuario por binding + grants por espacio + perfil ACL de Redis + REVOKE PUBLIC en Postgres + probe ampliado (RS-090..097), CA-13 | Bajo (Medio con `weak_isolation`) |
| T-27 | F17 bindings | I | Credenciales de admin de una DB externa filtradas | 9 | 5 | 5 | 6 | 5 | 6.0 | Alto | Cifradas, solo el worker las usa, nunca por API/MCP (RS-091) | Bajo |
| T-28 | F17/F18 | I | Conexión a DB externa sin TLS o con MITM | 8 | 5 | 5 | 6 | 5 | 5.8 | Medio | `verify-full` por defecto (RS-093) | Bajo |
| T-29 | P8 build | E | Build malicioso (Dockerfile de un PR) toca el host | 9 | 7 | 6 | 7 | 6 | 7.0 | Alto | buildah rootless con el usuario del proyecto, previews de forks bloqueados (RF-112), build server opcional | Bajo |
| T-30 | P8 build | I | Build de un fork lee secrets de producción | 9 | 7 | 7 | 6 | 7 | 7.2 | Alto | RF-111/112, CA-06 | Bajo |
| T-31 | D1 Postgres | I | Dump de la DB robado | 9 | 4 | 4 | 10 | 4 | 6.2 | Alto | Envelope encryption: sin la KEK no hay secrets (ADR-0013); socket local; sin puerto expuesto | Bajo |
| T-32 | D1 audit | R | Borrado o alteración de la auditoría | 7 | 5 | 5 | 6 | 5 | 5.6 | Medio | Append-only, cadena de hashes, checkpoint firmado externo (RS-070), CA-29 | Bajo |
| T-33 | D3 KEK | I | KEK extraída del host | 10 | 3 | 3 | 10 | 3 | 5.8 | Medio | systemd-creds (TPM2 si existe), sin root no se lee; rotación (ADR-0013) | Bajo |
| T-34 | D2 registry | T | Imagen reemplazada en el registry | 9 | 5 | 5 | 7 | 5 | 6.2 | Alto | Deploy por digest (RS-054), registry con auth y TLS | Bajo |
| T-35 | D5 backups | T | Backup alterado y restaurado | 8 | 4 | 4 | 6 | 4 | 5.2 | Medio | SHA-256 en la DB + age (RF-132/133), CA-30 | Bajo |
| T-36 | D5 backups | I | Bucket S3 público o filtrado | 9 | 5 | 6 | 8 | 7 | 7.0 | Alto | Cifrado con age antes de subir (RS-045) | Bajo |
| T-37 | P6 Caddy | S | Emisión de certificados para dominios ajenos (on-demand abusado) | 6 | 7 | 7 | 5 | 6 | 6.2 | Alto | Endpoint `ask` que solo aprueba FQDN registrados; unicidad global de dominio (RF-085) | Bajo |
| T-38 | P6 Caddy | E | Admin API de Caddy expuesta | 10 | 6 | 8 | 9 | 7 | 8.0 | **Crítico** | Solo unix socket 0600 (RS-063), test en E2E | Bajo |
| T-39 | E6 LLM | I | Prompt injection que filtra datos o engaña al usuario | 6 | 8 | 8 | 5 | 7 | 6.8 | Alto | Sin tools, redacción, delimitación, salida marcada (RS-080/081), CA-21 | Bajo |
| T-40 | Supply chain | T | Dependencia o action de CI comprometida | 10 | 4 | 4 | 10 | 4 | 6.4 | Alto | cargo-deny, SCA, pin por SHA, zizmor, SBOM, firma de releases (RS-050..052), CA-26 | Medio |
| T-41 | Auto-update | T | Binario falso distribuido como update | 10 | 4 | 4 | 10 | 5 | 6.6 | Alto | cosign + identidad OIDC del workflow + checksum (RS-055), CA-27 | Bajo |
| T-42 | Instalación | E | Toma de la instancia antes del setup | 10 | 5 | 6 | 10 | 6 | 7.4 | Alto | Token de setup (RF-004), CA-01 | Bajo |
| T-43 | P6 Caddy | E | Snippet custom de Caddy con `file_server`, `import` o `reverse_proxy` a un socket: lee certificados de otros tenants o expone la admin API | 9 | 8 | 7 | 9 | 6 | 7.8 | Alto | Caddy como usuario `caddy` sin root, storage 0700, allowlist de handlers (RS-063, RS-066, RF-087), CA-31 | Bajo |
| T-44 | P5 agente | E | Control plane comprometido usa comandos tipados (imagen arbitraria, config de Caddy libre, `SelfUpdate` con firma propia) para ejecutar código o ganar root en todos los hosts | 10 | 4 | 4 | 10 | 4 | 6.4 | Alto | Validación independiente en el agente, schema de Caddy, identidad cosign pinneada localmente, lockdown local (RS-065, ADR-0017 §3), CA-33 | Medio (sigue habiendo ejecución rootless en los proyectos) |
| T-45 | P3 MCP | E | Agente MCP con permisos `write` cambia imagen, comandos, cron o variables y luego despliega: exec con los secrets de la app sin aprobación | 9 | 8 | 7 | 7 | 6 | 7.4 | Alto | Operaciones de runtime `destructive` + gate de huella de runtime en `deployments.create` (RS-014, RF-204), CA-32 | Bajo |
| T-46 | P7 contenedores (co-ubicación) | E | Un tenant en el mismo host (típico en un VPS único con el control plane) llega por loopback a puertos de otros proyectos, saltando el basic auth y la allowlist de Caddy, o a servicios internos (registry, `/metrics`, Postgres) | 8 | 7 | 6 | 7 | 6 | 6.8 | Alto | Default-deny nftables por UID para todos los puertos publicados y servicios del control plane; forward explícito de pasta solo para bindings (RS-092, ADR-0017 §6), CA-34 | Bajo |
| T-47 | D2 registry / P8 build | I | Un proyecto baja imágenes de otro desde el registry interno y extrae secrets horneados en las capas (build args) | 8 | 6 | 6 | 6 | 5 | 6.2 | Alto | Repos por org/proyecto con tokens de pull por proyecto; secrets de build con `buildah --secret`, nunca `ARG` (RS-098, ADR-0017 §7), CA-35 | Bajo |

**Resumen inherente** (validado contra la tabla): 47 amenazas, 4 críticas (T-04, T-07, T-21, T-38), 37 altas y 6 medias. **Residual objetivo:** ninguna crítica ni alta; las medias residuales (T-07, T-25, T-40, T-44, y T-26 cuando el binding es `weak_isolation`) quedan en el registro de riesgos aceptados de [../testing/vulnerability-management.md](../testing/vulnerability-management.md).

## 6. Cobertura STRIDE por categoría

| STRIDE | Amenazas | Control dominante |
|---|---|---|
| **S**poofing | T-01, T-02, T-11, T-12, T-15, T-17, T-37 | MFA, mTLS, HMAC, OIDC, tokens cortos |
| **T**ampering | T-03, T-08, T-10, T-20, T-34, T-35, T-40, T-41 | Validación por tipos, escape determinístico, firmas y digests |
| **R**epudiation | T-19, T-32 | Audit log encadenado y firmado |
| **I**nformation disclosure | T-06, T-09, T-14, T-24, T-26, T-27, T-28, T-31, T-33, T-36, T-39, T-47 | Envelope encryption, redacción, aislamiento por UID, TLS |
| **D**enial of service | T-07, T-16, T-22, T-25 | Rate limits, límites de recursos, límites de parseo |
| **E**levation of privilege | T-04, T-05, T-13, T-18, T-21, T-23, T-29, T-30, T-38, T-42, T-43, T-44, T-45, T-46 | RBAC en casos de uso, rootless por proyecto, enum cerrado del agente, aprobaciones |

## 7. Trazabilidad a tasks
Toda amenaza con nivel inherente **Alto** o **Crítico** tiene al menos una task de mitigación y una de verificación en [../tasks.md](../tasks.md) (buscar el ID `T-xx` en la columna de referencias). El pentest de M6 re-puntúa el residual.
