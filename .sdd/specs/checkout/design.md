# Technical Design - Checkout

## Overview
Este diseño técnico describe la implementación del proceso de Checkout para la plataforma, soportando flujos para usuarios invitados y registrados bajo una arquitectura unificada que prioriza el rendimiento y la seguridad avanzada (Zero Trust Principles).

**Purpose**: Facilitar la finalización de compras de forma rápida y segura mediante la integración nativa de Stripe, soporte para 3D Secure y protección contra ataques de enumeración y suplantación.

### Goals
- Implementar un flujo de checkout que se complete en menos de 60 segundos totales (4.1, 4.2).
- Garantizar el cumplimiento de SCA mediante 3D Secure (8.3).
- Proteger el sistema contra ataques IDOR y Webhook Spoofing (3.2, 8.4).
- Asegurar el cumplimiento de privacidad mediante el enmascaramiento de datos sensibles en logs (9.1).

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend React 19 + Stripe Elements] --> Action[Checkout Action]
    Action --> Service[Checkout Service]
    Service --> Auth[Auth Middleware - JWT]
    Service --> RateLimit[Rate Limiter Middleware]
    Service --> LogMask[Secret Masking Middleware]
    Service --> User[User Profile Service]
    Service --> Tax[Tax Calculation Service]
    Service --> Ship[Shipping & Logistics Service]
    Service --> Stripe[Stripe Adapter]
    StripeAPI((Stripe API)) -- Webhooks + Signature --> WebhookHandler[Stripe Webhook Listener]
    WebhookHandler --> Service
    Service --> Stock[Stock Validation]
    Service --> DB[(Order Storage)]
    
    subgraph "Domain: Checkout"
        Action
        Service
        Stripe
    end
```

## Security & Privacy Policy

### Webhook Validation
Se requiere el uso de `stripe.webhooks.constructEvent` utilizando el `STRIPE_WEBHOOK_SECRET` específico del entorno. Cualquier petición con firma inválida debe ser rechazada inmediatamente (400 Bad Request).

### Log Masking Strategy
El middleware de logging debe filtrar el payload de las peticiones para ocultar los siguientes campos:
- `first_name`, `last_name`, `email`, `street`, `zip_code`.
- Reemplazar por `[MASKED]` en logs de producción.

### IDOR Protection
- Los IDs de órdenes serán **UUID v4**.
- Al acceder a `/api/orders/:id`, el sistema verificará:
    1. Si la orden tiene `user_id`, este debe coincidir con el `sub` del JWT.
    2. Si es una orden de invitado, se requerirá un token de acceso temporal generado al momento de la compra.

## Components and Interfaces

### Backend

#### StripeWebhookHandler
- **Responsabilidad**: Escuchar, validar firmas de Stripe y actualizar estados de orden de forma asíncrona.

#### LogMaskingMiddleware
- **Responsabilidad**: Interceptar peticiones y respuestas para anonimizar PII antes de enviarlas al proveedor de logs.

## Data Models

### Physical Data Model
**Orders Table**:
- `id`: UUID v4 (PK).
- `user_id`: UUID (FK, Nullable).
- `guest_access_token`: String (Hash para acceso sin login).
- `status`: Enum (PENDING, PAID, FAILED, SHIPPED).
- `subtotal`, `tax_amount`, `shipping_cost`, `total_price`: Decimal.

## Error Handling
- **Unauthorized Access (IDOR)**: Retorna 403 Forbidden. El mensaje debe ser genérico: "No tienes permiso para acceder a este recurso".
- **Invalid Webhook Signature**: Retorna 400 Bad Request y registra el fallo como evento de seguridad sospechoso.

## Testing Strategy
- **IDOR Testing**: Intentar acceder a una orden de un `user_A` usando el JWT de un `user_B`.
- **Webhook Spoofing**: Intentar enviar un POST al webhook de Stripe con un payload válido pero sin firma o con firma incorrecta.
- **Log Verification**: Verificar que los logs de error no contengan correos electrónicos ni direcciones en texto plano.
