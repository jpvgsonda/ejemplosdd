# Requirements Document

## Introduction
Este documento define los requerimientos para el sistema de restablecimiento de contraseña, permitiendo a los usuarios recuperar el acceso a sus cuentas de forma segura mediante la verificación por correo electrónico.

## Requirements

### Requirement 1: Solicitud de Restablecimiento
**Objective:** Como usuario que ha olvidado su contraseña, quiero solicitar un enlace de restablecimiento, para recuperar el acceso a mi cuenta.

#### Acceptance Criteria
1. When el usuario ingresa su correo electrónico en la página de "Olvidé mi contraseña", the Auth Service shall verificar si el correo pertenece a una cuenta activa.
2. If el correo electrónico ingresado está asociado exclusivamente a un proveedor externo (OAuth/OIDC como Google o Apple), then the Auth Service shall enviar un correo informativo indicando que la cuenta se gestiona a través de dicho proveedor.
3. If el correo electrónico no está registrado, then the Auth Service shall mostrar el mismo mensaje de éxito que para cuentas existentes para evitar la enumeración de usuarios.
4. The Auth Service shall limitar la frecuencia de solicitudes de reseteo por correo electrónico para prevenir abusos.

### Requirement 2: Envío de Token Seguro
**Objective:** Como sistema, quiero enviar un token temporal al usuario, para validar su identidad de forma segura.

#### Acceptance Criteria
1. When la solicitud es válida, the Auth Service shall generar un token único y de un solo uso con una validez de 1 hora.
2. The Auth Service shall enviar un correo electrónico al usuario que contenga un enlace seguro con el token incluido.
3. While el token esté activo, the Auth Service shall invalidar cualquier token de reseteo generado previamente para la misma cuenta.

### Requirement 3: Creación de Nueva Contraseña
**Objective:** Como usuario con un enlace válido, quiero establecer una nueva contraseña, para completar el proceso de recuperación.

#### Acceptance Criteria
1. When el usuario accede al enlace de reseteo, the Frontend shall validar la vigencia del token antes de mostrar el formulario.
2. The Frontend shall requerir que la nueva contraseña cumpla con los estándares de seguridad definidos en el proyecto.
3. The Auth Service shall validar que la cuenta del usuario esté en estado "Activo" y no "Bloqueado/Suspendido" antes de procesar el cambio definitivo de contraseña.
4. If el token ha expirado o ya ha sido utilizado, then the Frontend shall mostrar un mensaje de error y sugerir al usuario iniciar una nueva solicitud.

### Requirement 4: Finalización y Seguridad
**Objective:** Como usuario, quiero que mi sesión se actualice tras el cambio, para garantizar que mi cuenta esté protegida.

#### Acceptance Criteria
1. When la contraseña es actualizada exitosamente, the Auth Service shall invalidar todas las sesiones activas del usuario.
2. The Auth Service shall enviar un correo de notificación confirmando que la contraseña ha sido cambiada.
3. The Auth Service shall registrar el evento de cambio de contraseña en los logs de auditoría para fines de seguridad.
