# ADR-0015: Audit log append-only encadenado por hash
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) · **Fecha:** 2026-10-07

## Decisión
`audit_log` es append-only: el rol de DB de la aplicación tiene solo `INSERT` y `SELECT`, y un trigger rechaza `UPDATE`/`DELETE`. Cada entrada guarda `hash = SHA-256(prev_hash || canonical_json(entry))`. Un job diario verifica la cadena y exporta el checkpoint (último hash firmado con Ed25519) a los canales de notificación y opcionalmente a S3 (con object lock si el proveedor lo soporta).

## Consecuencias
+ No repudio y detección de manipulación (trazabilidad y autenticidad).
− La purga por retención se hace por particiones completas y registra un checkpoint previo.
