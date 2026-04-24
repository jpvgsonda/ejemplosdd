# Implementation Plan - Checkout

## Tasks

- [ ] 1. Infraestructura Segura y Datos
...

- [ ] 2. Servicios de Negocio e Integraciones
- [ ] 2.1 Implementar adaptador de Stripe y orquestador de pagos
  - Desarrollar servicio para gestión de Payment Intents con soporte para 3D Secure
  - Implementar manejador de Webhooks con validación mandatoria de firmas digitales
  - Configurar soporte para Apple Pay/Google Pay en el backend (metadata y validación)
  - _Requirements: 8.2, 8.3, 8.4, 11.3_

- [ ] 2.4 (P) Configurar validación de dominios para Apple Pay
  - Servir archivo de asociación de dominio en `/.well-known/`
  - Validar el dominio en el Dashboard de Stripe (Pruebas de entorno)
  - _Requirements: 11.1_

- [ ] 3. Frontend y Experiencia de Usuario (React 19)
- [ ] 3.1 Construir interfaz de Checkout con Stripe Elements
  - Implementar formulario principal utilizando `useActionState` y `useFormStatus`
  - Integrar Stripe Elements y el botón de Payment Request (Apple Pay)
  - Desarrollar lógica para capturar dirección de envío desde la hoja de pago nativa
  - _Requirements: 1.1, 2.1, 8.1, 8.4, 10.2, 11.1, 11.2_

- [ ] 5. Validación Final
- [ ] 5.1 Verificar integridad financiera y omnicanalidad
  - Pruebas unitarias de lógica impositiva, logística y validación de totales
  - Validar flujo de Apple Pay en dispositivos compatibles
  - _Requirements: 2.1, 3.1, 6.2, 7.4, 11.1_
