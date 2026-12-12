# Informe de pruebas del frontend

**Fecha:** 12 de diciembre de 2026
**Comando:** `npm run test:browser`
**Herramientas:** Vitest Browser 5.1.2, Playwright y Chromium usando Google Chrome instalado.

## Resultado

- Archivos de prueba: 1
- Pruebas ejecutadas: 7
- Pruebas aprobadas: 7
- Pruebas fallidas: 0

## Casos revisados

| Caso | Comportamiento comprobado |
|---|---|
| Catalogo y categoria | Carga de productos desde la API simulada y filtro por categoria. |
| Fitment y busqueda | Filtro por modelo compatible y texto del accesorio. |
| Carrito | Incremento de unidades y eliminacion de un producto. |
| Formulario de contacto | Campos obligatorios, correo y confirmacion del envio. |
| Pedido | Validacion de datos, envio del contenido del carrito y confirmacion del pedido. |
| Registro | Envío del formulario de registro, manejo de respuesta y persistencia local de la sesión JWT recibida. |
| Administración | Login ADMIN, lectura protegida, creación/actualización/eliminación de accesorios, cambio de estado y eliminación confirmada de un pedido. |

## Alcance

Las pruebas ejercitan la interfaz en Chromium. `fetch` se simula, incluyendo respuestas de autenticación, catálogo, administración y pedidos. Las pruebas comprueban qué rutas, métodos y cuerpos envía la interfaz, pero no contactan el backend real: no validan BCrypt, firma/expiración JWT, permisos del servidor, transacciones ni persistencia en H2/PostgreSQL. Tampoco se ha calculado un porcentaje de cobertura de líneas o ramas. La compilación del frontend se valida aparte con `npm run build`.
