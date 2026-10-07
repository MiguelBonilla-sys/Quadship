# ADR-0006: Postgres del control plane como Quadlet dedicado
**Estado:** Aceptada (validar en el spike de M1) · **Fecha:** 2026-10-07

## Decisión
El instalador despliega Postgres 17 como Quadlet rootful dedicado (`quadship-postgres.container`), escuchando solo en un unix socket compartido con `quadshipd`, con volumen en `/var/lib/quadship/postgres`.

## Consecuencias
+ Versión controlada e idéntica en todas las distros.
− Upgrades mayores de Postgres requieren `pg_upgrade` o dump/restore: se documentan en [engineering/maintenance.md](../engineering/maintenance.md).

## Alternativa
Paquete del sistema (la versión cambia según la distro). Queda como opción `--external-postgres` para operadores avanzados.
