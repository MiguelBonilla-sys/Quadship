# ADR-0002: Podman + Quadlet como engine único
**Estado:** Aceptada · **Fecha:** 2026-10-07

## Contexto
Docker requiere un daemon root y Coolify monta el socket de Docker. Podman no tiene daemon y Quadlet convierte archivos declarativos en units de systemd.

## Decisión
Podman ≥ 5.4 + Quadlet es el único engine (versión de Debian 13, Ubuntu 26.04 y RHEL 9.6/10; las distros con Podman 4.x no se soportan). Cada workload es un set de archivos `.container/.pod/.network/.volume/.image/.build` generados por `qs-engine` y escritos por el agente. El estado deseado vive en Postgres y las units son una proyección regenerable.

## Consecuencias
+ systemd supervisa, reinicia y arranca en el boot sin depender del panel.
+ Los logs van a journald y se leen con `journalctl --user-unit`.
− Quadlet falla si el pull pasa el timeout de arranque (90 s por defecto): **siempre `PullImage` antes de `Start`** y `TimeoutStartSec` configurable.
− Las `.network` no se pueden actualizar: los nombres de red van versionados.
− Los compose de Docker necesitan un traductor propio (componente crítico, con fuzzing).

## Alternativas descartadas
Docker (root); `podman generate systemd` (deprecado); `podman kube play` como formato principal (las semánticas de k8s confunden a los usuarios de compose).
