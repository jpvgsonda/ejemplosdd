# Project Structure

## Organization Philosophy

Adoptamos un enfoque **Feature-First** para la organización del código, donde cada funcionalidad principal reside en su propio directorio, agrupando componentes, lógica y tipos relacionados.

## Directory Patterns

### Core Features (`/src/features/`)
**Location**: `/src/features/[feature-name]/`  
**Purpose**: Contiene toda la lógica de negocio, componentes de UI y hooks específicos de una funcionalidad.  
**Example**: `/src/features/checkout/`

### Shared Components (`/src/components/`)
**Location**: `/src/components/ui/`  
**Purpose**: Componentes atómicos y de sistema de diseño reutilizables sin lógica de negocio.  
**Example**: `/src/components/ui/Button.tsx`

## Naming Conventions

- **Files**: `kebab-case` para archivos generales, `PascalCase.tsx` para componentes React.
- **Components**: `PascalCase`
- **Functions**: `camelCase`

## Import Organization

```typescript
import { Button } from '@/components/ui'
import { useCheckout } from '@/features/checkout/hooks'
```

**Path Aliases**:
- `@/`: `/src/`

## Code Organization Principles

- **Separación de Preocupaciones**: La lógica de negocio debe estar separada de la presentación mediante hooks personalizados.
- **Inmutabilidad**: Preferencia por datos inmutables y funciones puras siempre que sea posible.

---
_Document patterns, not file trees. New files following patterns shouldn't require updates_
