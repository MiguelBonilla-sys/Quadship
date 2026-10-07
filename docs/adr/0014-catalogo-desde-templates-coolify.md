# ADR-0014: Catálogo convertido desde templates de Coolify
**Estado:** Aceptada · **Fecha:** 2026-10-07

## Decisión
Coolify es Apache-2.0. Sus templates de servicio (compose + magic vars `SERVICE_FQDN_*`, `SERVICE_PASSWORD_*`…) se importan pinneados a un commit, se traducen con el mismo traductor compose → Quadlet y se mapean las magic vars a su equivalente en QuadShip. Los que no traducen quedan `unsupported`. Se conserva la atribución en `NOTICE` y en el metadata de cada template.

## Consecuencias
+ Un catálogo grande sin escribir cientos de templates a mano.
+ Corpus real para fuzzing y regresión del traductor.
− Dependencia del formato upstream: la importación corre en CI y se revisa antes de publicar.
