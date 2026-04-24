# Implementation Plan - Checkout

## Tasks

- [ ] 1. Infraestructura de Datos y Middleware
- [ ] 1.1 (P) Configurar persistencia para órdenes e idempotencia
  - Crear tabla de órdenes con soporte para patrón "Shadow User" y campos de Stripe e impuestos
  - Implementar tabla de claves de idempotencia para prevención de doble pago
  - Configurar índices para búsquedas rápidas por email de invitado y ID de usuario
  - _Requirements: 1.1, 2.1, 5.3, 6.1, 8.2_

- [ ] 1.2 (P) Implementar middleware de validación, JWT y seguridad
  - Crear middleware para detección de tipo de sujeto y validación de JWT Token
  - Implementar lógica de validación de esquemas Zod para la entrada de checkout
  - Configurar Rate Limiting de 100 peticiones por IP por minuto para el checkout
  - _Requirements: 2.1, 4.2, 4.6, 5.4_

- [ ] 2. Servicios de Negocio (Backend)
- [ ] 2.1 Implementar orquestador de Checkout y Stripe Adapter
  - Desarrollar `StripeAdapter` para la gestión de Payment Intents
  - Crear orquestador de checkout que integre impuestos, logística y pagos de Stripe
  - Implementar manejador de Webhooks de Stripe para actualizaciones asíncronas
  - _Requirements: 3.1, 5.1, 8.2, 8.3_

- [ ] 2.2 (P) Desarrollar lógica diferencial y sincronización de perfil
  - Implementar estrategia de precarga de datos para usuarios registrados mediante JWT
  - Desarrollar lógica para actualizar la dirección del perfil del usuario desde el checkout
  - Crear lógica de recolección de datos obligatorios para invitados
  - _Requirements: 1.1, 2.2, 2.4, 3.3_

- [ ] 2.3 (P) Implementar Motores de Impuestos y Logística
  - Desarrollar `TaxService` con soporte para Caching y ejecución paralela
  - Desarrollar `ShippingService` para listar métodos de entrega y calcular costos
  - _Requirements: 6.1, 6.4, 7.1, 7.2_

- [ ] 3. Componentes de UI y Acciones (Frontend)
- [ ] 3.1 Construir formulario de Checkout con Stripe Elements
  - Implementar `CheckoutForm` utilizando `useActionState` e integrar Stripe Elements
  - Desarrollar lógica para confirmar pagos que requieren SCA/3D Secure
  - Crear selector de métodos de envío y resumen dinámico del pedido
  - _Requirements: 2.4, 6.2, 7.1, 8.1, 8.4, 4.1, 4.2_

- [ ] 3.2 (P) Implementar persistencia y recuperación de datos
  - Desarrollar hook para sincronización del estado del formulario con `sessionStorage`
  - Implementar lógica de restauración automática ante recargas de página
  - _Requirements: 5.2_

- [ ] 4. Robustez y Casos de Borde
- [ ] 4.1 (P) Gestionar errores y estados de Stripe
  - Implementar pantallas de error para fallos de pago, stock agotado y timeouts
  - Desarrollar vista de espera (intersticial) para procesos de verificación externos
  - _Requirements: 3.2, 5.1, 8.4_

- [ ] 5. Validación y Optimización Final
- [ ] 5.1 Ejecutar pruebas de rendimiento y carga (SLA Check)
  - Realizar tests de carga (Stress Tests) para validar respuesta < 5s con 100 usuarios concurrentes
  - Ejecutar benchmarks de Caching para verificar ahorro de latencia en servicios de impuestos
  - Validar mediante Profiling que las llamadas a servicios externos se ejecutan en paralelo (Promise.all)
  - Medir flujo total de interacción de usuario bajo simulación de red 3G/4G para asegurar < 60s
  - _Requirements: 4.1, 4.2, 4.4, 6.4_

- [ ] 5.2* Verificar cobertura financiera y auditoría
  - Realizar pruebas unitarias de la lógica de impuestos, envío y totales
  - Validar integridad de datos tras eventos de Webhook de Stripe
  - _Requirements: 1.1, 2.1, 6.2, 8.3_
