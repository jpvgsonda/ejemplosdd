# Research & Design Decisions - Checkout

## Summary
- **Feature**: Checkout (Invitados y Registrados)
- **Discovery Scope**: New Feature / Complex Integration
- **Key Findings**:
  - **React 19 Actions**: La arquitectura se basará en acciones nativas de React 19.
  - **Stripe Payment Intents**: Se seleccionó el flujo de Payment Intents como el estándar más robusto para manejar pagos asíncronos y cumplimiento SCA (Strong Customer Authentication).
  - **Tax Rate Caching**: El caching es vital para mantener el SLA de 5s en la API de Checkout.

## Research Log

### Stripe Integration Patterns
- **Context**: Elección del flujo de pago más seguro.
- **Sources Consulted**: Stripe API Documentation (PaymentIntents).
- **Findings**: Los Payment Intents centralizan el estado del pago y manejan automáticamente los pasos adicionales requeridos por los bancos (3DS).
- **Implications**: Se requiere un endpoint de Webhook para confirmar pedidos de forma definitiva.

### Performance & SLAs
- **Findings**: Las llamadas a APIs externas de impuestos y pagos pueden sumar > 3s de latencia. Se requiere paralelización y caching agresivo en el backend.

## Design Decisions

### Decision: Stripe Elements en el Frontend
- **Rationale**: Minimiza el alcance de cumplimiento PCI al no tocar datos sensibles de la tarjeta. Provee una UI optimizada y confiable para el usuario.
