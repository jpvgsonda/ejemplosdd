# Technical Design - Checkout

## Overview
Este diseño técnico describe la implementación del proceso de Checkout para la plataforma, soportando flujos para usuarios invitados y registrados bajo una arquitectura unificada que prioriza el rendimiento y la experiencia de usuario (UX).

**Purpose**: Facilitar la finalización de compras de forma rápida y segura, minimizando la fricción mediante el uso de tecnologías modernas (React 19) y patrones de diseño robustos.
**Users**: Usuarios invitados y clientes registrados con cuentas activas.
**Impact**: Introduce el sistema de gestión de pedidos y la integración con la lógica de pago, perfil de usuario, impuestos y logística.

### Goals
- Implementar un flujo de checkout que se complete en menos de 60 segundos totales (4.1, 4.2).
- Garantizar la exactitud en el cálculo de impuestos con alta disponibilidad mediante caching (6.1, 6.4).
- Permitir la actualización de datos de perfil (direcciones) "in-line" sin abandonar el flujo (2.4).
- Asegurar la resiliencia del sistema mediante rate limiting (100 req/IP/min) e idempotencia (4.6, 5.3).

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend React 19] --> Action[Checkout Action]
    Action --> Service[Checkout Service]
    Service --> Auth[Auth Middleware - JWT]
    Service --> RateLimit[Rate Limiter Middleware]
    Service --> User[User Profile Service]
    Service --> Tax[Tax Calculation Service]
    Tax --> TaxCache[(Tax Rates Cache)]
    Service --> Ship[Shipping & Logistics Service]
    Service --> Provider[Payment Provider Simulator]
    Service --> Stock[Stock Validation]
    Service --> DB[(Order Storage)]
    
    subgraph "Domain: Checkout"
        Action
        Service
        Tax
        Ship
        Stock
    end
```

### Technology Stack

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| Frontend | React 19 | UI y Gestión de Acciones | Desglose dinámico de impuestos y envío |
| Backend | Node.js 20+ | API de Procesamiento | Rate Limiting: 100 req/IP/min |
| Data | PostgreSQL | Persistencia de Pedidos | Patrón Shadow User |
| Validation | Zod | Esquemas de Datos | Validación de stock y tokens |

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 4.6 | Rate Limiting | `RateLimitMiddleware` | IP-based counter | Middleware |
| 6.4 | Caching de Tasas | `TaxService`, `Cache` | `getTaxRate()` | Optimización Performance |

## Components and Interfaces

### Backend

#### RateLimitMiddleware
- **Configuración**: 100 peticiones por minuto por dirección IP.
- **Persistencia**: Uso de cache en memoria o Redis para el contador.

## Error Handling
- **Too Many Requests (4.6)**: Retorna 429. El mensaje debe indicar al usuario que espere un momento antes de reintentar.
- **Stock Exhausted (5.1)**: Retorna 409 Conflict.
