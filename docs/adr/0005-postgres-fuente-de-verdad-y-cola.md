# ADR-0005: Postgres como única fuente de verdad y cola de jobs
**Estado:** Aceptada · **Fecha:** 2026-10-07

## Decisión
Todo el estado vive en PostgreSQL 17. La cola de jobs es la tabla `jobs`, consumida con `SELECT … FOR UPDATE SKIP LOCKED` y con `LISTEN/NOTIFY` para despertar a los workers. Los eventos externos salen por el transactional outbox.

## Consecuencias
+ Sin Redis: menos piezas, menos superficie.
+ Cambio de estado + job + auditoría + outbox en una sola transacción.
− Techo de throughput estimado en unos miles de jobs/min, sobrado para el target de 50 servers y 1000 recursos. Si se supera, la cola se puede extraer detrás del mismo port.
