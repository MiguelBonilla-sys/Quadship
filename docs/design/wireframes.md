# Wireframes

> Baja fidelidad (ASCII), para fijar estructura, jerarquía y flujos antes de diseñar en alta fidelidad (Figma, opcional). Layout base: sidebar izquierda fija, header con selector de org y búsqueda global (`⌘K`), contenido a la derecha. Responsive: la sidebar colapsa debajo de 1024 px y el layout es de una columna debajo de 640 px. Accesibilidad: todo es navegable por teclado, con foco visible y estados que no dependen solo del color (RNF-051).

## Shell global

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ ◆ QuadShip   [Org: Acme ▾]        [ Buscar recursos, deploys…  ⌘K ]  🔔3  [MB▾]│
├──────────────┬───────────────────────────────────────────────────────────────┤
│ ▸ Dashboard  │                                                               │
│ ▸ Proyectos  │                     (contenido de la vista)                   │
│ ▸ Servers    │                                                               │
│ ▸ Bases datos│                                                               │
│ ▸ Catálogo   │                                                               │
│ ▸ Aprobaciones (2)                                                           │
│ ▸ Auditoría  │                                                               │
│ ─────────────│                                                               │
│ ▸ Ajustes org│                                                               │
│ ▸ Instancia  │  (solo owner)                                                 │
└──────────────┴───────────────────────────────────────────────────────────────┘
```
🔔 = notificaciones in-app (aprobaciones pendientes, deploys fallidos, certificados por vencer).

## W-01 Login + MFA

```
┌──────────────────────────────┐   ┌──────────────────────────────┐
│          ◆ QuadShip          │   │   Verificación en dos pasos  │
│  Email    [______________]   │   │  [ Usar passkey ]            │
│  Contraseña [___________]    │ → │  ── o ──                     │
│  [ Iniciar sesión ]          │   │  Código TOTP [ _ _ _ _ _ _ ] │
│  [ Entrar con SSO (Acme) ]   │   │  [ Verificar ]               │
│  ¿Olvidaste la contraseña?   │   │  Usar código de recuperación │
│  Aviso de privacidad ↗       │   └──────────────────────────────┘
└──────────────────────────────┘
```
Los errores son siempre genéricos ("Credenciales inválidas"). Tras 5 intentos aparece el aviso de espera progresiva.

## W-02 Dashboard

```
┌─ Dashboard ───────────────────────────────────────────────────────────────┐
│ ┌ Servers ──────┐ ┌ Recursos ─────┐ ┌ Deploys 24h ──┐ ┌ Pendientes ─────┐ │
│ │ 4 online      │ │ 37 running    │ │ 52 ✓  3 ✗     │ │ 2 aprobaciones  │ │
│ │ 1 degradado ⚠ │ │ 2 degradados  │ │ p95 41 s      │ │ 1 cert < 14 d   │ │
│ └───────────────┘ └───────────────┘ └───────────────┘ └─────────────────┘ │
│ Actividad reciente                                         [Ver todo →]   │
│ ● 14:02 api (prod) desplegado  a1b2c3d  por GitHub push   ✓ healthy 38 s  │
│ ● 13:55 web (prod) esperando CI   (2/3 checks)            ⏳ waiting_ci    │
│ ● 13:40 Agente "claude-code" pidió borrar preview-512     ⚑ pendiente     │
│ ● 13:12 db-main backup diario      812 MB  sha256 ✓       ✓               │
└───────────────────────────────────────────────────────────────────────────┘
```

## W-03 Proyecto → entornos → recursos

```
┌─ Proyectos / Tienda ─────────────────────────── [+ Nuevo recurso ▾] ──────┐
│ Entornos: [production] [staging] [preview (3)] [+]                        │
│ ┌─────────────────────────┬──────────┬────────────┬──────────┬──────────┐ │
│ │ Recurso                 │ Tipo     │ Server     │ Estado   │ Último   │ │
│ ├─────────────────────────┼──────────┼────────────┼──────────┼──────────┤ │
│ │ api                     │ App/Git  │ vps-1      │ ● running│ 14:02 ✓  │ │
│ │ web                     │ App/Git  │ vps-1      │ ⏳ CI     │ 13:55    │ │
│ │ db-main                 │ Postgres │ vps-2      │ ● running│ backup ✓ │ │
│ │ vectors                 │ Qdrant   │ vps-2      │ ● running│ —        │ │
│ │ supabase-legacy         │ DB extern│ —          │ ● ok 23ms│ —        │ │
│ └─────────────────────────┴──────────┴────────────┴──────────┴──────────┘ │
└───────────────────────────────────────────────────────────────────────────┘
```

## W-04 Crear aplicación (wizard de 4 pasos)

```
 (1) Origen ──── (2) Build ──── (3) Red y variables ──── (4) Revisar
┌───────────────────────────────────────────────────────────────────────────┐
│ (1) ¿De dónde sale el código?                                             │
│   (•) Repo de GitHub   ( ) Otro Git   ( ) Imagen   ( ) Dockerfile         │
│   ( ) docker-compose                                                      │
│   Repo  [acme/tienda-api        ▾]   Rama [main ▾]   Base dir [/        ] │
│ (2) Build pack detectado: Dockerfile ✓   [cambiar ▾]                      │
│ (3) Puerto [3000]  Dominio [api.acme.com]  ✓ DNS apunta a vps-1           │
│     Variables  [Importar .env]  [+ Agregar]   [+ Vincular base de datos]  │
│     CI gate: (•) Esperar los checks de GitHub ( ) Action OIDC ( ) Apagado │
│ (4) Resumen + [Ver Quadlet generados]                [ Crear y desplegar ]│
└───────────────────────────────────────────────────────────────────────────┘
```

## W-05 Aplicación (detalle con pestañas)

```
┌─ api · production · vps-1 ────── ● running ── [Desplegar ▾] [Restart] [⋯] ┐
│ General │ Deploys │ Logs │ Variables │ Dominios │ Almacenamiento │        │
│ Bases de datos │ Previews │ Tareas │ Backups │ Métricas │ Units │ Ajustes │
├───────────────────────────────────────────────────────────────────────────┤
│ Deploys                                                                   │
│ #128  a1b2c3d "fix: carrito"     push   ✓ healthy  38 s   14:02  [Rollback]│
│ #127  9f8e7d6 "feat: cupones"    push   ✗ failed   build  13:30  [Ver log] │
│ #126  5c4b3a2 "chore: deps"      ci     ✓ superseded      12:10  [Rollback]│
└───────────────────────────────────────────────────────────────────────────┘
```

## W-06 Detalle de deploy con log en vivo

```
┌─ Deploy #129 · api ──────────────────────────────────── [Cancelar] ───────┐
│ queued ✓ → waiting_ci ✓ → building ● → deploying ○ → healthy ○            │
│ CI: ✓ lint  ✓ test  ✓ build (3/3 required)   SHA d4e5f6a  por @maria      │
│ ┌ Log ───────────────────────────────── [Seguir ✓] [Buscar] [Descargar] ┐ │
│ │ 14:10:01 STEP 4/9: RUN pnpm install --frozen-lockfile                 │ │
│ │ 14:10:22 DATABASE_URL=[REDACTED]                                       │ │
│ │ 14:10:40 STEP 9/9: COPY --from=build /app/dist ./dist                  │ │
│ └────────────────────────────────────────────────────────────────────────┘ │
│ [ ✦ Diagnosticar con IA ]   (solo si falla y hay LLM configurado)         │
└───────────────────────────────────────────────────────────────────────────┘
```

## W-07 Bases de datos de la app + modal "Vincular base de datos" (F33)

```
┌─ api › Bases de datos ─────────────────────────── [+ Vincular base de datos]┐
│ db-main (Postgres 17, vps-2) · read_write · usuario qs_mfrggzdfmztwq2lk_a   │
│   espacio: qs_mfrggzdfmztwq2lk   red: pasta -T + nftables   rotado hace 12 d│
│   Variables: DATABASE_URL, DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD  │
│   [Rotar ahora] [Probar conexión] [Desvincular]                             │
│ vectors (Qdrant) · read_write · colección qs_nbswy3dpeb3w64tm · ● active    │
└─────────────────────────────────────────────────────────────────────────────┘

┌─ Vincular base de datos ─────────────────────────────────────────────────────┐
│ Base de datos  (•) Gestionada [db-main · Postgres · proyecto Tienda ▾]       │
│                ( ) Externa    [supabase-legacy ▾]  [+ Registrar externa]     │
│ Perfil         (•) read_write  ( ) read_only  ( ) owner  ( ) custom          │
│ Espacio        (•) Base nueva dedicada  ( ) Schema en base existente [▾]     │
│ Variables      Prefijo [    ]  URL como [DATABASE_URL]  ⚠ ya existe → [renombrar]│
│ Rotación       [ cada 90 días ▾ ]                                            │
│ Red            Otro proyecto, mismo server → loopback + regla por UID ✓      │
│ ⚠ Chroma no soporta usuarios por espacio: aislamiento débil  [ ] Acepto      │
│                                       [Cancelar]  [ Vincular y redesplegar ] │
└──────────────────────────────────────────────────────────────────────────────┘

┌─ Registrar base de datos externa ────────────────────────────────────────────┐
│ Motor [PostgreSQL ▾]  Host [db.xyz.supabase.co]  Puerto [5432]               │
│ TLS (•) verify-full ( ) verify-ca ( ) require ( ) disable ⚠  CA [subir PEM]  │
│ Credenciales de admin (opcional, para crear usuarios por app)                │
│   Usuario [postgres]  Contraseña [••••••••]                                  │
│ [ Probar conexión ] → ✓ 23 ms · PostgreSQL 15.6 · TLS verificado             │
│                                                    [Cancelar] [ Guardar ]    │
└──────────────────────────────────────────────────────────────────────────────┘
```

## W-08 Servers

```
┌─ Servers ─────────────────────────────────────────────── [+ Agregar server]┐
│ vps-1  ● online   agent 1.0.2  Debian 13  CPU 23%  RAM 61%  Disco 48%      │
│ vps-2  ● online   agent 1.0.2  Ubuntu 24  CPU 12%  RAM 40%  Disco 71%      │
│ build  ● online   (build server)            CPU 2%   RAM 9%   Disco 30%    │
│ vps-3  ⚠ degradado: falta linger para qs-p-tienda   [Ver diagnóstico]      │
└────────────────────────────────────────────────────────────────────────────┘
 Modal "Agregar server":
   1. Nombre [vps-4]   2. Copiá y corré como root en el server:
   curl -fsSL https://panel.acme.com/agent/install | sh -s -- --token qs_enr_…  [Copiar]
   (el token expira en 59:41 y sirve una sola vez)        Esperando conexión… ◌
```

## W-09 Aprobaciones (F21)

```
┌─ Aprobaciones ── [Pendientes (2)] [Historial] ─────────────────────────────┐
│ ⚑ resources.delete · preview-512 (Tienda/preview)                          │
│   Pedido por: agente "claude-code" (grant de @maria) · hace 3 min · vence 23 h│
│   Qué va a pasar:                                                          │
│     - Detener y borrar 2 contenedores, 1 red                                │
│     - Conservar 1 volumen (data-512)                                        │
│     - Quitar el dominio 512.preview.acme.com                                │
│   [ Rechazar ]  [ Aprobar ]  ← pide passkey/TOTP si pasaron > 15 min       │
└────────────────────────────────────────────────────────────────────────────┘
```

## W-10 Issues y PRs (F22)

```
┌─ Tienda › Repositorio acme/tienda-api ─── [Issues (12)] [PRs (4)] ─────────┐
│ PR #87  feat: cupones   @juan   CI ✓ 3/3   Preview ● 87.preview.acme.com    │
│         Cierra #80 · Incluido en: — (no mergeado)       [✦ Resumir con IA]  │
│ PR #85  fix: carrito    @maria  CI ✓       Mergeado → deploy #128 ✓         │
│ Issue #80  "El cupón no aplica en checkout"  bug  @cliente  [✦ Explicar]    │
└────────────────────────────────────────────────────────────────────────────┘
```

## W-11 Catálogo

```
┌─ Catálogo ── [Buscar: n8n____] [Categoría ▾] [Solo publicados ✓] ──────────┐
│ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐                                 │
│ │ n8n    │ │Plausible│ │Uptime  │ │Authentik│  Cada tarjeta: versión,       │
│ │ v1.x   │ │ v2.x   │ │ Kuma   │ │        │  licencia del software,        │
│ │ Sustain│ │ AGPL   │ │ MIT    │ │ MIT    │  origen (Coolify/QuadShip)     │
│ └────────┘ └────────┘ └────────┘ └────────┘                                 │
└────────────────────────────────────────────────────────────────────────────┘
```

## W-12 Terminal (F24)

```
┌─ Terminal · api › contenedor api-green ── usuario qs-p-tienda ── ● grabando ┐
│ $ ls /app                                                                   │
│ dist  node_modules  package.json                                            │
│ $ _                                                                         │
│ Se cierra tras 15 min de inactividad · [Cerrar sesión]                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

## W-13 Ajustes de org: miembros, roles, MCP, LLM

```
┌─ Ajustes › [Miembros] [Equipos] [Roles] [Tokens] [MCP] [LLM] [Notificaciones] [S3] [Git] ┐
│ MCP · Clientes autorizados                                  [⛔ Revocar todo]  │
│  claude-code (@maria)  scopes: app:read app:deploy  último uso 13:40  [Revocar]│
│ LLM · Proveedor [Anthropic ▾]  Modelo [claude-…]  API key [••••]              │
│      Presupuesto mensual [2 000 000 tokens]  Usado: 12 %                       │
│      ⚠ Los textos enviados salen de tu servidor hacia el proveedor. [ ] Acepto │
└────────────────────────────────────────────────────────────────────────────────┘
```

## W-14 Auditoría

```
┌─ Auditoría ── [Desde ▾] [Hasta ▾] [Actor ▾] [Acción ▾]   Cadena: ✓ íntegra (checkpoint 03:00) ┐
│ 14:02:11  github        deployment.create   api #128          success                         │
│ 13:40:02  mcp:claude    resources.delete    preview-512       pending_approval                │
│ 13:12:00  system        backup.completed    db-main           success                         │
│ [Exportar CSV] [Exportar JSON + prueba de integridad]                                         │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

## Flujo de navegación principal

```mermaid
flowchart LR
  L[W-01 Login] --> D[W-02 Dashboard]
  D --> P[W-03 Proyecto]
  P --> N[W-04 Crear app]
  N --> A[W-05 App]
  A --> DP[W-06 Deploy]
  A --> B[W-07 Bindings]
  A --> T[W-12 Terminal]
  D --> S[W-08 Servers]
  D --> AP[W-09 Aprobaciones]
  P --> IP[W-10 Issues/PRs]
  D --> C[W-11 Catálogo]
  D --> AU[W-14 Auditoría]
  D --> ST[W-13 Ajustes]
```
