# ADR-0010: Clustering propio sobre WireGuard + Caddy
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) · **Fecha:** 2026-10-07

## Contexto
Podman no tiene un equivalente a Docker Swarm. Coolify y Dokploy ofrecen Swarm.

## Decisión
Clustering mínimo:
- Malla WireGuard entre servers, gestionada por los agentes (`ConfigureWireGuard`).
- Una app declara `replicas: N` y una política de placement (`explicit: [server_ids]` o `spread`, round-robin por carga declarada).
- Cada réplica es una unit de Quadlet en su server. El Caddy del server de entrada balancea hacia las IPs de WireGuard con health checks activos.
- Las imágenes se distribuyen por el registry interno.

## Consecuencias
+ Sin scheduler complejo y sin estado distribuido fuera de Postgres.
− Sin bin-packing ni re-scheduling automático entre servers (fuera de v1). Si un server cae, se lo saca del upstream y el operador recibe una alerta; QuadShip no mueve la réplica automáticamente: el re-scheduling queda fuera de v1 (TD2, ver ADR-0017 §11).
