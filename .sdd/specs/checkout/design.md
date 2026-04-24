# Technical Design - Checkout

## Overview
Este diseño técnico describe la implementación del proceso de Checkout para la plataforma, soportando flujos para usuarios invitados y registrados bajo una arquitectura unificada que prioriza el rendimiento y la seguridad avanzada (Zero Trust Principles).

**Purpose**: Facilitar la finalización de compras de forma rápida y segura mediante la integración nativa de Stripe, soporte para 3D Secure y notificaciones omnicanal (Email y SMS).

### Goals
- Implementar un flujo de checkout que se complete en menos de 60 segundos totales (4.1, 4.2).
- Garantizar el cumplimiento de SCA mediante 3D Secure (8.3).
- Implementar notificaciones de confirmación vía SMS mediante Twilio (10.1).
- Proteger el sistema contra ataques IDOR y Webhook Spoofing (3.2, 8.4).

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend React 19 + Stripe Elements] --> Action[Checkout Action]
    Action --> Service[Checkout Service]
    Service --> Auth[Auth Middleware - JWT]
    Service --> User[User Profile Service]
    Service --> Tax[Tax Calculation Service]
    Service --> Ship[Shipping & Logistics Service]
    Service --> Stripe[Stripe Adapter]
    Service --> Notify[Notification Service]
    Notify --> Twilio[Twilio SMS Adapter]
    Notify --> Mailer[Email Adapter]
    StripeAPI((Stripe API)) -- Webhooks --> WebhookHandler[Stripe Webhook Listener]
    WebhookHandler --> Service
    Service --> DB[(Order Storage)]
    
    subgraph "Domain: Checkout"
        Action
        Service
        Notify
    end
```

## Security & Privacy Policy

### Webhook Validation
Se requiere el uso de `stripe.webhooks.constructEvent`. Cualquier petición con firma inválida debe ser rechazada inmediatamente (400 Bad Request).

### SMS Notification Strategy
- **Asincronismo**: Las notificaciones SMS se dispararán mediante un evento o cola de tareas tras la confirmación del pago.
- **Formato de Mensaje**: "Tu pedido [ID] por [Monto] ha sido confirmado. Gracias por tu compra."
- **Validación de Número**: Se utilizará el formato E.164 para asegurar la compatibilidad internacional con Twilio.

## Components and Interfaces

### Backend

#### TwilioAdapter
| Field | Detail |
|-------|--------|
| Intent | Adaptador para la comunicación con la API de Twilio |
| Requirements | 10.1, 10.2 |

**Contracts**: Service [x]

```typescript
interface ITwilioAdapter {
  sendSms(to: string, message: string): Promise<{ sid: string }>;
}
```

#### NotificationService
- **Responsabilidad**: Orquestar el envío de correos y SMS de forma asíncrona una vez que la orden cambia a estado `PAID`.

## Data Models

### Physical Data Model
**Orders Table**:
- `id`: UUID v4 (PK).
- `user_id`: UUID (FK, Nullable).
- `phone_number`: String (Nuevo campo para notificaciones SMS).
- `status`: Enum (PENDING, PAID, FAILED, SHIPPED).

## Testing Strategy
- **SMS Simulation**: Uso de Mocks para el `TwilioAdapter` en pruebas de integración.
- **Asynchrony Check**: Verificar que el envío de SMS ocurre en segundo plano y no retrasa la respuesta 201/200 del checkout.
- **IDOR Testing**: Intentar acceder a una orden de un `user_A` usando el JWT de un `user_B`.
