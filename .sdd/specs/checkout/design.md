# Technical Design - Checkout

## Overview
Este diseño técnico describe la implementación del proceso de Checkout para la plataforma, soportando flujos para usuarios invitados y registrados bajo una arquitectura unificada que prioriza el rendimiento y la experiencia de usuario (UX).

**Purpose**: Facilitar la finalización de compras de forma rápida y segura, minimizando la fricción mediante el uso de tecnologías modernas (React 19) y patrones de diseño robustos.
**Users**: Usuarios invitados y clientes registrados con cuentas activas.
**Impact**: Introduce el sistema de gestión de pedidos y la integración con la lógica de pago (Stripe), perfil de usuario, impuestos y logística.

### Goals
- Implementar un flujo de checkout que se complete en menos de 60 segundos totales (4.1, 4.2).
- Garantizar la exactitud en el cálculo de impuestos con alta disponibilidad mediante caching (6.1, 6.4).
- Integrar Stripe de forma nativa para el procesamiento seguro de pagos (8.1, 8.2).
- Permitir la actualización de datos de perfil (direcciones) "in-line" sin abandonar el flujo (2.4).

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
    Stripe --> StripeAPI((Stripe API))
    StripeAPI -- Webhooks --> WebhookHandler[Stripe Webhook Listener]
    WebhookHandler --> Service
    Service --> Stock[Stock Validation]
    Service --> DB[(Order Storage)]
    
    subgraph "Domain: Checkout"
        Action
        Service
        Tax
        Ship
        Stripe
    end
```

### Technology Stack

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| Frontend | React 19 + Stripe Elements | UI y Gestión de Pagos | @stripe/react-stripe-js |
| Backend | Node.js 20+ | API de Procesamiento | SDK de Stripe para Node.js |
| Data | PostgreSQL | Persistencia de Pedidos | Patrón Shadow User |
| Validation | Zod | Esquemas de Datos | Validación de stock y tokens |

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 8.1 | Stripe Elements | `PaymentSection` | `Stripe SDK` | UI Pago |
| 8.2 | Payment Intents | `StripeAdapter` | `stripe.paymentIntents.create` | Backend |
| 8.3 | Webhooks | `StripeWebhookHandler` | `stripe.webhooks.constructEvent` | Async Update |

## Components and Interfaces

### Backend

#### StripeAdapter
| Field | Detail |
|-------|--------|
| Intent | Adaptador para la comunicación con la API de Stripe |
| Requirements | 8.2 |

**Contracts**: Service [x]

```typescript
interface IStripeAdapter {
  createPaymentIntent(amount: number, currency: string, orderId: string): Promise<{ client_secret: string }>;
  confirmPayment(intentId: string): Promise<boolean>;
}
```

#### StripeWebhookHandler
- **Responsabilidad**: Escuchar y validar eventos firmados por Stripe para actualizar el estado de las órdenes (ej. Marcar como `PAID`).

## Data Models

### Physical Data Model (Extensions)
**Orders Table**:
- `stripe_payment_intent_id`: String (Opcional, para vinculación externa).
- `stripe_status`: String (succeeded, processing, requires_payment_method, etc).

**Database Constraints**:
- `check_total_integrity`: CHECK (total_price = subtotal + tax_amount + shipping_cost).

## Error Handling
- **Payment Failed (8.2)**: Stripe retorna códigos de error específicos. El frontend debe mostrar el mensaje de error de Stripe traducido al idioma del usuario.
- **SCA Required (8.4)**: El frontend captura el error de Stripe y utiliza `stripe.confirmPayment` para mostrar el modal bancario.
