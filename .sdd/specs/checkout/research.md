# Research & Design Decisions - Checkout

## Summary
- **Feature**: Checkout (Invitados y Registrados)
- **Discovery Scope**: New Feature / Complex Integration
- **Key Findings**:
  - **React 19 Actions**: La arquitectura se basará en acciones nativas de React 19 para reducir el estado del cliente y mejorar el rendimiento.
  - **Unified Checkout Strategy**: Se utilizará un patrón de estrategia en el backend para manejar la lógica diferencial entre invitados y registrados manteniendo un único flujo de orden.
  - **Performance Target (60s)**: Se requiere integración de autocompletado de direcciones y validaciones inline para minimizar la fricción.
  - **Tax Rate Caching**: Se identificó que las tasas impositivas son cuasi-estáticas; el caching es vital para mantener el SLA de 5s en la API de Checkout.

## Research Log

### React 19 Form Handling
- **Findings**: `useActionState` permite manejar el ciclo de vida del checkout (pending, success, error) sin múltiples `useState`.

### Tax & Compliance
- **Context**: Optimización de llamadas externas para impuestos.
- **Findings**: Los servicios de impuestos externos pueden tener latencias de > 1s. Almacenar tasas en cache local (Redis) por región/código postal reduce la latencia a < 50ms en cache-hits.

## Design Decisions

### Decision: Caching de Tasas Impositivas (SHA-256 no aplica aquí, usar TTL)
- **Context**: Garantizar respuesta < 5s.
- **Selected Approach**: Cache con TTL de 24h.
- **Rationale**: Las leyes fiscales no cambian intradía. Un cache de 24h provee el balance óptimo entre precisión y velocidad.
