# Technical Design - Checkout

## Overview
Este diseño técnico describe la implementación del proceso de Checkout para la plataforma, soportando flujos para usuarios invitados y registrados bajo una arquitectura unificada que prioriza el rendimiento, la seguridad avanzada (Zero Trust) y la experiencia de usuario (Express Checkout).

**Purpose**: Facilitar la finalización de compras de forma rápida y segura mediante la integración nativa de Stripe (incluyendo Apple Pay), soporte para 3D Secure, protección contra fraudes y notificaciones omnicanal (Email y SMS).
**Users**: Usuarios invitados y clientes registrados con cuentas activas.

### Goals
- Implementar un flujo de checkout que se complete en menos de 60 segundos totales (4.1, 4.2).
- Soportar Apple Pay para permitir "Express Checkout" en menos de 10 segundos (11.1).
- Garantizar el cumplimiento de SCA mediante 3D Secure nativo (8.3).
- Proteger el sistema contra ataques IDOR y Webhook Spoofing (3.2, 8.4).
- Asegurar la resiliencia del sistema mediante rate limiting e idempotencia (4.6, 5.3).
- Implementar notificaciones de confirmación vía SMS mediante Twilio (10.1).

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend React 19 + Stripe Elements / Apple Pay] --> Action[Checkout Action]
    Action --> Service[Checkout Service]
    Service --> Auth[Auth Middleware - JWT]
    Service --> RateLimit[Rate Limiter Middleware]
    Service --> LogMask[Secret Masking Middleware]
    Service --> User[User Profile Service]
    Service --> Tax[Tax Calculation Service]
    Tax --> TaxCache[(Tax Rates Cache)]
    Service --> Ship[Shipping & Logistics Service]
    Service --> Stripe[Stripe Adapter]
    Service --> Notify[Notification Service]
    Notify --> Twilio[Twilio SMS Adapter]
    Notify --> Mailer[Email Adapter]
    StripeAPI((Stripe API)) -- Webhooks + Signature --> WebhookHandler[Stripe Webhook Listener]
    WebhookHandler --> Service
    Service --> Stock[Stock Validation]
    Service --> DB[(Order Storage)]
    
    subgraph "Domain: Checkout"
        Action
        Service
        Notify
        Stripe
    end
```

## Security & Privacy Policy

### Webhook Validation
Se requiere el uso de `stripe.webhooks.constructEvent` utilizando el secreto específico del entorno. Cualquier petición con firma inválida debe ser rechazada inmediatamente (400 Bad Request).

### Log Masking Strategy
El middleware de logging debe filtrar el payload de las peticiones para ocultar PII (nombres, correos, direcciones) reemplazándolos por `[MASKED]` en logs de producción (9.1).

### IDOR Protection
- Los IDs de órdenes serán **UUID v4**.
- Validación estricta de propiedad: el `user_id` de la orden debe coincidir con el JWT, o se debe proveer un `guest_access_token` válido (3.2, 9.2).

## System Flows

### Flujo de Checkout con 3D Secure (SCA)

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Frontend (React 19)
    participant S as Stripe SDK
    participant B as Backend
    participant I as Emisor (Banco)

    F->>B: POST /api/checkout (OrderData)
    B->>B: Crea PaymentIntent (Stripe)
    B-->>F: Retorna client_secret
    F->>S: confirmPayment(client_secret)
    alt Requiere 3D Secure
        S->>U: Muestra Modal de Autenticación
        U->>I: Autentica (SMS/App)
        I-->>S: Éxito
    end
    S-->>F: Confirmación de Pago
    F->>U: Muestra Página de Éxito
```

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
- **Stripe Elements**: Captura segura de datos de tarjeta.
- **Payment Request Button**: Integración de Apple Pay/Google Pay con detección de compatibilidad nativa (11.1).

### Backend

#### StripeAdapter
- **Domain Verification**: Servicio del archivo de asociación de Apple en `/.well-known/` (11.1).
- **Payment Intents**: Gestión de ciclo de vida de pagos con soporte para SCA.

#### NotificationService
- **Asynchrony**: Envío de Email y SMS (Twilio) mediante colas de tareas post-pago (10.3).

## Data Models

### Physical Data Model
**Orders Table**:
- `id`: UUID v4 (PK).
- `user_id`: UUID (FK, Nullable).
- `guest_email`: String (Nullable).
- `phone_number`: String (Para SMS Twilio).
- `guest_access_token`: String (Para IDOR invitados).
- `status`: Enum (PENDING, PAID, FAILED, SHIPPED).
- `subtotal`, `tax_amount`, `shipping_cost`, `total_price`: Decimal.
- `stripe_payment_intent_id`: String.

**Database Constraints**:
- `check_total_integrity`: CHECK (total_price = subtotal + tax_amount + shipping_cost).

## Testing Strategy
- **Performance**: Validación del SLA < 5s bajo carga.
- **Security**: Tests de penetración para IDOR y validación de firmas de webhooks.
- **Apple Pay**: Verificación de dominio y pruebas en dispositivos reales iOS/macOS.
- **Higiene de Datos**: Verificación de limpieza de `sessionStorage` y enmascaramiento de logs.
