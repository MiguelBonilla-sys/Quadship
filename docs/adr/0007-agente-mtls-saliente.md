# ADR-0007: Agente por host con mTLS saliente en vez de SSH
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) · **Fecha:** 2026-10-07

## Contexto
Coolify guarda claves SSH root de todos los servers en el panel. Si comprometen el panel, caen todos los servers.

## Decisión
`quadship-agent` (Rust, root, binario firmado) corre en cada host, incluido el del control plane. Inicia una conexión gRPC saliente con mTLS hacia el control plane (puerto 8443). Se enrola con un token de un solo uso (TTL 1 h), recibe un certificado de cliente de 30 días firmado por la CA interna y lo rota automáticamente al 2/3 de su vida. Solo acepta un conjunto cerrado de comandos tipados.

## Consecuencias
+ Los servers no exponen puertos entrantes de gestión.
+ El panel no guarda credenciales root. Si lo comprometen, el atacante puede ejecutar workloads dentro de los usuarios rootless de los proyectos, pero no obtiene root en los hosts: el agente valida cada comando y verifica sus updates contra una identidad anclada localmente (ver ADR-0017 §3).
+ Revocar un server es inmediato (el cert queda en la lista de revocación de la DB).
− Hay que mantener un binario más y la CA interna (clave de la CA cifrada con la KEK, ADR-0013).
