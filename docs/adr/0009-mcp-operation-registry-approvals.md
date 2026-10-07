# ADR-0009: MCP con rmcp, Operation Registry y aprobaciones
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) · **Fecha:** 2026-10-07

## Decisión
- Cada caso de uso se registra una vez en `qs-app::ops` con `id`, `scopes`, `risk_class` (read | write | destructive | critical) y los JSON Schemas de entrada y salida.
- `qs-api` monta las rutas REST y `qs-mcp` registra las tools desde el mismo registro. Un test compara OpenAPI vs tools y falla si difieren.
- MCP corre sobre rmcp (Streamable HTTP) en `/mcp`, con OAuth 2.1 + PKCE (QuadShip es el Authorization Server) o con un PAT.
- `destructive` → `approval_request` que un humano con MFA reciente aprueba en la UI. `critical` no se expone por MCP.
- Rate limit por grant y kill switch global ("Revocar todos los accesos MCP").

## Consecuencias
+ Paridad REST/MCP/CLI garantizada.
+ Los agentes pueden operar sin riesgo de borrado silencioso.
− Las aprobaciones agregan latencia a las acciones destructivas de los agentes (es intencional).
