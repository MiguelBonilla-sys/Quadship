# ADR-0008: CI gate dual — webhooks + Action con OIDC
**Estado:** Aceptada, complementada por [ADR-0017](0017-endurecimiento-post-revision.md) · **Fecha:** 2026-10-07

## Decisión
Dos modos por aplicación:
1. **Webhook gate**: ante un push, el deploy queda en `waiting_ci`. Con los eventos `check_suite`/`workflow_run` `completed`, QuadShip consulta los required checks (branch protection/rulesets) del SHA y avanza solo si todos terminaron en `success`. Timeout configurable (default 60 min) y cancelación si llega un push nuevo a la misma rama.
2. **Action gate**: la action `quadship/deploy` es el último step del workflow. Se autentica con un ID token de GitHub OIDC (`aud` = URL de la instancia); QuadShip valida firma, `iss`, `aud`, `exp` y la trust policy de la app (`repository`, `ref`, `environment`, `workflow_ref`).

## Consecuencias
+ Ningún deploy de producción sale con CI rojo.
+ El modo Action no necesita secrets de larga vida en GitHub.
− El webhook gate depende de que los required checks estén configurados en GitHub. Si no hay ninguno, QuadShip advierte en la UI y, si la app lo exige, bloquea.
