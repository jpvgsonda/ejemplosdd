# Technology Stack

## Architecture

Arquitectura de **Single Page Application (SPA)** con un backend de **Microservicios** o **API RESTful**.

## Core Technologies

- **Language**: TypeScript (Strict Mode)
- **Framework**: React 19 (Frontend), Node.js (Backend)
- **Runtime**: Node.js 20+

## Key Libraries

- **State Management**: React Context / TanStack Query
- **Styling**: Vanilla CSS (CSS Modules)
- **Forms**: React Hook Form / Zod (Validation)

## Development Standards

### Type Safety
Uso riguroso de interfaces y tipos. Evitar el uso de `any`. Validación de esquemas en tiempo de ejecución con Zod.

### Code Quality
Linting con ESLint y formateo con Prettier.

### Testing
Pruebas unitarias con Vitest y pruebas de integración con Playwright.

## Development Environment

### Required Tools
- Node.js >= 20.x
- npm o pnpm

### Common Commands
```bash
# Dev
npm run dev
# Build
npm run build
# Test
npm test
```

## Key Technical Decisions

- **Vanilla CSS**: Priorizamos CSS estándar para evitar dependencias pesadas de frameworks de estilo y mantener máximo control.
- **TypeScript Strict**: Garantiza la robustez del sistema de tipos desde el inicio.

---
_Document standards and patterns, not every dependency_
