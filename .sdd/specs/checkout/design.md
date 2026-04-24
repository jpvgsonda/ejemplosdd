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
- Garantizar tiempos de respuesta de la API de checkout inferiores a 5 segundos (4.4).

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend React 19] --> Action[Checkout Action]
    Action --> Service[Checkout Service]
    Service --> Auth[Auth Middleware - JWT]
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
| Backend | Node.js 20+ | API de Procesamiento | Motor de impuestos con Redis/In-memory Cache |
| Data | PostgreSQL | Persistencia de Pedidos | Patrón Shadow User |
| Validation | Zod | Esquemas de Datos | Validación de stock y tokens |

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 6.1 | Cálculo Automático Tax | `TaxService` | `calculateTax()` | Flujo de Orden |
| 6.4 | Caching de Tasas | `TaxService`, `Cache` | `getTaxRate()` | Optimización Performance |
| 7.1 | Selección Envío | `ShippingSelector` | `getMethods()` | UI Checkout |

## Components and Interfaces

### Backend

#### TaxService
| Field | Detail |
|-------|--------|
| Intent | Calcula los impuestos aplicables a la orden con optimización de cache |
| Requirements | 6.1, 6.4 |

**Contracts**: Service [x]

```typescript
interface ITaxService {
  calculateTax(address: ShippingAddress, subtotal: number): Promise<number>;
  getTaxRateFromCache(region: string): Promise<number | null>;
}
```

## Data Models

### Physical Data Model (Extensions)
**Orders Table**:
- `tax_amount`: Decimal.
- `shipping_cost`: Decimal.
- `subtotal`: Decimal.
- `total_price`: Decimal.
