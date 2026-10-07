# ADR-0013: Envelope encryption con KEK en systemd-creds
**Estado:** Aceptada · **Fecha:** 2026-10-07

## Decisión
- La KEK (32 bytes) la genera el instalador y la guarda cifrada con `systemd-creds encrypt` (ligada a TPM2 si existe, si no a la host key). `quadshipd` la recibe con `LoadCredentialEncrypted=` y nunca toca disco en claro.
- Cada org tiene una DEK en `encryption_keys`, envuelta con la KEK (AES-256-GCM).
- Cada valor sensible se cifra con AES-256-GCM, nonce aleatorio de 96 bits y AAD = `table:column:row_id` (evita mover ciphertext entre filas).
- Rotación: nueva DEK con re-cifrado en background; la KEK se rota con un comando de CLI.

## Consecuencias
+ Un dump de la DB sin la KEK no revela secrets.
− Perder la KEK significa perder los secrets: el backup de QuadShip (F31) incluye la KEK exportada y cifrada con una passphrase del operador, por separado.
