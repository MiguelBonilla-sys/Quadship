# ADR-0012: LLM opcional BYO-key y sin agencia
**Estado:** Aceptada · **Fecha:** 2026-10-07

## Decisión
`qs-llm` define el trait `LlmProvider` con implementaciones para Anthropic, OpenAI-compatible y Ollama. Funciones: explicar un issue, resumir un PR y diagnosticar un deploy fallido. El LLM **no recibe tools ni puede ejecutar acciones**: solo devuelve texto, que se renderiza como Markdown sanitizado. Antes de enviar cualquier input se redactan los secrets conocidos y los patrones de alta entropía. Presupuesto mensual de tokens por org. Si no hay proveedor configurado, la feature no existe (no hay llamadas salientes).

## Consecuencias
+ Prompt injection desde un issue malicioso no puede disparar acciones (cero agencia).
− Funcionalidad limitada a explicar: para actuar, el usuario usa su propio agente vía MCP, con aprobaciones.
