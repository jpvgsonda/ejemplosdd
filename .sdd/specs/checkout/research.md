# Research & Design Decisions - Checkout

## Summary
...
- **Twilio SMS Integration**: Confirmaciones asíncronas para proteger el SLA.
- **Apple Pay Integration**: Se utilizará el motor de Stripe para Apple Pay para garantizar "Express Checkout" en un solo toque.

## Research Log

### Apple Pay Domain Verification
- **Context**: Habilitación de Apple Pay en la web.
- **Findings**: Apple requiere que el dominio sea validado mediante un archivo específico en `.well-known/`. Stripe automatiza gran parte de este flujo si el archivo se sirve correctamente.
- **Implications**: Se debe asegurar que el servidor de estáticos o el framework web permita servir archivos sin extensiones o en rutas ocultas.

## Design Decisions

### Decision: Uso de Payment Request Button de Stripe
- **Rationale**: Provee una interfaz unificada que soporta Apple Pay, Google Pay y Microsoft Pay automáticamente, reduciendo el código personalizado y mejorando la conversión.
