# Requirements Document

## Introduction
Este documento detalla los requerimientos funcionales para el proceso de Checkout, permitiendo transacciones tanto para usuarios invitados como para usuarios registrados, garantizando una experiencia de compra fluida y segura.

## Requirements

### Requirement 1: Checkout de Invitados
...

### Requirement 8: Integración con Stripe y 3D Secure (SCA)
...

### Requirement 10: Notificación vía SMS (Twilio)
...

### Requirement 11: Soporte para Apple Pay (vía Stripe)
**Objective:** Como usuario de dispositivos Apple, quiero pagar utilizando Apple Pay, para completar mi compra de forma instantánea sin ingresar datos de tarjeta manualmente.

#### Acceptance Criteria
1. The Frontend shall detectar automáticamente si el dispositivo del usuario es compatible con Apple Pay y mostrar el botón de pago rápido.
2. The Checkout System shall utilizar la información de envío y contacto provista por Apple Pay para pre-completar la orden, reduciendo el tiempo total de checkout.
3. The Backend shall procesar los pagos de Apple Pay utilizando el flujo de Stripe Payment Intents existente, garantizando la misma seguridad y trazabilidad que los pagos manuales.
4. The Checkout System shall validar que la dirección de envío capturada desde Apple Pay sea compatible con los métodos de envío disponibles antes de confirmar el cargo.
