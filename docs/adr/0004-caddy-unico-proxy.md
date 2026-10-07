# ADR-0004: Caddy como único proxy gestionado
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) · **Fecha:** 2026-10-07

## Contexto
La propuesta original incluía Nginx Proxy Manager + Caddy. NPM es una aplicación Node con su propia base (SQLite/MySQL) y su propia UI: gestionarlo desde QuadShip implicaría dos fuentes de verdad y una API que no está pensada para automatizar.

## Decisión
Solo Caddy 2. `qs-proxy` genera el JSON completo de config y el agente lo aplica por la admin API, que escucha **solo en un unix socket** (nunca en TCP :2019). ACME con Let's Encrypt y ZeroSSL como fallback. On-demand TLS para previews, con un endpoint `ask` que aprueba solo dominios registrados en la DB.

## Consecuencias
+ HTTPS automático y renovación sin código propio (Let's Encrypt dejó de operar OCSP en 2025, así que no se depende de stapling).
+ Cambios de config atómicos y sin reload manual.
− No hay soporte para quien exige Nginx. Para casos avanzados hay snippets de Caddy por dominio, validados con `caddy adapt` antes de aplicarse.

## Alternativas descartadas
NPM (dos fuentes de verdad); Traefik (labels de Docker, menos natural sin Docker); Nginx + certbot (todo manual).
