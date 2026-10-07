# ADR-0016: Database bindings con usuario por app, para DBs gestionadas y externas
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) · **Fecha:** 2026-10-07

## Contexto
Es común tener una sola instancia de base de datos (SQL, NoSQL o vectorial) compartida por varias apps, o reutilizar una DB que ya existe fuera de QuadShip (RDS, Supabase, Neon, Atlas). Coolify resuelve esto copiando la URL de conexión con las credenciales de admin a cada app: todas las apps comparten superusuario y si una se compromete, caen los datos de todas.

## Decisión
1. **Recurso `database_binding`** que une una DB (gestionada `database_instances` o `external_databases`) con una app consumidora de la misma org.
2. **Strategy `DbProvisioner` por engine** en `qs-app` (port) con adapters en `qs-engine`: PostgreSQL (roles + database/schema; pgvector), MySQL/MariaDB (usuarios + database), MongoDB (`createUser` con roles por database), Redis/KeyDB/Dragonfly (`ACL SETUSER` con patrón de claves `~<prefijo>:*`), ClickHouse (`CREATE USER` + grants), Qdrant (JWT RBAC por colección), Weaviate y Milvus (RBAC nativo). Chroma OSS y los engines sin RBAC → `weak_isolation`.
3. **Ejecución**: comando tipado del agente `DbProvision { engine, ops: Vec<ProvisionOp> }` contra el contenedor de la DB (gestionada) o, para DBs externas, desde el agente del server consumidor (ADR-0017 §10). Sin shell; identificadores generados por QuadShip y citados por engine (formato definitivo en ADR-0017 §10).
4. **Credenciales en pareja** `_a`/`_b` que heredan de un rol `<DbIdent>` NOLOGIN dueño de los objetos (Postgres; equivalentes por engine donde existan). La rotación alterna el usuario activo sin cortar la app. En Postgres la contraseña viaja como verificador SCRAM precomputado.
5. **Red**: mismo proyecto → DNS del contenedor; otro proyecto en el mismo server → puerto en loopback del host + regla nftables `meta skuid <uid del consumidor> accept` (comando del agente `FirewallApply`); otro server → IP de WireGuard + regla por peer. Las DBs externas usan su host y TLS `verify-full`.
6. **Inyección**: las variables de conexión se guardan como `env_vars` secretas, con `source_binding_id` para que el binding sea su dueño (no se editan a mano; se regeneran al rotar).

## Consecuencias
+ Mínimo privilegio real por app y revocación individual.
+ Rotación de credenciales sin downtime.
+ Se pueden reutilizar DBs externas sin migrarlas.
− Un adapter por engine con su test de aislamiento (costo de mantenimiento proporcional a la cantidad de engines).
− Las reglas nftables por UID agregan estado de red que hay que reconciliar (lo hace el reconciliador como cualquier otra proyección).
− Las DBs externas sin credenciales de admin quedan en `weak_isolation`: QuadShip no puede garantizar el mínimo privilegio ahí.

## Alternativas descartadas
Copiar la URL de admin a cada app (lo que hace Coolify): sin aislamiento. Proxy de DB propio tipo PgBouncer con auth central: agrega una pieza por engine y no cubre NoSQL ni vectoriales.
