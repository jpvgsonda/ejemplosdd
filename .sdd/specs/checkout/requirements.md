# Requirements Document

## Introduction
Este documento detalla los requerimientos funcionales para el proceso de Checkout, permitiendo transacciones tanto para usuarios invitados como para usuarios registrados, garantizando una experiencia de compra fluida y segura.

## Requirements

### Requirement 1: Checkout de Invitados
**Objective:** Como un usuario no registrado, quiero realizar una compra sin crear una cuenta, para completar mi pedido de forma rápida.

#### Acceptance Criteria
1. When el usuario selecciona "Checkout como Invitado", the Checkout Service shall solicitar correo electrónico, dirección de envío y detalles de pago.
2. If el correo electrónico ingresado ya está asociado a una cuenta existente, then the Checkout Service shall sugerir al usuario iniciar sesión pero permitir continuar como invitado.
3. The Checkout Service shall validar que todos los campos obligatorios de envío y pago estén completos antes de permitir la revisión del pedido.

### Requirement 2: Checkout de Usuarios Registrados
**Objective:** Como un usuario registrado, quiero usar mis datos guardados durante el checkout, para finalizar mi compra con el mínimo esfuerzo.

#### Acceptance Criteria
1. The Checkout Service shall validar que el usuario registrado posea un JWT Token válido antes de permitir el acceso a sus datos guardados.
2. While el usuario ha iniciado sesión mediante un token válido, the Checkout Service shall precargar la dirección de envío predeterminada y el método de pago preferido.
3. When el usuario decide cambiar la dirección de envío durante el checkout, the Checkout Service shall permitir la selección de otras direcciones guardadas o la creación de una nueva.
4. The Checkout Service shall permitir al usuario guardar una dirección nueva o actualizada como predeterminada directamente desde el flujo de checkout, sin necesidad de navegar a la configuración del perfil.
5. If la dirección de perfil es actualizada desde el checkout, the User Service shall enviar un correo informativo de seguridad al usuario confirmando el cambio.
6. The Checkout Service shall mostrar el historial de puntos o recompensas aplicables antes de la confirmación final del pago.

### Requirement 3: Procesamiento y Confirmación de Pedido
**Objective:** Como cliente, quiero recibir una confirmación clara tras mi compra, para tener constancia de que mi pedido ha sido procesado correctamente.

#### Acceptance Criteria
1. When el pago es procesado exitosamente, the Checkout Service shall generar un número de pedido único basado en UUID v4 y mostrar una página de confirmación.
2. The Checkout System shall validar que solo el propietario de la orden (o el invitado mediante token firmado) pueda acceder a la página de confirmación del pedido (IDOR protection).
3. If el pago es rechazado por la pasarela, then the Checkout Service shall mostrar un mensaje de error descriptivo y permitir al usuario intentar con otro método de pago.
4. The Checkout Service shall enviar un correo electrónico de confirmación de pedido al finalizar la transacción exitosamente.

### Requirement 4: Rendimiento y Experiencia de Usuario
**Objective:** Como usuario, quiero que el proceso de checkout sea rápido y eficiente, para evitar la frustración y el abandono del carrito.

#### Acceptance Criteria
1. The Checkout System shall garantizar que el tiempo total desde el inicio del checkout hasta la confirmación final sea inferior a 60 segundos.
2. The Checkout System shall asegurar que el flujo completo, desde el carro de compra hasta la página de confirmación, sea de menos de 60 segundos para un usuario con velocidad típica de internet.
3. Where se requieran verificaciones de seguridad externas (ej. 3D Secure), the Checkout System shall excluir el tiempo de espera en sistemas externos del cómputo de los 60 segundos de interacción local.
4. The Backend API shall responder a las solicitudes de procesamiento de pedido en un tiempo máximo de 5 segundos.
5. While el proceso de checkout está en curso, the Frontend shall mostrar indicadores de progreso y retroalimentación visual al usuario para mantenerlo informado.
6. The Backend API shall implementar un límite de tasa (rate limiting) de 100 peticiones por IP por minuto para proteger el endpoint de checkout contra abusos.
7. The Frontend shall limpiar inmediatamente todos los datos del checkout almacenados en `sessionStorage` tras una confirmación de pago exitosa o cierre de sesión.

### Requirement 5: Robustez y Casos de Borde
**Objective:** Como sistema, quiero manejar situaciones excepcionales de forma segura, para garantizar la integridad de las transacciones y la satisfacción del usuario.

#### Acceptance Criteria
1. If el stock de un producto se agota mientras el usuario está en el checkout, then the Checkout Service shall notificar al usuario y bloquear el pago final hasta que se actualice el carrito.
2. The Checkout System shall persistir los datos ingresados en el formulario localmente para que, ante una recarga accidental o pérdida temporal de conexión, el usuario no pierda su progreso.
3. The Backend shall implementar un mecanismo de idempotencia para evitar el cobro doble si el usuario envía el formulario múltiples veces.
4. While un usuario registrado usa datos guardados, the Checkout System shall validar la vigencia y completitud de dichos datos antes de proceder al pago.

### Requirement 6: Cálculo de Impuestos y Tasas
**Objective:** Como responsable financiero, quiero que el sistema calcule correctamente los impuestos, para cumplir con las regulaciones fiscales vigentes.

#### Acceptance Criteria
1. The Checkout Service shall calcular automáticamente los impuestos aplicables basados en la dirección de envío confirmada por el usuario.
2. The Frontend shall mostrar un desglose claro del monto de impuestos antes de que el usuario proceda al pago final.
3. When la dirección de envío es modificada durante el checkout, the Checkout Service shall recalcular instantáneamente los impuestos correspondientes.
4. The Tax Service shall utilizar un mecanismo de caching para las tasas impositivas por región, garantizando que el tiempo de consulta no impacte el SLA de 5 segundos de la API.

### Requirement 7: Selección de Envío y Logística
**Objective:** Como usuario, quiero elegir cómo recibir mi pedido, para ajustar el costo y el tiempo de entrega a mis necesidades.

#### Acceptance Criteria
1. The Checkout Service shall presentar al usuario las opciones de envío disponibles para su dirección (ej. Estándar, Express).
2. The Checkout Service shall calcular dinámicamente el costo de envío basado en el método seleccionado y la ubicación de entrega.
3. When el usuario cambia el método de envío, the Frontend shall actualizar inmediatamente el total acumulado del pedido.
4. The Checkout System shall requerir la selección de un método de envío válido antes de permitir proceder al pago final.

### Requirement 8: Integración con Stripe y 3D Secure (SCA)
**Objective:** Como sistema, quiero utilizar Stripe con soporte para 3D Secure, para garantizar transacciones seguras y el cumplimiento de la normativa Strong Customer Authentication (SCA).

#### Acceptance Criteria
1. The Frontend shall integrar Stripe Elements para la captura segura de datos de pago.
2. The Checkout Service shall implementar el flujo de Stripe Payment Intents para gestionar la autorización y captura de fondos.
3. The Frontend shall manejar automáticamente el desafío de 3D Secure mediante el SDK de Stripe cuando el banco emisor lo requiera.
4. The Checkout Service shall verificar obligatoriamente la firma digital de todos los Webhooks entrantes de Stripe para prevenir la suplantación de eventos de pago (Spoofing).

### Requirement 9: Seguridad y Privacidad de Datos
**Objective:** Como sistema, quiero proteger la información sensible de los usuarios y garantizar la trazabilidad segura, para cumplir con estándares de seguridad y privacidad.

#### Acceptance Criteria
1. The Logging Service shall enmascarar automáticamente datos sensibles (PII) como nombres, correos electrónicos y direcciones completas antes de persistir cualquier log de error o trazabilidad.
2. The API shall utilizar UUIDs v4 para todos los identificadores de recursos públicos (Orders, Payments) para evitar ataques de enumeración e IDOR.

### Requirement 10: Notificación vía SMS (Twilio)
**Objective:** Como cliente, quiero recibir una confirmación de mi pedido vía SMS, para tener un registro rápido en mi dispositivo móvil.

#### Acceptance Criteria
1. When la orden es marcada como pagada (PAID), the Notification Service shall enviar un SMS de confirmación al número de teléfono del usuario utilizando Twilio.
2. The SMS message shall incluir el ID del pedido y el monto total de la transacción.
3. The Notification Service shall procesar el envío de SMS de forma asíncrona para no afectar el tiempo de respuesta de la API de checkout.
4. If el envío del SMS falla, the Notification Service shall registrar el error pero no interrumpir la finalización del proceso de compra del usuario.
