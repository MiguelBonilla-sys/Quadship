# Estándares de código

> Estas reglas son obligatorias y en su mayoría las verifica el CI. Si una regla estorba en un caso puntual, la excepción va **en el código** con justificación (`#[expect(lint, reason = "…")]` o `// eslint-disable-next-line rule -- motivo`), nunca desactivada globalmente.

## 1. Rust

### 1.1 Toolchain y lints del workspace
- `rust-toolchain.toml` fija el canal estable y el MSRV (ver [maintenance.md](maintenance.md)). Edition 2024.
- Lints compartidos en el `Cargo.toml` del workspace (cada crate declara `[lints] workspace = true`):

```toml
[workspace.lints.rust]
unsafe_code = "forbid"            # excepciones: solo con ADR y crate aislado
missing_docs = "warn"             # todo ítem pub documentado
unreachable_pub = "warn"

[workspace.lints.clippy]
pedantic = { level = "warn", priority = -1 }
unwrap_used = "deny"
expect_used = "deny"              # salvo tests (allow en cfg(test))
panic = "deny"
todo = "deny"
unimplemented = "deny"
dbg_macro = "deny"
print_stdout = "deny"            # qs-cli lo permite con [lints] propio (es su salida)
print_stderr = "deny"
indexing_slicing = "warn"
large_futures = "warn"
await_holding_lock = "deny"
```
- En CI: `cargo clippy --workspace --all-targets -- -D warnings` y `cargo fmt --check`.

### 1.2 Estructura de un crate
```
crates/qs-<x>/
├─ Cargo.toml
├─ src/
│  ├─ lib.rs          # solo `mod` + re-exports públicos curados (API del crate)
│  ├─ error.rs        # enum de error del crate (thiserror)
│  ├─ <agregado>/     # un módulo por agregado o capacidad
│  │  ├─ mod.rs
│  │  └─ …
│  └─ …
└─ tests/             # tests de integración del crate
```
- Archivos de menos de ~400 líneas como guía; si crecen, se dividen por responsabilidad.
- Visibilidad mínima: `pub(crate)` por defecto; `pub` solo lo que forma parte del contrato del crate.

### 1.3 Diseño
- **Parse, don't validate**: toda entrada externa se convierte en un value object en el borde (`qs-api`, `qs-mcp`, `qs-git::webhook`, `qs-engine::compose`). Adentro no circulan `String` crudos para conceptos de dominio.
- **Estados ilegales irrepresentables**: enums con datos en lugar de combinaciones de `bool` + `Option`.
- **Traits solo donde hay más de una implementación o un port**: nada de abstracciones especulativas.
- **Inyección por constructor**: los use cases reciben sus ports; nada de singletons ni `static` mutables (`OnceLock` solo para config inmutable).
- **Tiempo y aleatoriedad inyectados** (`Clock`, `Rng`) para tests determinísticos.

### 1.4 Errores
- Librerías: un `enum` de error por crate con `thiserror`, con variantes que significan algo (no `Other(String)` como cajón de sastre).
- Binarios (`qs-server`, `qs-agent`, `qs-cli`): `anyhow` solo en `main` y en el wiring.
- Mapeo único `AppError → Problem (RFC 9457)` en `qs-api`; el mensaje al cliente nunca incluye el error interno (que va a los logs con el `request_id`).
- Fail-closed: un error de autorización, verificación o descifrado **siempre** rechaza la operación.

### 1.5 Async y concurrencia
- Nada bloqueante en tareas async: argon2, compresión y crypto pesada van en `spawn_blocking`.
- Todo IO externo con timeout explícito (`tokio::time::timeout` o el timeout del cliente).
- Cancelación segura: los handlers de jobs son idempotentes y pueden re-ejecutarse.
- Prohibido mantener un `MutexGuard` a través de un `.await` (lint `await_holding_lock`).

### 1.6 Seguridad en código (secure coding)
| Regla | Cómo se verifica |
|---|---|
| SQL solo con `sqlx::query!`/`query_as!` (macros verificadas); prohibido `format!` en SQL. Única excepción: el DDL de aprovisionamiento de bindings, que se arma **solo** con el builder `qs-engine::ddl` (identificadores `DbIdent` citados por engine, sin interpolar valores) | Semgrep `qs-sql-format` (excluye `crates/qs-engine/src/ddl/`) |
| Prohibido `Command::new("sh" \| "bash")` (los `-c` de `psql`/`pg_restore` son flags del binario, no shells) | Semgrep `qs-no-shell` |
| Los secrets se tipan como `SecretString` (Debug y Display redactan; zeroize al dropear) | Revisión + test de logs |
| Comparación de MACs y tokens en tiempo constante (`subtle::ConstantTimeEq`) | Semgrep `qs-ct-compare` |
| Toda deserialización externa con `#[serde(deny_unknown_fields)]` y límites de tamaño | Revisión + fuzz |
| Generadores de config (INI/Quadlet, JSON de Caddy, SQL de aprovisionamiento) con escape centralizado y tests de propiedades | proptest + cargo-fuzz |
| URLs salientes configurables pasan por `qs-app::net::OutboundUrl` (anti-SSRF) | Semgrep `qs-raw-reqwest` (prohibe `reqwest::get` fuera del adapter) |
| Nada de `unsafe`; si aparece una dependencia con unsafe, se revisa con `cargo geiger` | CI |

### 1.7 Logging y observabilidad
- `tracing` con spans por request/job (`request_id`, `org_id`, `actor`, `operation_id`).
- Niveles: `error` (requiere acción), `warn` (degradado), `info` (eventos de negocio), `debug`/`trace` (solo diagnóstico, apagados en release).
- Nunca se loguean bodies de requests, headers de auth ni valores de variables.

### 1.8 Base de datos
- Migraciones `migrations/NNNN_descripcion.sql`, solo hacia adelante, con el patrón **expand → migrate → contract** a lo largo de releases para no romper rolling updates.
- Toda query de tenant recibe `OrgId` como parámetro obligatorio en la firma del repo.
- `cargo sqlx prepare` versionado (offline mode en CI).

### 1.9 Tests
- Unit tests en el mismo módulo (`#[cfg(test)] mod tests`); integración en `crates/*/tests/`; E2E en `tests/e2e/`.
- Snapshots (`insta`) para todo generador de config (Quadlet, Caddy, SQL de aprovisionamiento).
- Property tests (`proptest`) para parsers y escapes. Fuzz targets en `fuzz/` para cada parser de input externo.
- Nombres: `fn <comportamiento>_when_<condición>()`.
- Un bug corregido deja un test de regresión que falla sin el fix.

## 2. Frontend (Vue 3 + TypeScript)

### 2.1 Estructura
```
web/src/
├─ app/               # bootstrap, router, i18n, layout shell
├─ features/<feature>/
│  ├─ components/     # SFCs de la feature
│  ├─ composables/    # lógica reutilizable (useDeployLogs, useBindingForm…)
│  ├─ stores/         # Pinia (estado de la feature)
│  ├─ api.ts          # funciones finas sobre el cliente generado
│  └─ routes.ts
├─ shared/            # componentes UI base, utils, tipos compartidos
└─ api/generated/     # cliente openapi-fetch generado (no se edita a mano)
```

### 2.2 Reglas
- `<script setup lang="ts">` siempre; TypeScript `strict: true`, `noUncheckedIndexedAccess: true`; prohibido `any` (`@typescript-eslint/no-explicit-any: error`).
- Los componentes presentan; la lógica va en composables y stores. Nada de llamadas HTTP en componentes.
- El cliente de API es **solo** el generado desde OpenAPI (`pnpm gen:api` en CI y diff vacío obligatorio).
- Prohibido `v-html` (regla `vue/no-v-html: error`) salvo en `web/src/shared/SafeMarkdown.vue`, que es el único componente que lo usa, siempre sobre la salida de DOMPurify.
- i18n: ningún texto literal en templates (`@intlify/vue-i18n/no-raw-text`).
- Accesibilidad: `eslint-plugin-vuejs-accessibility`, roles ARIA en componentes custom y foco gestionado en los modales.
- Estado de servidor: los stores cachean con invalidación explícita; los logs y eventos llegan por SSE con reconexión.
- Herramientas: ESLint (flat config, `eslint-plugin-vue` recommended + `typescript-eslint` strict), Prettier, `vue-tsc --noEmit`, Vitest, Playwright.

## 3. Git y PRs
- **Conventional Commits** (`feat(engine): …`, `fix(api): …`, `docs(adr): …`, `sec: …`); el scope es el crate o la feature.
- Ramas `feat/<tema>`, `fix/<tema>`; PRs chicos (guía: < 400 líneas de diff sin contar los generados).
- DCO: cada commit lleva `Signed-off-by` (`git commit -s`).
- Checklist del PR (template): tests, docs/ADR si aplica, impacto de seguridad, migraciones expand/contract, breaking changes.
- `main` protegida: CI verde, 1 review (cuando haya más de un maintainer) y commits firmados.

## 4. Revisión de código — checklist
1. ¿Respeta las reglas de dependencia entre crates?
2. ¿La entrada externa se parsea a value objects?
3. ¿La autorización está en el caso de uso y filtra por org?
4. ¿Hay algún efecto externo dentro de una transacción? (debe ir al outbox)
5. ¿Errores fail-closed y sin filtrar detalles?
6. ¿Secrets tipados y redactados?
7. ¿Tests de comportamiento y regresión?
8. ¿Hace falta ADR o actualizar el threat model?
