# Implementation Plan - Checkout

## Tasks

- [ ] 1. Infraestructura Segura y Datos
- [x] 1.1 (P) Configurar persistencia para órdenes y claves de idempotencia
  - Crear tabla de órdenes utilizando UUIDs v4 y soporte para patrón "Shadow User"
  - Implementar tabla de claves de idempotencia para protección contra clics repetidos
  - Configurar restricción de integridad financiera (total = subtotal + tax + shipping)
  - _Requirements: 3.1, 5.3, 9.2_

- [ ] 1.2 (P) Desarrollar middleware de seguridad y privacidad
  - Implementar middleware de enmascaramiento de datos sensibles (PII) en logs
  - Configurar Rate Limiting de 100 peticiones por IP por minuto
  - Desarrollar lógica de validación de propiedad de recursos (IDOR Protection)
  - _Requirements: 3.2, 4.6, 9.1, 9.2_

- [ ] 2. Servicios de Negocio e Integraciones
- [ ] 2.1 Implementar adaptador de Stripe y orquestador de pagos
  - Desarrollar servicio para gestión de Payment Intents con soporte para 3D Secure
  - Implementar manejador de Webhooks con validación mandatoria de firmas digitales
  - Configurar el backend para aceptar y validar payloads provenientes de Apple Pay
  - _Requirements: 8.2, 8.3, 8.4, 11.3_

- [ ] 2.2 (P) Desarrollar servicios de perfil y notificaciones omnicanal
  - Implementar actualización de dirección in-line y envío de email de seguridad
  - Desarrollar servicio de notificaciones asíncronas para Email y SMS (Twilio)
  - _Requirements: 2.4, 2.5, 3.4, 10.1, 10.3_

- [ ] 2.3 (P) Implementar motores de cálculo dinámico
  - Desarrollar `TaxService` con capa de caching (Redis/In-memory) por región
  - Implementar `ShippingService` para cálculo de costos y selección de métodos
  - _Requirements: 6.1, 6.4, 7.1, 7.2_

- [ ] 2.4 (P) Configurar infraestructura para Apple Pay
  - Implementar endpoint para servir el archivo de verificación de dominio de Apple (`/.well-known/apple-developer-merchantid-domain-association`)
  - Registrar y validar dominios de producción y staging en el Dashboard de Stripe
  - _Requirements: 11.1_

- [ ] 3. Frontend y Experiencia de Usuario (React 19)
- [ ] 3.1 Construir interfaz de Checkout con Stripe y Apple Pay
  - Implementar formulario principal utilizando `useActionState` e integrar Stripe Elements
  - Integrar el componente `PaymentRequestButton` para habilitar Apple Pay/Google Pay
  - Implementar handlers para eventos nativos de Apple Pay (cambio de dirección/envío)
  - Desarrollar lógica de mapeo entre el payload de Apple Pay y nuestro esquema de órdenes
  - _Requirements: 1.1, 2.1, 8.1, 8.4, 11.1, 11.2, 11.4_

- [ ] 3.2 (P) Implementar persistencia local e higiene de sesión
  - Desarrollar hook de sincronización con `sessionStorage` ante recargas
  - Implementar lógica de limpieza automática de datos post-compra o logout
  - _Requirements: 4.5, 4.7, 5.2_

- [ ] 4. Validación de Calidad y Rendimiento
- [ ] 4.1 Ejecutar pruebas de carga y cumplimiento de SLA
  - Validar respuesta de API < 5 segundos bajo condiciones de estrés
  - Medir flujo total de usuario (carro a confirmación) < 60 segundos
  - _Requirements: 4.1, 4.2, 4.4_

- [ ] 4.2 (P) Realizar auditoría de seguridad y robustez
  - Validar protección contra ataques IDOR y Webhook Spoofing
  - Comprobar ausencia de datos sensibles en sistemas de trazabilidad
  - _Requirements: 8.4, 9.1, 10.3_

- [ ] 5. Validación Final
- [ ] 5.1 Verificar integridad financiera y omnicanalidad
  - Pruebas unitarias de lógica impositiva y logística
  - Validar el flujo completo de Apple Pay en dispositivos físicos (iPhone/Mac)
  - _Requirements: 6.2, 7.4, 11.1_
