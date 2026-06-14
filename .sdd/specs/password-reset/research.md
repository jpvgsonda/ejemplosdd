# Research & Design Decisions - Password Reset

## Summary
- **Feature**: Password Reset (Restablecimiento de Contraseña)
- **Discovery Scope**: New Feature / Security Critical
- **Key Findings**:
  - **Token Hashing**: Los tokens de reseteo se tratarán como secretos y se almacenarán hasheados (SHA-256) en la base de datos para mitigar fugas de datos.
  - **Anti-Enumeration**: Se implementarán respuestas genéricas y lógica de temporización uniforme para evitar la fuga de existencia de usuarios.
  - **Session Invalidation**: El cambio exitoso de contraseña invalidará todas las sesiones activas y tokens de reseteo previos.

## Research Log

### Token Security & Hashing
- **Context**: Decisión sobre cómo almacenar los tokens temporales.
- **Sources Consulted**: OWASP Password Reset Cheat Sheet, Security best practices blogs.
- **Findings**: Almacenar tokens en texto plano es un riesgo alto. SHA-256 es suficiente para tokens con alta entropía y evita el costo computacional de Argon2 para este caso de uso temporal.
- **Implications**: Se requiere una columna `token_hash` en la base de datos. El token original solo viajará en el email.

### User Enumeration Prevention
- **Context**: Requerimiento 1.2 sobre no confirmar cuentas existentes.
- **Sources Consulted**: OWASP Top 10 (Broken Authentication), Enumeration prevention guides.
- **Findings**: Las respuestas deben ser idénticas. Se recomienda procesar el envío de email de forma asíncrona para que el tiempo de respuesta de la API no varíe significativamente entre usuarios existentes y no existentes.
- **Implications**: Uso de colas de tareas o procesamiento en segundo plano para el envío de correos.

## Architecture Pattern Evaluation

| Option | Description | Strengths | Risks / Limitations | Notes |
|--------|-------------|-----------|---------------------|-------|
| Stateless JWT | Token codificado en JWT sin estado en DB | No requiere DB para validación | Difícil de invalidar antes de expirar | Descartada por seguridad |
| Statefull Token | Token aleatorio hasheado en DB | Control total, fácil invalidación | Requiere limpieza periódica de DB | Elegida por cumplimiento OWASP |

## Design Decisions

### Decision: Hashing de Tokens con SHA-256
- **Context**: Seguridad de los secretos temporales.
- **Selected Approach**: SHA-256.
- **Rationale**: Provee seguridad suficiente contra filtraciones de DB sin introducir latencia excesiva en la verificación.

### Decision: Invalidadción de Sesiones Global
- **Context**: Seguridad tras compromiso de cuenta.
- **Selected Approach**: Invalidación total de sesiones al cambiar contraseña.
- **Rationale**: Garantiza que si un atacante tenía acceso a una sesión activa, este se pierda inmediatamente tras el cambio de credenciales.

## Risks & Mitigations
- **Spam de Correos** — Mitigación: Rate limiting por IP y por cuenta de correo.
- **Tokens filtrados en logs** — Mitigación: Uso de `POST` para el cambio final y `Referrer-Policy: no-referrer` en la UI.
- **Tokens que no expiran** — Mitigación: Proceso de limpieza automática o validación estricta de `expires_at` en cada consulta.

## References
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [Node.js crypto for CSPRNG](https://nodejs.org/api/crypto.html)
