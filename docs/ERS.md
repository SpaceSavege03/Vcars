# Especificación de Requisitos de Software (ERS)

**Proyecto:** Vcars — catálogo y solicitud de accesorios automotrices  
**Versión:** 1.0 · **Fecha:** 12 de diciembre de 2026  
**Tipo:** aplicación web académica de frontend y API REST

## 1. Propósito

Definir los requisitos funcionales y de calidad de Vcars. La solución muestra vehículos y accesorios, permite armar un carrito y registrar solicitudes de pedido; el personal administrador gestiona accesorios y estados de pedido.

## 2. Alcance

Vcars incluye una interfaz React adaptable, una API Spring Boot, persistencia JPA en H2 para desarrollo con opción de PostgreSQL, autenticación JWT y roles `USER` / `ADMIN`. El pedido es una solicitud de compra: no hay pasarela ni cobro en línea. El formulario de contacto valida y confirma la interacción localmente; no envía ni persiste mensajes.

## 3. Actores

| Actor | Descripción |
| --- | --- |
| Visitante | Explora la flota y el catálogo, filtra productos y prepara un pedido sin iniciar sesión. |
| Cliente registrado | Inicia sesión, registra pedidos asociados a su cuenta y consulta su historial. |
| Administrador | Accede al panel protegido para crear, editar y retirar accesorios, revisar pedidos y cambiar su estado. |
| API / base de datos | Valida peticiones, aplica reglas y persiste cuentas, catálogo y pedidos. |

## 4. Requisitos funcionales

| ID | Requisito | Criterio de aceptación |
| --- | --- | --- |
| RF-01 | Mostrar los tres vehículos de la vitrina y su información destacada. | Se puede cambiar el auto mostrado y navegar a la colección. |
| RF-02 | Mostrar accesorios desde la API, con catálogo local de respaldo. | Si la API está disponible se marca como conectada; si falla, se mantiene la tienda visible. |
| RF-03 | Buscar y filtrar accesorios por categoría y vehículo compatible. | Los resultados coinciden con los filtros seleccionados. |
| RF-04 | Mantener un carrito con cantidades y eliminación de líneas. | El total se recalcula y el carrito sobrevive a la recarga del navegador. |
| RF-05 | Validar y registrar pedidos. | Se exigen nombre, correo, teléfono, comuna y al menos un artículo disponible; la API devuelve el número del pedido. |
| RF-06 | Registrar cuentas de clientes e iniciar sesión. | El registro crea rol `USER`; login entrega un token JWT y los datos de cuenta. |
| RF-07 | Consultar la cuenta y los pedidos propios. | `/api/auth/me` y `/api/orders/mine` requieren JWT válido. |
| RF-08 | Gestionar accesorios desde el panel administrador. | ADMIN puede consultar, crear, actualizar y eliminar/archivar usando las rutas protegidas. |
| RF-09 | Gestionar pedidos desde el panel administrador. | ADMIN consulta, actualiza el estado y puede eliminar un pedido con confirmación. |
| RF-10 | Presentar contenido audiovisual incorporado. | La sección de pista incluye reproductor de video incrustado y enlace alternativo a YouTube. |
| RF-11 | Validar el formulario de contacto en el navegador. | El formulario impide campos inválidos y muestra confirmación local al completarse. |

## 5. Requisitos no funcionales

| ID | Requisito |
| --- | --- |
| RNF-01 | La interfaz se adapta a escritorio y móvil y usa etiquetas, botones y estados accesibles. |
| RNF-02 | Los precios se muestran en pesos chilenos (CLP). |
| RNF-03 | El backend usa validaciones de Jakarta Validation, contraseñas BCrypt y JWT sin sesión de servidor. |
| RNF-04 | Las rutas de administración y los datos de cuenta requieren autenticación; la administración exige rol `ADMIN`. |
| RNF-05 | Los orígenes CORS se configuran mediante `VCARS_CORS_ORIGINS`. |
| RNF-06 | Las pruebas de interfaz se ejecutan en navegador Chromium con Vitest Browser y Playwright. |
| RNF-07 | La API documenta sus operaciones con OpenAPI/Swagger. |

## 6. Reglas de negocio y límites

- El registro público asigna siempre el rol `USER`; el administrador inicial se configura en el entorno del backend.
- Cada línea de pedido referencia un slug de accesorio activo y una cantidad positiva no superior al stock informado.
- El total se calcula en el servidor con los precios vigentes.
- Si un accesorio ya está referenciado por un pedido, `DELETE` lo marca inactivo para conservar el historial.
- Los estados de pedido son `PENDING_CONFIRMATION`, `CONFIRMED` y `CANCELLED`.
- La eliminación administrativa de un pedido borra la solicitud y sus líneas asociadas; la interfaz pide confirmación antes de enviarla.
- La API no procesa pago ni descuenta stock. La disponibilidad y el total final se confirman fuera de esta demostración.

## 7. Casos de uso principales

### UC-01 — Preparar pedido

1. Visitante filtra productos y agrega uno o más al carrito.
2. Completa nombre, correo, teléfono y comuna.
3. El navegador valida los datos y envía `POST /api/orders` con `items: [{slug, quantity}]`.
4. La API comprueba disponibilidad, calcula el total, guarda el pedido y devuelve su ID.

### UC-02 — Administrar el catálogo

1. Administrador inicia sesión con credenciales provisionadas por el servidor.
2. La interfaz conserva el JWT y lo envía como `Authorization: Bearer ...`.
3. El administrador crea, edita o retira un accesorio desde el panel.
4. La API verifica el rol y valida el DTO antes de persistir.

### UC-03 — Actualizar un pedido

1. Administrador abre la pestaña Pedidos.
2. Selecciona un estado y guarda.
3. La interfaz envía `PATCH /api/admin/orders/{id}/status`; la API aplica el nuevo estado.

## 8. Fuera de alcance

Pagos electrónicos, despacho, integración con inventario externo, recepción/persistencia del formulario de contacto, recuperación de contraseña y autorización por correo. Estos límites deben explicarse en la presentación.
