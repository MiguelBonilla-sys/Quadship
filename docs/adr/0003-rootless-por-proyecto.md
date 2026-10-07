# ADR-0003: Podman rootless con un usuario Linux por proyecto
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) (Caddy corre como usuario `caddy`, sin root) · **Fecha:** 2026-10-07

## Contexto
Si un contenedor escapa en un modelo rootful, el atacante es root en el host. En un modelo rootless con un solo usuario, escapar de un proyecto da acceso a todos los demás.

## Decisión
Cada proyecto tiene un usuario Linux dedicado `qs-p-<slug>` en cada server donde despliega, con rangos subuid/subgid disjuntos, `loginctl enable-linger` y units en `~/.config/containers/systemd/`. Caddy corre rootful en 80/443 y llega a las apps por `127.0.0.1:<puerto asignado>`. La red rootless usa pasta.

## Consecuencias
+ Aislamiento de proyectos a nivel de usuario Linux además del namespace.
− Gestión de usuarios, linger y subuid en cada server (lo hace el agente con `EnsureProjectUser`).
− Rendimiento de red de pasta: se mide en el spike de M1. Si no alcanza, un proyecto puede optar por red rootful con advertencia y registro en auditoría.
− Los contenedores de proyectos distintos no comparten red (está bien: es lo que se busca). Los servicios compartidos se exponen por el upstream de Caddy o por WireGuard.

## Alternativas descartadas
Todo rootful (más simple, inseguro); un solo usuario rootless (sin aislamiento entre proyectos).
