# ADR-0001: Rust + Cargo workspace con arquitectura hexagonal
**Estado:** Aceptada · **Fecha:** 2026-10-07

## Contexto
Coolify está escrito en PHP/Laravel y Dokploy en Node. QuadShip quiere un control plane de bajo consumo, seguridad de memoria y una base mantenible por un equipo chico durante años.

## Decisión
Rust (edition 2024, MSRV fijo) en un Cargo workspace de 18 crates con arquitectura hexagonal. `qs-domain` no tiene IO, `qs-app` define los ports y los adapters los implementan. El único composition root es `qs-server`.

## Consecuencias
+ Los límites de módulo los fuerza el compilador (un crate no puede importar lo que no declara).
+ Los tests de dominio son puros y rápidos.
− Compilaciones más lentas: se mitiga con `sccache`/rust-cache en CI y `cargo check` incremental.
− Más ceremonia que un monolito plano: aceptada a cambio de mantenibilidad.

## Alternativas descartadas
Go (GC, errores menos tipados); un monolito Rust de un solo crate (los límites se erosionan con el tiempo).
