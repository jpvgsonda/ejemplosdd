# Technical Design - Checkout

## Overview
Este diseño técnico describe la implementación del proceso de Checkout para la plataforma, soportando flujos para usuarios invitados y registrados bajo una arquitectura unificada que prioriza el rendimiento y la seguridad avanzada (Zero Trust Principles).

**Purpose**: Facilitar la finalización de compras de forma rápida y segura mediante la integración nativa de Stripe (incluyendo Apple Pay), soporte para 3D Secure y notificaciones omnicanal.

### Goals
- Implementar un flujo de checkout que se complete en menos de 60 segundos totales (4.1, 4.2).
- Soporte para Apple Pay para permitir "Express Checkout" en menos de 10 segundos (11.1).
- Garantizar el cumplimiento de SCA mediante 3D Secure (8.3).

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend React 19 + Stripe Elements / Apple Pay] --> Action[Checkout Action]
    Action --> Service[Checkout Service]
    Service --> Auth[Auth Middleware - JWT]
    Service --> Stripe[Stripe Adapter]
    Service --> Notify[Notification Service]
    StripeAPI((Stripe API)) -- Webhooks --> WebhookHandler[Stripe Webhook Listener]
    WebhookHandler --> Service
    Service --> DB[(Order Storage)]
    
    subgraph "Domain: Checkout"
        Action
        Service
        Stripe
    end
```

## System Flows

### Flujo de Express Checkout (Apple Pay)

```mermaid
sequenceDiagram
    participant U as Usuario (iOS/macOS)
    participant F as Frontend
    participant S as Stripe SDK
    participant B as Backend

    U->>F: Clic en Botón Apple Pay
    F->>S: canMakePayment()
    S->>U: Muestra Hoja de Pago Nativa
    U->>U: Autentica (TouchID/FaceID)
    S-->>F: Retorna Token de Pago y Dirección
    F->>B: POST /api/checkout (Apple Pay Data)
    B->>B: Procesa Intento via Stripe
    B-->>F: 201 Created
    F->>U: Confirmación Instantánea
```

## Components and Interfaces

### Frontend

#### StripeIntegration
- **Payment Request Button**: Se integrará el componente `@stripe/react-stripe-js` para inyectar Apple Pay/Google Pay dinámicamente según compatibilidad.

### Backend

#### StripeAdapter
- **Domain Verification**: Se requiere la carga del archivo de asociación de dominio (`/.well-known/apple-developer-merchantid-domain-association`) para habilitar Apple Pay en producción.

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 11.1 | Detección Apple Pay | `PaymentRequestButton` | `Stripe SDK` | Frontend |
| 11.2 | Data Mapping | `CheckoutService` | `PaymentIntent` | Backend |

## Testing Strategy
- **Apple Pay Sandbox**: Uso de cuentas de desarrollador Apple para validar el flujo en dispositivos reales iOS o simuladores.
- **Domain Validation**: Verificar la correcta servidumbre del archivo de asociación de Apple.
