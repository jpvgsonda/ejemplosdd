# Implementation Plan - Checkout

## Tasks

- [ ] 1. Infraestructura de Datos y Middleware
- [ ] 1.1 (P) Configurar persistencia para órdenes e idempotencia
  - Crear tabla de órdenes con soporte para patrón "Shadow User" y campos de impuestos y envío
  - Implementar tabla de claves de idempotencia para prevención de doble pago
  - Configurar índices para búsquedas rápidas por email de invitado y ID de usuario
  - _Requirements: 1.1, 2.1, 5.3, 6.1, 7.2_

- [ ] 1.2 (P) Implementar middleware de validación, JWT y seguridad
  - Crear middleware para detección de tipo de sujeto y validación de JWT Token
  - Implementar lógica de validación de esquemas Zod para la entrada de checkout
  - Configurar Rate Limiting de 100 peticiones por IP por minuto para el checkout
  - _Requirements: 2.1, 4.2, 4.6, 5.4_

- [ ] 2. Servicios de Negocio (Backend)
- [ ] 2.1 Implementar orquestador de Checkout y Tax Service
  - Desarrollar `TaxService` con soporte para Caching (Redis/In-memory) para tasas fiscales
  - Crear orquestador de checkout que integre impuestos, stock y gestión de líneas de pedido
  - Implementar adaptador para simulador de pasarela de pago con soporte para 3DS
  - _Requirements: 3.1, 5.1, 6.1, 6.3, 6.4_

- [ ] 2.2 (P) Desarrollar lógica diferencial y sincronización de perfil
  - Implementar estrategia de precarga de datos para usuarios registrados mediante JWT
  - Desarrollar lógica para actualizar la dirección del perfil del usuario desde el checkout
  - Crear lógica de recolección de datos obligatorios para invitados
  - _Requirements: 1.1, 2.2, 2.4, 3.3_

- [ ] 2.3 (P) Implementar Motor de Logística y Envío
  - Desarrollar `ShippingService` para listar métodos de entrega y calcular costos
  - Integrar reglas de negocio para determinar disponibilidad de transportistas por zona
  - _Requirements: 7.1, 7.2_

- [ ] 3. Componentes de UI y Acciones (Frontend)
- [ ] 3.1 Construir formulario de Checkout con React 19
  - Implementar `CheckoutForm` utilizando `useActionState` para el ciclo de vida del pago
  - Desarrollar selector de métodos de envío con actualización dinámica de costos
  - Desarrollar resumen del pedido con desglose dinámico de impuestos y envío
  - Desarrollar editor de direcciones "in-line" con recálculo automático de tasas
  - _Requirements: 2.4, 6.2, 7.1, 7.3, 4.1, 4.2, 4.4_

- [ ] 3.2 (P) Implementar persistencia y recuperación de datos
  - Desarrollar hook para sincronización del estado del formulario con `sessionStorage`
  - Implementar lógica de restauración automática ante recargas de página
  - Crear sistema de limpieza de datos sensibles tras éxito o expiración de sesión
  - _Requirements: 5.2_

- [ ] 4. Robustez y Casos de Borde
- [ ] 4.1 (P) Gestionar errores y estados de conflicto
  - Implementar pantallas de error para stock agotado con redirección al carro
  - Desarrollar manejo de rechazos de pago con opción de reintento inmediato
  - Crear vista de espera (intersticial) para procesos de verificación externos
  - _Requirements: 3.2, 5.1_

- [ ] 4.2 (P) Asegurar integridad mediante idempotencia
  - Implementar generación de UUID de transacción en el cliente
  - Configurar envío de cabecera `x-idempotency-key` en todas las peticiones de pago
  - Desarrollar manejo de respuestas duplicadas en el cliente
  - _Requirements: 5.3_

- [ ] 5. Validación y Optimización Final
- [ ] 5.1 Ejecutar pruebas de rendimiento y carga
  - Realizar tests de latencia de API para asegurar respuestas < 5s (incluyendo impuestos con cache)
  - Optimizar carga de componentes mediante `Suspense` y code splitting
  - Validar flujo total (carro a confirmación) en menos de 60s con red limitada
  - _Requirements: 4.1, 4.2, 6.1, 6.4, 7.2_

- [ ] 5.2* Verificar cobertura de casos críticos y auditoría financiera
  - Realizar pruebas unitarias de la lógica de impuestos (cache miss/hit), envío y "Shadow User"
  - Ejecutar suites de integración para validación de totales (subtotal + tax + shipping = total)
  - Validar integridad de datos en la base de datos tras múltiples fallos de red
  - _Requirements: 1.1, 2.1, 2.4, 5.4, 6.2, 7.4_
