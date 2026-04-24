# Test Plan - Checkout Feature

## 1. Objetivos del Plan
Garantizar que el proceso de Checkout sea robusto, seguro y cumpla con los SLAs de rendimiento definidos, asegurando una experiencia fluida tanto para invitados como para usuarios registrados.

## 2. Alcance de las Pruebas

### 2.1 Pruebas Funcionales (EARS Mapping)
| ID Caso | Requerimiento | Descripción del Test | Tipo |
| :--- | :--- | :--- | :--- |
| TC-01 | 1.1, 1.3 | Checkout como invitado con todos los campos obligatorios. | E2E |
| TC-02 | 1.2 | Sugerir login si el email de invitado ya existe, pero permitir continuar. | UI |
| TC-03 | 2.1, 2.2 | Usuario registrado con JWT válido ve sus datos precargados. | Integración |
| TC-04 | 2.4, 2.5 | Actualizar dirección in-line durante checkout y verificar correo de seguridad. | E2E |
| TC-05 | 6.1, 6.3 | Recálculo dinámico de impuestos al cambiar código postal/región. | Unitario |
| TC-06 | 7.1, 7.2 | Selección de método de envío y actualización del total_price. | E2E |
| TC-07 | 10.1, 10.2| Recepción de SMS de Twilio tras pago exitoso (PAID). | Integración |

### 2.2 Pruebas de Robustez y Casos de Borde
| ID Caso | Requerimiento | Escenario de Falla | Comportamiento Esperado |
| :--- | :--- | :--- | :--- |
| TC-08 | 5.1 | El stock se agota justo antes del clic en "Pagar". | Bloqueo de pago y mensaje 409 Conflict. |
| TC-09 | 5.3 | El usuario hace doble clic rápido en "Finalizar Compra". | Solo se procesa un pago (Idempotencia). |
| TC-10 | 5.2 | Recarga de página accidental (F5) a mitad del formulario. | Datos restaurados desde sessionStorage. |
| TC-11 | 3.3 | Pago rechazado por Stripe (Fondos insuficientes). | Mensaje de error claro y opción de reintento. |
| TC-12 | 8.3, 8.4 | Desafío 3D Secure falla o es cancelado por el usuario. | La orden permanece en PENDING, no se cobra. |

### 2.3 Pruebas de Seguridad
| ID Caso | Requerimiento | Prueba de Penetración / Auditoría | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| TC-13 | 3.2, 9.2 | Intento de acceso a `/orders/{uuid}` de otro usuario. | 403 Forbidden (Anti-IDOR). |
| TC-14 | 8.4 | Simulación de Webhook de Stripe sin firma válida. | 400 Bad Request (Signature Check). |
| TC-15 | 9.1 | Revisión de logs tras un error de procesamiento. | Datos PII (Email, Address) están enmascarados. |
| TC-16 | 4.6 | Ejecución de 101 peticiones en 30 segundos desde una IP. | 429 Too Many Requests (Rate Limit). |

### 2.4 Pruebas de Rendimiento (SLA)
| ID Caso | Requerimiento | Métrica a Validar | Umbral (Threshold) |
| :--- | :--- | :--- | :--- |
| TC-17 | 4.4, 6.4 | Tiempo de respuesta del endpoint POST `/api/checkout`. | < 5.0 segundos. |
| TC-18 | 4.1, 4.2 | Tiempo total desde Carro de Compra a Página de Éxito. | < 60.0 segundos. |
| TC-19 | 6.4 | Latencia de TaxService con Cache Hit vs Cache Miss. | Hit < 100ms / Miss < 2s. |

## 3. Entorno de Pruebas
- **Frontend**: React Testing Library + Playwright.
- **Backend**: Vitest (Unit) + Supertest (API).
- **Mocks**: 
  - Twilio API Mock.
  - Stripe SDK Testing Cards (3DS scenarios).
  - Redis Mock (para caching local).
- **Herramientas de Carga**: k6 o Artillery para validar los 5 segundos de SLA.

## 4. Criterios de Aceptación para Producción
- 100% de los casos de Seguridad (TC-13 a TC-16) aprobados.
- SLA de rendimiento cumplido en el 95% de las peticiones (P95 < 5s).
- Cobertura de código (Code Coverage) > 85% en el dominio de Checkout.
