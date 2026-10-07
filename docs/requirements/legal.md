# Requisitos legales y contractuales (RL)

> **Aviso:** este documento traduce la normativa en requisitos de producto. No es asesoría legal; antes del release 1.0 tiene que revisarlo un abogado de cada jurisdicción. Fecha de corte: 2026-10-07.

## 1. Rol de QuadShip frente a los datos

QuadShip es **software self-hosted**. Quien lo instala y opera (el *operador*) es el **responsable del tratamiento** (Colombia: "Responsable"; Argentina: "responsable de la base de datos"; GDPR: *controller*) de los datos personales que guarda la instancia. El proyecto QuadShip (sus mantenedores) **no recibe ni trata** esos datos: no hay telemetría por defecto ni servicios centrales obligatorios.

De esa postura salen dos tipos de requisitos:
1. **Del producto**: controles que le permiten al operador cumplir (export, borrado, retención, cifrado, auditoría, avisos).
2. **Del proyecto open source**: licencias, atribuciones, política de divulgación de vulnerabilidades y términos de terceros.

## 2. Marco normativo aplicable

| Norma | Ámbito | Qué exige que impacta a QuadShip |
|---|---|---|
| **Colombia — Ley Estatutaria 1581 de 2012** y Decreto 1377 de 2013 (compilado en el Decreto 1074 de 2015); art. 15 de la Constitución (habeas data). Autoridad: Superintendencia de Industria y Comercio (SIC). | Operadores en Colombia o que traten datos de titulares en Colombia | Principios de finalidad, libertad (autorización), seguridad, confidencialidad, acceso y circulación restringida. Derechos del titular: conocer, actualizar, rectificar, suprimir, revocar la autorización y pedir prueba de ella. Transferencias internacionales solo a países con nivel adecuado o bajo excepción (art. 26). Reporte de incidentes de seguridad a la SIC. |
| **Argentina — Ley 25.326** de Protección de Datos Personales y Decreto 1558/2001; Convenio 108 y su protocolo (Ley 27.483). Autoridad: Agencia de Acceso a la Información Pública (AAIP). | Operadores en Argentina | Calidad y finalidad de los datos, consentimiento informado, seguridad y confidencialidad (arts. 9 y 10), derechos de acceso, rectificación, actualización y supresión, restricción de transferencias internacionales (art. 12), registro de bases de datos. |
| **UE — Reglamento (UE) 2016/679 (GDPR)** | Operadores en la UE o que ofrezcan servicios a personas en la UE | Principios (art. 5), base legal (art. 6), derechos de los arts. 15-22 (acceso, rectificación, supresión, portabilidad, oposición), privacidad desde el diseño y por defecto (art. 25), encargados (art. 28), registro de actividades (art. 30), seguridad (art. 32), notificación de brechas en 72 h a la autoridad (art. 33). |
| **Delitos informáticos** — Colombia Ley 1273 de 2009; Argentina Ley 26.388 | Pruebas de penetración y programa de divulgación | El pentest y el bug bounty solo se hacen con autorización escrita y sobre instancias propias; el safe harbor de SECURITY.md delimita lo permitido. |

## 3. Requisitos derivados

### Protección de datos (producto)
| ID | Requisito | Norma | Implementa |
|---|---|---|---|
| RL-001 | QuadShip shall minimizar los datos personales que guarda: email, nombre visible, hash de contraseña, factores MFA, IP y user agent de sesiones/auditoría. Nada más es obligatorio. | 1581 (finalidad), 25.326 art. 4, GDPR art. 5.1.c | Modelo de datos |
| RL-002 | QuadShip shall permitir al operador publicar su aviso de privacidad / política de tratamiento y mostrarlo en el login y la invitación, con aceptación registrada (fecha, versión, IP). | 1581 arts. 9-10 (autorización), GDPR arts. 13-14 | F2, `privacy_consents` |
| RL-003 | QuadShip shall permitir a cada usuario exportar sus datos personales en JSON legible por máquina. | 1581 (acceso), 25.326 art. 14, GDPR arts. 15 y 20 | `privacy_requests` |
| RL-004 | QuadShip shall permitir rectificar los datos del perfil y solicitar la supresión de la cuenta; la supresión elimina o anonimiza los datos personales: borra las filas de `audit_pii` (IP y user agent) del titular y la auditoría conserva solo el UUID del actor y un commitment no reversible, con lo que la cadena de hashes queda intacta (ADR-0017 §9). | 1581 (supresión), 25.326 art. 16, GDPR art. 17 | `privacy_requests`, ADR-0015 |
| RL-005 | QuadShip shall resolver las solicitudes de acceso y supresión de forma automática o dejarlas en una cola para el admin, con fecha de vencimiento visible (Colombia: consultas 10 días hábiles, reclamos 15; Argentina: acceso 10 días corridos, rectificación/supresión 5 días hábiles; GDPR: 1 mes). | Ídem | UI de admin |
| RL-006 | QuadShip shall tener retención configurable para sesiones, logs de deploy, métricas, auditoría y grabaciones de terminal, con defaults documentados ([privacy.md](privacy.md)). | Principio de limitación del plazo | Jobs de retención |
| RL-007 | QuadShip shall cifrar en reposo los secrets y los backups, y en tránsito toda comunicación. | 1581 (seguridad), 25.326 art. 9, GDPR art. 32 | RS-040..046 |
| RL-008 | QuadShip shall registrar los accesos y cambios sobre datos personales (export, supresión, revelado de secrets, terminales). | GDPR art. 30 y 32, 1581 (seguridad) | F27 |
| RL-009 | QuadShip shall advertir al configurar un proveedor LLM, un destino S3 o un canal de notificación que los datos van a salir hacia ese tercero, posiblemente a otro país, y registrar la aceptación del admin. | 1581 art. 26, 25.326 art. 12, GDPR cap. V | F23, F14, F18 |
| RL-010 | QuadShip shall incluir un runbook de respuesta a incidentes con las plantillas de notificación para cada autoridad (SIC, AAIP, autoridad de control de la UE). | GDPR art. 33, instrucciones de la SIC | [privacy.md](privacy.md) §Incidentes |
| RL-011 | QuadShip shall no enviar telemetría por defecto; si se ofrece, será opt-in, anónima, documentada y desactivable. | GDPR art. 25, 1581 (libertad) | `instance_settings` |

### Licencias y propiedad intelectual (proyecto)
| ID | Requisito | Fuente | Implementa |
|---|---|---|---|
| RL-020 | El código de QuadShip se distribuye bajo **Apache License 2.0** (`LICENSE` en la raíz) con `NOTICE` para las atribuciones. | Decisión del proyecto | LICENSE, NOTICE |
| RL-021 | Las dependencias solo pueden tener licencias compatibles con la distribución Apache-2.0: allowlist MIT, Apache-2.0, BSD-2/3-Clause, ISC, Zlib, Unicode-3.0, CC0-1.0, OpenSSL (aws-lc-sys), CDLA-Permissive-2.0 (webpki-roots), MPL-2.0 (copyleft por archivo, aceptable). Bloqueadas: GPL, LGPL (salvo revisión), AGPL, SSPL, BUSL y licencias sin identificar. | Compatibilidad de licencias | `deny.toml`, license-checker en `web/` |
| RL-022 | Los templates importados de Coolify (Apache-2.0) conservan la atribución en NOTICE y en el metadata de cada template, y se indican los cambios hechos (sección 4.b de Apache-2.0). | Apache-2.0 §4 | ADR-0014 |
| RL-023 | El catálogo distribuye **referencias a imágenes**, no el software de terceros; cada template muestra la licencia del software que despliega (por ejemplo AGPL) y el operador la acepta al instalarlo. | Licencias de terceros | F16 |
| RL-024 | Las contribuciones se aceptan bajo DCO (`Signed-off-by`), sin CLA. | Política del proyecto | CONTRIBUTING.md, check de DCO |
| RL-025 | "Coolify", "Dokploy", "GitHub", "Podman" y demás marcas se usan solo de forma nominativa (para describir compatibilidad o comparación), sin logos ni insinuación de afiliación. | Derecho marcario | README, UI |
| RL-026 | Antes del release 1.0 se verifica la disponibilidad del nombre "QuadShip" (búsqueda de marcas en SIC, INPI y EUIPO). | Riesgo marcario | Open question |

### Términos de servicios de terceros (operación)
| ID | Requisito | Tercero | Implementa |
|---|---|---|---|
| RL-030 | El setup de ACME muestra los términos del Subscriber Agreement de Let's Encrypt (y de ZeroSSL como fallback) y registra la aceptación del operador con un email de contacto. | Let's Encrypt, ZeroSSL | F9 |
| RL-031 | La GitHub App pide los permisos mínimos y respeta los límites de la API (headers de rate limit, sin scraping). | GitHub Terms of Service | F6, F11 |
| RL-032 | Los pulls de Docker Hub usan credenciales del operador cuando se configuran y respetan los rate limits. | Docker Hub ToS | F7 |
| RL-033 | Al configurar un proveedor LLM se enlazan sus términos de uso de datos; el operador decide (RL-009). | Anthropic, OpenAI, etc. | F23 |

### Contractuales hacia operadores y contribuidores
| ID | Requisito | Implementa |
|---|---|---|
| RL-040 | El software se ofrece "AS IS", sin garantías ni SLA (Apache-2.0 §§7-8); README y docs lo dejan claro. | LICENSE, README |
| RL-041 | Política de divulgación coordinada de vulnerabilidades con safe harbor, canal privado y plazos (SECURITY.md). | SECURITY.md |
| RL-042 | Código de conducta (Contributor Covenant 2.1) con canal de reporte y escalera de sanciones. | CODE_OF_CONDUCT.md |
| RL-043 | Cumplimiento de controles de exportación: QuadShip usa criptografía estándar y es open source de acceso público; se documenta su condición frente a las regulaciones de exportación de cifrado (EE. UU., EAR) antes del release. | Open question legal |

## 4. Trazabilidad
Cada RL de producto (RL-001..RL-011) tiene al menos un RF o RS que lo implementa y una prueba en [../testing/test-plan.md](../testing/test-plan.md) §Privacidad. Los RL de proyecto (RL-020..RL-043) se verifican en el checklist de release ([../engineering/maintenance.md](../engineering/maintenance.md) §Release).
