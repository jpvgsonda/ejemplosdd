# Technical Design - Checkout

## Overview
Este diseño técnico describe la implementación del proceso de Checkout para la plataforma, soportando flujos para usuarios invitados y registrados bajo una arquitectura unificada que prioriza el rendimiento y la seguridad (SCA/3DS).

**Purpose**: Facilitar la finalización de compras de forma rápida y segura mediante la integración nativa de Stripe y el soporte para autenticación 3D Secure.
**Users**: Usuarios invitados y clientes registrados con cuentas activas.

### Goals
- Implementar un flujo de checkout que se complete en menos de 60 segundos totales (4.1, 4.2).
- Garantizar el cumplimiento de Strong Customer Authentication (SCA) mediante 3D Secure nativo (8.3, 8.4).
- Integrar Stripe de forma segura mediante Payment Intents (8.2).

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend React 19 + Stripe Elements] --> Action[Checkout Action]
    Action --> Service[Checkout Service]
    Service --> Auth[Auth Middleware - JWT]
    Service --> RateLimit[Rate Limiter Middleware]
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
        Stripe
    end
```

## System Flows

### Flujo de Pago con 3D Secure (SCA)

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Frontend (React 19)
    participant S as Stripe SDK
    participant B as Backend
    participant I as Emisor (Banco)

    U->>F: Completa Checkout y Paga
    F->>B: POST /api/checkout (OrderData)
    B->>B: Valida Stock, Tax y Envío
    B->>B: Crea PaymentIntent (Stripe)
    B-->>F: Retorna client_secret
    F->>S: confirmPayment(client_secret)
    S->>I: Verifica Riesgo
    alt Requiere 3D Secure
        I-->>S: Solicita Desafío
        S->>U: Muestra Modal de Autenticación
        U->>I: Autentica (SMS/App)
        I-->>S: Éxito
    end
    S-->>F: { paymentIntent, error: null }
    F->>U: Muestra Confirmación (< 60s interaction)
```

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 8.3 | Desafío 3DS | `Stripe SDK`, `Frontend` | `confirmPayment` | 3DS Flow |
| 8.4 | Estado Espera | `PaymentSpinner` | UI State | UI Feedback |

## Components and Interfaces

### Frontend

#### StripeIntegration
- **3DS Handling**: Uso de `stripe.confirmPayment` o `stripe.confirmCardPayment`. El SDK de Stripe inyecta automáticamente un iframe/modal seguro para el desafío bancario.

### Backend

#### StripeAdapter
- **SCA Configuration**: Los Payment Intents se crean con `automatic_payment_methods[enabled]=true` para delegar a Stripe la decisión de cuándo disparar 3DS.

## Error Handling
- **Authentication Failed (8.3)**: Si el usuario falla el desafío 3DS, Stripe retorna un error de tipo `card_error`. El frontend debe permitir al usuario reintentar con la misma u otra tarjeta.
- **Webhook Conciliation**: Si el usuario cierra el navegador durante el desafío 3DS pero la autenticación fue exitosa en el banco, el Webhook `payment_intent.succeeded` asegurará que la orden se marque como pagada.

## Testing Strategy
- **SCA Simulation**: Uso de tarjetas de prueba de Stripe específicas para disparar desafíos 3DS (ej: tarjetas que requieren autenticación) para validar el flujo completo del frontend.
