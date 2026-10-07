# Casos de uso (CU)

## Diagrama general

```mermaid
flowchart LR
  ops([Ops / Owner]):::actor
  lead([Lead]):::actor
  dev([Dev]):::actor
  ag([Agente MCP]):::actor
  gh([GitHub]):::ext
  agent([quadship-agent]):::ext

  subgraph QuadShip
    CU01((CU-01 Instalar y reclamar instancia))
    CU02((CU-02 Enrolar server))
    CU03((CU-03 Crear app desde Git))
    CU04((CU-04 Deploy con CI gate))
    CU05((CU-05 Preview de PR))
    CU06((CU-06 Rollback))
    CU07((CU-07 Crear DB y backup))
    CU08((CU-08 Vincular app a DB))
    CU09((CU-09 Restaurar backup))
    CU10((CU-10 Operar vía MCP con aprobación))
    CU11((CU-11 Gestionar RBAC))
    CU12((CU-12 Abrir terminal))
    CU13((CU-13 Diagnosticar con LLM))
    CU14((CU-14 Actualizar QuadShip))
  end

  ops --> CU01 & CU02 & CU14
  lead --> CU11 & CU09 & CU10
  dev --> CU03 & CU06 & CU07 & CU08 & CU12 & CU13
  ag --> CU10
  gh --> CU04 & CU05
  CU02 --- agent
  CU04 --- agent

  classDef actor fill:#dbeafe,stroke:#1e40af
  classDef ext fill:#f3f4f6,stroke:#6b7280
```

---

### CU-01 Instalar y reclamar la instancia
- **Actor:** Ops · **Features:** F1 · **Pre:** host soportado, acceso root, puertos 80/443/8443 libres.
- **Flujo principal:**
  1. Ops ejecuta `curl -fsSL https://get.quadship.dev | sh` (o descarga y verifica el script).
  2. El instalador verifica los requisitos (RF-001), descarga los binarios y verifica la firma (RF-002).
  3. Crea el usuario `quadship`, la KEK, Postgres, Caddy, `quadshipd` y el agente local (RF-003).
  4. Imprime la URL y el token de setup.
  5. Ops abre la URL, ingresa el token, crea el admin con MFA y configura el dominio del panel (RF-004/005).
- **Alternativos:** 2a. Falta un requisito → aborta con instrucciones, sin dejar un estado a medias (rollback de lo instalado). 5a. Token inválido o ya usado → 403.
- **Post:** instancia reclamada, auditoría con el evento `instance.claimed`.

### CU-02 Enrolar un server
- **Actor:** Ops · **F4** · **Pre:** sesión con `server:write`.
- **Flujo:** 1. Ops crea el enrolamiento y copia el comando. 2. Lo ejecuta en el server. 3. El agente presenta el token y su CSR. 4. QuadShip valida el token (un solo uso, no expirado), firma el certificado y lo registra. 5. El agente abre el stream mTLS. 6. QuadShip valida los prerequisitos y muestra el estado.
- **Alternativos:** 4a. Token expirado/usado → rechazo + auditoría. 6a. Faltan prerequisitos → estado `degraded` con la lista.
- **Post:** server `online`, `agent_certificates` con fingerprint.

### CU-03 Crear una aplicación desde Git
- **Actor:** Dev · **F6, F9, F15** · **Pre:** GitHub App instalada en el repo; `app:write`.
- **Flujo:** 1. Elegir proyecto/entorno/server. 2. Elegir repo y rama. 3. QuadShip detecta el build pack (Dockerfile → `dockerfile`; si no, `railpack`). 4. Dev ajusta puertos, variables y dominio. 5. Guardar → primer deploy (CU-04 sin gate).
- **Alternativos:** 3a. No se detecta nada → pide elegir manualmente. 4a. El dominio ya lo usa otro recurso → 409 (RF-085).
- **Post:** app creada, deploy encolado.

### CU-04 Deploy con CI gate (modo webhook)
- **Actores:** GitHub, sistema · **F10, F11** · **Pre:** app con `ci_gate_mode=webhook`, auto-deploy activo.
- **Flujo:** 1. Llega el push (firma HMAC válida, delivery nuevo). 2. Se crea el deploy `queued → waiting_ci` y los anteriores de la misma rama en `queued`/`waiting_ci` pasan a `cancelled` con `reason=superseded` (RF-096). 3. Llegan los eventos de checks (`check_suite`, `check_run`, `workflow_run`, `status`). 4. Si todos los required checks, matcheados por nombre y por app de origen, están en `success`, `neutral` o `skipped` → `building`. 5. El worker construye con el usuario del proyecto y fija el digest. 6. Pull + slot nuevo + healthcheck. 7. Switch en Caddy, drain, stop del slot viejo. 8. `healthy`, status en GitHub, notificación.
- **Alternativos:** 1a. Firma inválida → 401 + auditoría. 3a. Check en `failure` → `cancelled` con link. 3b. Timeout 60 min → `cancelled (ci_timeout)`. 5a. Error de build → `failed`. 6a. Healthcheck KO → `failed`, el slot viejo sigue sirviendo.
- **Post:** una sola versión sirviendo; historial actualizado.

### CU-05 Preview de PR
- **Actores:** GitHub, Dev · **F12** · **Pre:** previews activas.
- **Flujo:** 1. PR abierto → valida el autor (fork/collaborator, RF-112). 2. Crea el entorno preview con variables de preview. 3. Deploy con dominio por template. 4. Comenta la URL en el PR. 5. Ante cada push al PR → redeploy y actualización del comentario. 6. PR cerrado → destrucción en ≤ 10 min.
- **Alternativos:** 1a. Fork no autorizado → se omite el preview y se comenta el motivo.

### CU-06 Rollback
- **Actor:** Dev · **F10** · **Pre:** `app:deploy`; deploy objetivo `healthy` con su digest disponible.
- **Flujo:** 1. Elegir el deploy del historial. 2. Confirmar (si el actor es MCP: aprobación, CU-10). 3. Crear el deploy `trigger=rollback` con el digest fijado, sin build. 4. Pasos 6-8 de CU-04.
- **Alternativos:** 1a. El digest fue purgado → la opción aparece deshabilitada con el motivo.

### CU-07 Crear una base de datos y programar backups
- **Actor:** Dev · **F13, F14** · **Flujo:** 1. Elegir engine y versión. 2. QuadShip genera credenciales y el volumen. 3. Deploy. 4. Configurar el backup: destino S3, cron y retención. 5. Probar la conexión al destino. 6. Primer backup manual opcional.
- **Alternativos:** 5a. S3 inaccesible → no se guarda la política.

### CU-08 Vincular una app a una base de datos
- **Actor:** Dev · **F33** · **Pre:** `database:bind` sobre la DB y `app:write` sobre la app; misma org.
- **Flujo principal:**
  1. Desde la app (o la DB), "Vincular base de datos".
  2. Elegir una DB gestionada (de cualquier proyecto de la org) o una externa ya registrada.
  3. Elegir el perfil de privilegios y los nombres de las variables (default `DATABASE_URL`…).
  4. QuadShip valida que no haya colisión de variables y calcula la topología de red.
  5. El worker ejecuta `DbProvision`: rol dueño, usuarios `_a`/`_b`, espacio aislado y grants.
  6. Si cruza proyecto o server: `FirewallApply` con una regla por UID o por peer WireGuard.
  7. Guarda las variables como secrets con `source_binding_id` y ofrece redeploy.
  8. Test de conexión desde el contenedor de la app.
- **Alternativos:**
  - 2a. **DB externa nueva:** se registra primero (host, puerto, TLS, CA, credenciales de admin opcionales) con un test de conexión (RF-320/321).
  - 5a. El engine no tiene RBAC o no hay credenciales de admin → se pide aceptar `weak_isolation` (RF-324).
  - 5b. Falla el aprovisionamiento → rollback de los objetos creados y binding en `failed` con el error.
  - 8a. Falla la conexión → binding `degraded` y diagnóstico (DNS, red, TLS, auth).
- **Post:** binding `active`; auditoría `binding.created`.

### CU-09 Restaurar un backup
- **Actor:** Lead · **F14** · **Pre:** `backup:restore`, MFA reciente.
- **Flujo:** 1. Elegir el backup. 2. QuadShip descarga y verifica el SHA-256. 3. Descifra. 4. Restaura en un contenedor nuevo. 5. Verifica (conexión + conteo básico). 6. Switch del recurso al contenedor restaurado; el viejo queda detenido N horas.
- **Alternativos:** 2a. Checksum distinto → aborta, sin tocar la DB actual.

### CU-10 Operar vía MCP con aprobación
- **Actores:** Agente, Lead · **F20, F21**
- **Flujo:** 1. El agente se autoriza por OAuth (el Lead consiente los scopes). 2. Llama tools `read`/`write` → se ejecutan con auditoría. 3. Llama una tool `destructive` → se crea un `approval_request` y el agente recibe `pending` + ID. 4. El Lead recibe la notificación y ve el diff. 5. Aprueba con MFA. 6. QuadShip re-valida las precondiciones y ejecuta. 7. El agente consulta `approvals.get` y ve `executed`.
- **Alternativos:** 5a. Rechaza → `rejected`. 5b. Expira a las 24 h → `expired`. 6a. Cambió el estado → `failed (precondition)`.

### CU-11 Gestionar RBAC
- **Actor:** Lead · **F3** · **Flujo:** invitar miembro → asignar equipo → dar al equipo un rol sobre un alcance → el miembro acepta la invitación (link de un solo uso) → los permisos aplican de inmediato.

### CU-12 Abrir una terminal en un contenedor
- **Actor:** Dev · **F24** · **Pre:** `terminal:open`; MFA reciente (≤ 15 min).
- **Flujo:** 1. Elegir el contenedor. 2. Step-up si hace falta. 3. Abrir el WebSocket (validando origin y sesión). 4. El agente hace `ExecSession` con el usuario del proyecto. 5. Se graba en asciicast cifrado. 6. Se cierra a los 15 min de inactividad.

### CU-13 Diagnosticar un deploy fallido con el LLM
- **Actor:** Dev · **F23** · **Pre:** proveedor LLM configurado; presupuesto disponible.
- **Flujo:** 1. "Diagnosticar" en un deploy `failed`. 2. QuadShip arma el contexto (últimas 200 líneas del log, config no secreta), redacta y delimita. 3. Llama al proveedor con timeout de 30 s. 4. Muestra el texto sanitizado con la marca "generado por IA". 5. Registra tokens y propósito.
- **Alternativos:** 3a. Presupuesto agotado o timeout → mensaje claro, sin reintentos automáticos.

### CU-14 Actualizar QuadShip
- **Actor:** Ops · **F31** · **Flujo:** 1. Aviso de versión nueva con changelog. 2. "Actualizar". 3. Descargar y verificar la firma cosign + checksum. 4. Backup de la DB. 5. Detener `quadshipd`, reemplazar el binario, correr las migraciones. 6. Healthcheck. 7. Actualizar los agentes en rolling.
- **Alternativos:** 5a/6a. Falla → restaurar el binario anterior y el backup; alerta.
