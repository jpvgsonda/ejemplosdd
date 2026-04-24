# Research & Design Decisions - Checkout

## Summary
- **Feature**: Checkout (Invitados y Registrados)
- **Discovery Scope**: New Feature / Complex Integration
- **Key Findings**:
  - **React 19 Actions**: La arquitectura se basará en acciones nativas de React 19 para reducir el estado del cliente y mejorar el rendimiento.
  - **Unified Checkout Strategy**: Se utilizará un patrón de estrategia en el backend para manejar la lógica diferencial entre invitados y registrados manteniendo un único flujo de orden.
  - **Performance Target (60s)**: Se requiere integración de autocompletado de direcciones y validaciones inline para minimizar la fricción.

## Research Log

### React 19 Form Handling
- **Context**: Necesidad de un checkout rápido y con bajo mantenimiento de estado.
- **Sources Consulted**: React 19 Documentation, Best Practices blogs (2024-2025).
- **Findings**: `useActionState` permite manejar el ciclo de vida del checkout (pending, success, error) sin múltiples `useState`.
- **Implications**: Se reducirá el tamaño del bundle y se mejorará el Interaction to Next Paint (INP).

### Guest vs Registered User Patterns
- **Context**: Soporte para ambos tipos de usuarios en una misma arquitectura.
- **Sources Consulted**: Architecture patterns for E-commerce (Shadow User pattern).
- **Findings**: El patrón de "Shadow User" permite crear registros temporales que pueden convertirse en usuarios reales post-compra.
- **Implications**: La tabla `Orders` tendrá un `user_id` opcional, requiriendo `contact_info` para invitados.

## Architecture Pattern Evaluation

| Option | Description | Strengths | Risks / Limitations | Notes |
|--------|-------------|-----------|---------------------|-------|
| Unified Strategy | Una sola API de checkout con lógica interna condicional | Reutilización de lógica de impuestos/envío | Complejidad en el middleware de auth | Elegida por simplicidad de mantenimiento |
| Branching Flows | Rutas de API separadas para invitados y registrados | Aislamiento total | Duplicación de lógica de negocio | Descartada para evitar drift |

## Design Decisions

### Decision: React 19 useActionState para el Flujo Principal
- **Context**: Requerimiento de checkout < 60s y UI fluida.
- **Alternatives Considered**: 
  1. React Hook Form — Excelente pero añade dependencia.
  2. Native useActionState — Integrado, ligero, enfocado en acciones.
- **Selected Approach**: Native useActionState.
- **Rationale**: Alineación con el Tech Stack de React 19 y reducción de complejidad.

### Decision: Shadow User Pattern en el Backend
- **Context**: Necesidad de rastrear pedidos de invitados y permitir registros posteriores.
- **Selected Approach**: Permitir `user_id` NULL en `Orders` con campos de respaldo.
- **Rationale**: Facilita la conversión de invitado a usuario sin migraciones de datos complejas.

## Risks & Mitigations
- **Latencia de API (5s max)** — Implementación de timeouts y reintentos exponenciales en el frontend.
- **Seguridad en Guest Checkout** — Implementación de Rate Limiting por IP y validación estricta de integridad de datos.
- **Abandono de Carrito** — Uso de `sessionStorage` para persistir datos del formulario ante recargas accidentales.

## References
- [React 19 useActionState](https://react.dev/reference/react/useActionState)
- [EARS Requirements for Performance](requirements.md)
