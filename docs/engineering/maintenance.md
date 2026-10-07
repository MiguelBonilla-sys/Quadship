# Plan de mantenimiento

## 1. Versionado
- **SemVer** para el producto (`quadshipd`, `quadship-agent`, `quadship` CLI comparten versión). `MAJOR` rompe la API v1, el formato del agente o requiere migración manual; `MINOR` agrega features; `PATCH` trae fixes y seguridad.
- **API**: `/api/v1` estable. Un cambio incompatible crea `/api/v2` y v1 convive 6 meses (RNF-063). `oasdiff` en CI marca los breaking changes.
- **Protocolo del agente**: el control plane soporta la versión del agente N y N-1 (minor), para hacer upgrades en rolling.
- **Esquema de DB**: migraciones solo hacia adelante con expand/contract; un release nunca requiere downtime de las apps.

## 2. Soporte
| Línea | Soporte |
|---|---|
| Último minor | Features + fixes + seguridad |
| Minor anterior | Solo fixes de seguridad críticos/altos durante 3 meses |
| Más viejos | Sin soporte |

## 3. Toolchain y dependencias
- **MSRV**: estable más reciente menos 2 versiones. Se sube solo en un minor y se anuncia en el changelog.
- **Dependabot** semanal para cargo, pnpm y GitHub Actions (agrupado por ecosistema); los advisories de seguridad abren PR inmediato.
- **Política de dependencias nuevas**: justificar en el PR (¿la stdlib o una dep existente lo resuelven?), licencia en la allowlist (RL-021), mantenimiento activo y sin `unsafe` innecesario.
- **Revisión trimestral** de dependencias: eliminar las que no se usan (`cargo machete`, `knip` en web).

## 4. Componentes de terceros en los hosts
| Componente | Versiones soportadas | Política |
|---|---|---|
| Podman | ≥ 5.4 | Solo distros que lo traen en sus repos oficiales; se prueba contra la versión de cada una en la matriz E2E |
| Caddy | 2.8+ | El instalador fija la versión; la actualiza QuadShip con verificación |
| PostgreSQL (control plane) | 17 (18 cuando sea estable en todas las imágenes) | Upgrade mayor con `pg_upgrade` asistido por `quadship admin db-upgrade` + backup previo |
| Kernel | cgroups v2 obligatorio | El agente avisa sobre parches de seguridad pendientes |

## 5. Deprecaciones
- Toda deprecación se anuncia en el changelog y en la UI (banner para admins) y dura al menos **2 minors** antes de removerse.
- Las opciones de configuración deprecadas siguen funcionando con un warning en los logs.

## 6. Proceso de release
1. Rama `main` verde (CI + security + E2E).
2. `release-plz` (o equivalente) abre el PR de release con el changelog desde Conventional Commits.
3. Merge → tag `vX.Y.Z` → `release.yml`: build reproducible (amd64/arm64, musl), SBOM CycloneDX, firma cosign keyless, provenance SLSA, checksums.
4. Smoke test E2E sobre los artefactos publicados.
5. Publicación del instalador y aviso a las instancias (canal stable/beta).

### Checklist de release (bloqueante para 1.0 y cada minor)
- [ ] 0 vulnerabilidades críticas/altas abiertas ([../testing/vulnerability-management.md](../testing/vulnerability-management.md)).
- [ ] Threat model y ASVS revisados para las features nuevas.
- [ ] Matriz de paridad actualizada.
- [ ] NOTICE actualizado (atribuciones nuevas, RL-022).
- [ ] Licencias de dependencias OK (RL-021).
- [ ] Changelog con breaking changes y migraciones.
- [ ] Prueba de upgrade desde el minor anterior (E2E `upgrade_from_previous`).
- [ ] Docs de operador actualizadas.

## 7. Documentación viva
| Documento | Cuándo se actualiza |
|---|---|
| ADRs | Ante cada decisión estructural (no se editan: se reemplazan) |
| Threat model | En cada hito y ante cada feature con superficie nueva |
| ASVS checklist | En cada hito; planilla completa en M6 y en cada major |
| spec / tasks | Al cerrar cada hito (estado de las tasks) |
| Diccionario de datos / MER | Se regeneran desde la definición del esquema en cada migración |
| Runbooks | Tras cada incidente (post-mortem) |

## 8. Deuda técnica
- Cada atajo deliberado se marca con `// TECH-DEBT(#issue): motivo y techo conocido`; un lint de CI exige el número de issue.
- 20 % de la capacidad de cada hito se reserva para deuda y hardening.
- Los issues `tech-debt` se revisan al cierre de cada hito.

## 9. Operación y respuesta
- Runbooks en `docs/runbooks/` (restore del control plane, rotación de la KEK, revocación masiva, incidentes; se crean en M6).
- Simulacro de restore trimestral (RNF-031).
- SLA de vulnerabilidades según [../testing/vulnerability-management.md](../testing/vulnerability-management.md).
