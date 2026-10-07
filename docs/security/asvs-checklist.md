# OWASP ASVS 5.0 — checklist de verificación

> Nivel objetivo: **L2 en todo el producto** y **L3 en V6 (Authentication), V7 (Session Management), V11 (Cryptography) y en V13.3 / V14 para secrets** (RNF-040).
> Este documento trabaja **a nivel sección** (`Vx.y`). En M6 se genera la planilla a nivel requisito (`v5.0.0-x.y.z`) desde el CSV oficial de ASVS 5.0 y cada fila se marca `Cumple / No aplica / Pendiente` con evidencia (test, archivo o captura). Esa planilla es la evidencia formal de la auditoría.
> Estados: ☐ planificado · ◐ en progreso · ☑ verificado (con evidencia).

| Capítulo | Sección | Nivel | Cómo cumple QuadShip | Requisitos | Evidencia / verificación | Estado |
|---|---|---|---|---|---|---|
| **V1 Encoding and Sanitization** | V1.1 Arquitectura | L2 | Parseo en el borde a value objects; codificación en el punto de salida (SQL, INI, JSON, HTML) | RS-020 | Revisión de arquitectura | ☐ |
| | V1.2 Injection Prevention | L2 | sqlx parametrizado; sin shell; escape de INI/Quadlet; identificadores de DB citados | RS-021..023, RS-094 | Semgrep custom + fuzz + DAST | ☐ |
| | V1.3 Sanitization | L2 | DOMPurify para Markdown/LLM; validación anti-SSRF de URLs | RS-025/026 | Tests XSS y SSRF | ☐ |
| | V1.4 Memory, String, Unmanaged Code | L2 | Rust seguro, `#![forbid(unsafe_code)]` salvo excepciones revisadas | coding-standards | `cargo geiger` en CI + revisión | ☐ |
| | V1.5 Safe Deserialization | L2 | serde con `deny_unknown_fields`; YAML con límites y sin tags custom | RS-020/024 | Fuzz de deserializadores | ☐ |
| **V2 Validation and Business Logic** | V2.1-V2.2 Validación de entrada | L2 | Value objects con rangos/regex; límites de tamaño | RS-020 | Property tests | ☐ |
| | V2.3 Business Logic Security | L2 | Máquinas de estado con transiciones válidas; precondiciones en las aprobaciones | RF-203, `DeployState` | Unit tests de transiciones inválidas | ☐ |
| | V2.4 Anti-automation | L2 | Rate limits por cuenta, IP, token y grant | RS-003, RF-183 | Tests de rate limit | ☐ |
| **V3 Web Frontend Security** | V3.2 Interpretación no intencionada | L2 | `nosniff`, Content-Type correcto, sin `v-html` no confiable | RS-026/030 | DAST | ☐ |
| | V3.3 Cookie Setup | L2 | `__Host-`, Secure, HttpOnly, SameSite=Strict | RS-004 | Test de headers | ☐ |
| | V3.4 Browser Security Headers | L2 | CSP estricta, HSTS, Referrer-Policy, Permissions-Policy | RS-030 | Test de headers + ZAP | ☐ |
| | V3.5 Origin Separation | L2 | CSRF con header + SameSite; CORS cerrado; validación de Origin (también en `/mcp`) | RS-031/032, RS-086 | DAST | ☐ |
| | V3.6 External Resource Integrity | L2 | SPA sin CDNs externos (todo embebido) | ADR-0011 | Revisión del build | ☐ |
| **V4 API and Web Service** | V4.1 Generic | L2 | Content-Type estricto, límites, RFC 9457, versionado | RS-034/035 | Tests de API | ☐ |
| | V4.2 HTTP Message Structure | L2 | hyper/axum; límites de headers y body | RS-034 | Fuzz HTTP (ZAP) | ☐ |
| | V4.4 WebSocket | L2 | Origin + sesión + permiso; WSS; corte al revocar la sesión | RS-033 | Test CSWSH | ☐ |
| **V5 File Handling** | V5.1-V5.3 | L2 | Uploads de backup y PEM en streaming con límite de tamaño y verificación de tipo; nunca se ejecutan; se guardan fuera del webroot | RF-082/133 | Tests de upload | ☐ |
| **V6 Authentication** | V6.1 Documentation | L3 | Este documento + threat model | — | — | ☐ |
| | V6.2 Password Security | L3 | argon2id, 12-128 caracteres, lista de filtradas, sin reglas de composición | RS-001 | Unit + integración | ☐ |
| | V6.3 General Authentication Security | L3 | Rate limit, respuestas genéricas, aviso de login nuevo | RS-003 | Tests | ☐ |
| | V6.4 Factor Lifecycle and Recovery | L3 | Recovery codes hasheados, reset por email de un solo uso, re-auth para cambiar MFA | RS-002, RF-015/016 | Tests | ☐ |
| | V6.5 General MFA | L3 | TOTP con anti-replay, WebAuthn; MFA forzable por org | RS-002, RF-013 | Tests | ☐ |
| | V6.7 Cryptographic Authentication | L3 | Passkeys WebAuthn; mTLS de agentes | RF-011, ADR-0007 | Tests | ☐ |
| | V6.8 Identity Provider | L3 | OIDC con PKCE, nonce, validación de claims, vinculación solo por email verificado | RS-008 | Tests con IdP mock | ☐ |
| **V7 Session Management** | V7.1-V7.2 Fundamentos | L3 | Token de 256 bits guardado hasheado, rotación en login y MFA | RS-004/005 | Tests | ☐ |
| | V7.3 Session Timeout | L3 | 12 h absoluto / 2 h de inactividad | RS-005 | Tests con reloj simulado | ☐ |
| | V7.4 Session Termination | L3 | Logout en el servidor; revocación de todas las sesiones al cambiar la contraseña | RF-014 | Tests | ☐ |
| | V7.5 Defenses Against Session Abuse | L3 | Step-up a los 15 min para acciones sensibles | RS-006 | Tests | ☐ |
| **V8 Authorization** | V8.1 Documentation | L2 | Matriz rol × permiso generada desde el registry | RS-010 | Doc generada en CI | ☐ |
| | V8.2 General Authorization Design | L2 | Deny-by-default en el caso de uso; filtro por org; mínimo privilegio en bindings (ACL de Redis, REVOKE PUBLIC en Postgres) | RS-010/011, RS-090, RS-095..097 | Tests generados por operación | ☐ |
| | V8.3 Operation Level Authorization | L2 | Permisos declarados por operación; risk classes; four-eyes opcional en aprobaciones; gate de huella de runtime para MCP; el agente re-valida cada comando | RS-012, RS-013, RS-014, RS-065 | Test de paridad + authz | ☐ |
| | V8.4 Other | L2 | Aislamiento multi-org (BOLA) | RS-011 | Pentest de caja gris | ☐ |
| **V9 Self-contained Tokens** | V9.1-V9.2 | L2 | Tokens OIDC de GitHub validados (firma, iss, aud, exp, nbf); los tokens propios son opacos (no JWT) | RF-104 | Tests con tokens forjados | ☐ |
| **V10 OAuth and OIDC** | V10.1-V10.3 Cliente y resource server | L2 | OIDC SSO como cliente; MCP como resource server (audience binding) | RS-008 | Tests | ☐ |
| | V10.4 Authorization Server | L2 | AS para MCP: code + PKCE S256, redirect exacto, refresh rotativo, consentimiento, resource indicators (RFC 8707), política de registro (pre-registro, CIMD, DCR apagado) | RF-191, RS-085, RS-087 | Tests de conformidad OAuth | ☐ |
| | V10.7 Consent Management | L2 | Pantalla de consentimiento con scopes y revocación | RF-191/194 | Test E2E | ☐ |
| **V11 Cryptography** | V11.1 Inventario | L3 | Inventario criptográfico en ADR-0013 + este doc | — | Revisión | ☐ |
| | V11.2 Secure Implementation | L3 | Solo RustCrypto/ring/aws-lc-rs | RS-046 | cargo-deny bans | ☐ |
| | V11.3 Encryption Algorithms | L3 | AES-256-GCM con AAD; age (X25519 + ChaCha20-Poly1305) | RS-040/045 | Unit | ☐ |
| | V11.4 Hashing | L3 | SHA-256 para integridad; argon2id para contraseñas | RS-001 | Unit | ☐ |
| | V11.5 Random Values | L3 | `getrandom` del SO | RS-042 | Revisión | ☐ |
| | V11.6 Public Key Crypto | L3 | Ed25519 para checkpoints; ECDSA P-256/Ed25519 para la CA | RS-044, RS-070 | Unit | ☐ |
| **V12 Secure Communication** | V12.1 General TLS | L2 | TLS 1.2+ (1.3 preferido) en Caddy, rustls, Postgres | RS-043 | testssl.sh | ☐ |
| | V12.2 HTTPS with external services | L2 | Verificación de certificado en todas las salidas; `verify-full` en DBs externas | RS-093 | Tests | ☐ |
| | V12.3 Service-to-service | L2 | mTLS del agente terminado en `quadshipd`; WireGuard entre servers | ADR-0007/0010, RS-099 | Tests de certificados inválidos | ☐ |
| **V13 Configuration** | V13.1-V13.2 | L2 | Hardening de systemd, Postgres con mínimo privilegio, sockets locales | RS-062/063 | Lynis + revisión | ☐ |
| | V13.3 Secret Management | L3 | KEK en systemd-creds, DEK por org, rotación; secrets de build fuera de las capas | RS-040, RS-098, ADR-0013 | Tests + revisión | ☐ |
| | V13.4 Unintended Information Leakage | L2 | Sin headers de versión, sin debug, errores sin detalles; Caddy sin root con storage 0700 y snippets con allowlist | RS-035, RS-063, RS-066 | DAST | ☐ |
| **V14 Data Protection** | V14.1-V14.2 | L3 (secrets) / L2 | Clasificación en el diccionario de datos; cifrado; retención | RS-041, RL-006 | Revisión + tests | ☐ |
| | V14.3 Client-side | L2 | Sin secrets en localStorage; `Cache-Control: no-store` en respuestas sensibles | RS-030 | DAST | ☐ |
| **V15 Secure Coding and Architecture** | V15.1-V15.2 Dependencias y arquitectura | L2 | SBOM, cargo-deny, reglas de dependencia entre crates | RS-050/051, RNF-082 | CI | ☐ |
| | V15.3 Defensive Coding | L2 | Prohibido `unwrap`/`expect` en producción; tipos fuertes | RS-073 | clippy deny | ☐ |
| | V15.4 Safe Concurrency | L2 | Rust (Send/Sync), `SKIP LOCKED`, `update_state(expected, new)` optimista | ADR-0005 | Tests de concurrencia (loom en piezas críticas) | ☐ |
| **V16 Security Logging and Error Handling** | V16.1-V16.4 | L2 | Audit log encadenado, eventos de seguridad, protección de logs, timestamps UTC con reloj sincronizado | RS-070..072, RS-074 | Tests | ☐ |
| | V16.5 Error Handling | L2 | Fail-closed, RFC 9457 | RS-073, RS-035 | Tests | ☐ |
| **V17 WebRTC** | — | N/A | QuadShip no usa WebRTC | — | — | N/A |
