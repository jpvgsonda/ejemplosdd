# Research & Design Decisions - Checkout

## Summary
- **Feature**: Checkout (Invitados y Registrados)
- **Discovery Scope**: New Feature / Complex Integration
- **Key Findings**:
  - **React 19 Actions**: La arquitectura se basará en acciones nativas de React 19.
  - **Stripe Payment Intents**: Estándar para SCA y cumplimiento 3DS.
  - **Twilio SMS Integration**: Se determinó que las confirmaciones SMS deben ser asíncronas para no degradar el SLA de 5s del checkout.
  - **IDOR Protection**: Uso mandatorio de UUIDs v4 para todos los recursos públicos.

## Research Log

### Twilio Integration & Async Notifications
- **Context**: Requerimiento de notificaciones móviles instantáneas.
- **Findings**: Twilio API tiene una latencia promedio de 500ms-1s. Bloquear la respuesta del checkout esperando el SMS rompería el presupuesto de tiempo.
- **Implications**: Se implementará un patrón de eventos o Background Job para el envío de notificaciones post-pago.

## Design Decisions

### Decision: Envío Asíncrono de SMS
- **Rationale**: Mantiene la agilidad del checkout. Si el servicio de SMS está temporalmente caído, el usuario ya tiene su confirmación en pantalla y por email; el SMS puede reintentarse en segundo plano.
