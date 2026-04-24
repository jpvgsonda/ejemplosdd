# Technical Design - Password Reset

## Overview
Este diseño técnico describe la implementación del sistema de restablecimiento de contraseña, garantizando la seguridad de los tokens, la privacidad de los usuarios y la integridad de las cuentas mediante un flujo robusto y validado.

**Purpose**: Proveer un mecanismo seguro de recuperación de cuenta que cumpla con los estándares OWASP.
**Users**: Usuarios con cuentas locales que han perdido el acceso a su contraseña.
**Impact**: Introduce una nueva tabla de tokens y servicios de envío de correos, modificando el flujo de autenticación para invalidar sesiones.

### Goals
- Implementar generación y validación de tokens criptográficamente seguros (2.1).
- Prevenir la enumeración de usuarios mediante respuestas genéricas (1.2).
- Garantizar la invalidación de sesiones tras un cambio exitoso de contraseña (4.1).

### Non-Goals
- Restablecimiento de contraseña para cuentas OAuth (Google/Apple) (1.2).
- Recuperación mediante SMS o preguntas de seguridad.

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    Client[Frontend UI] --> API[Auth API]
    API --> Service[Password Reset Service]
    Service --> Mailer[Email Service]
    Service --> DB[(Auth Store)]
    
    subgraph "Domain: Authentication"
        Service
        API
    end
```

**Architecture Integration**:
- **Selected Pattern**: Statefull Token Pattern (Tokens almacenados en DB).
- **Domain Boundaries**: El servicio reside dentro del dominio de Autenticación. Depende del `Email Service` para la entrega.
- **Steering Compliance**: Sigue el patrón Feature-First y los estándares de seguridad definidos en `tech.md`.

### Technology Stack

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| Frontend | React 19 | UI de solicitud y cambio | Uso de `useActionState` |
| Backend | Node.js 20+ | Lógica de tokens y hashing | `crypto` para CSPRNG y SHA-256 |
| Data | PostgreSQL | Almacenamiento de tokens | Tabla `password_reset_tokens` |
| Security | Rate Limiter | Protección DoS/Spam | Basado en IP y Email |

## System Flows

### Flujo de Restablecimiento Exitoso (EARS 1.1, 2.1, 3.1, 4.1)

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Frontend
    participant B as Backend
    participant E as Email Service

    U->>F: Solicita reseteo (Email)
    F->>B: POST /api/auth/reset-request
    B->>B: Genera Token y Hash
    B->>E: Envía Email con Token original
    B-->>F: 202 Accepted (Respuesta genérica)
    F-->>U: Muestra "Revisa tu correo"
    
    U->>F: Clic en enlace (Token)
    F->>B: POST /api/auth/validate-token (Token)
    B-->>F: 200 OK (Token válido)
    
    U->>F: Ingresa nueva contraseña
    F->>B: POST /api/auth/reset-password (Token, Pass)
    B->>B: Valida, cambia pass, invalida sesiones
    B-->>F: 200 OK
    F->>U: Redirige a Login con éxito
```

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 1.1 | Solicitud Reseteo | `ResetRequestForm` | `POST /reset-request` | Solicitud |
| 1.2 | No Enumeración | `AuthAPI`, `ResetService` | Uniform Response | Solicitud |
| 2.1 | Token Seguro | `ResetService` | `crypto.randomBytes` | Generación |
| 3.1 | Validación Token | `ResetForm` | `POST /validate-token` | Cambio |
| 4.1 | Invalidar Sesiones| `AuthService`, `DB` | Session Cleanup | Finalización |

## Components and Interfaces

### Backend

#### PasswordResetService
| Field | Detail |
|-------|--------|
| Intent | Gestiona el ciclo de vida de los tokens de reseteo |
| Requirements | 2.1, 3.1, 4.1 |

**Contracts**: Service [x]

```typescript
interface PasswordResetService {
  requestReset(email: string): Promise<void>;
  validateToken(token: string): Promise<User>;
  resetPassword(token: string, newPass: string): Promise<void>;
}
```

### Data Models

#### password_reset_tokens
- `id`: UUID (PK)
- `user_id`: UUID (FK -> Users)
- `token_hash`: String (SHA-256 del token original)
- `expires_at`: Timestamp (Default: now + 1 hour)
- `created_at`: Timestamp

## Error Handling
- **Token Expired/Invalid (3.4)**: Retorna 400 Bad Request. El frontend muestra mensaje de error y enlace para nueva solicitud.
- **Account Blocked (3.3)**: Si el usuario intenta resetear una cuenta bloqueada, el servicio retorna error de validación tras la verificación del token.
- **Rate Limit Exceeded (1.4)**: Retorna 429 Too Many Requests.

## Testing Strategy
- **Unit Tests**: Generación de tokens, hashing y validación de expiración.
- **Integration Tests**: Flujo completo desde la solicitud hasta el cambio de contraseña (usando mocks para el servicio de email).
- **Security Tests**: Verificación de que el tiempo de respuesta es uniforme para correos existentes y no existentes. Pruebas de fuerza bruta sobre el endpoint de reseteo.
