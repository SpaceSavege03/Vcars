# Guion de presentación individual — Vcars

**Duración sugerida:** 8–10 minutos. Mantén la API y la interfaz ejecutándose antes de comenzar. Usa datos de demostración, no contraseñas personales.

## Orden de exposición

1. **Problema y alcance (45 s).** Vcars transforma la referencia visual de autos de alto rendimiento en una vitrina de accesorios. Aclara que el carrito registra solicitudes y no procesa pagos.
2. **Interfaz y HTML semántico (1 min).** En `frontend/src/App.jsx` muestra `main`, `header`, `nav`, `section`, `form` y `footer`; explica etiquetas, enlaces, botones, `label`, `required`, tipos `email` y el `iframe` del video.
3. **React y estado (1 min).** Explica componentes (`AccessoryCard`, `CartDrawer`, `AccountPanel`, `AdminPanel`), estado del catálogo/carrito/sesión y persistencia del carrito.
4. **Validaciones (1 min).** Muestra el checkout vacío para ver validación del navegador; luego datos válidos. Explica que el backend vuelve a validar DTOs y stock, porque la validación del navegador no es una medida de seguridad.
5. **REST y persistencia (1–2 min).** Abre Swagger en `/swagger-ui.html`; enseña catálogo, registro/login, creación de pedido y rutas ADMIN. Muestra `backend/src/main/java/cl/vcars/service/OrderService.java` para explicar cálculo en servidor y persistencia JPA.
6. **Autenticación y roles (1 min).** Login recibe JWT, las peticiones autenticadas llevan `Authorization: Bearer`, el registro público crea `USER` y la cuenta ADMIN se provisiona desde variables de entorno. Muestra que las rutas administrativas también tienen restricción en Spring Security.
7. **Panel de gestión (1 min).** Ingresa con credenciales ADMIN de demo; crea o edita un accesorio, revisa el listado de pedidos y cambia un estado. Si el artículo tiene historial, la eliminación conserva la referencia y lo archiva. La eliminación de un pedido solicita confirmación y quita sus líneas asociadas.
8. **Pruebas, Git y entrega (1 min).** Enseña `docs/test-report.md`, ejecuta `npm run test:browser` si el tiempo lo permite, y muestra historial/commits y estructura de carpetas. Explica que las pruebas del navegador usan API simulada y no son pruebas de la BD.

## Archivos para señalar

| Tema | Archivo |
| --- | --- |
| Interfaz, flota y secciones | `frontend/src/App.jsx` |
| Llamadas REST y token | `frontend/src/data/api.js` |
| Vistas de cuenta y administración | `frontend/src/components/AccountPanel.jsx`, `AdminPanel.jsx` |
| Pruebas Chromium | `frontend/src/App.browser.test.jsx` |
| Endpoints y autorización | `backend/src/main/java/cl/vcars/controller/` y `config/SecurityConfig.java` |
| Reglas de catálogo/pedidos | `backend/src/main/java/cl/vcars/service/` |
| Esquema y documentación ejecutable | `backend/src/main/java/cl/vcars/model/`, Swagger UI |

## Comandos útiles

```powershell
# API
cd backend
.\mvnw.cmd spring-boot:run

# Web
cd frontend
npm run dev

# Pruebas y build
npm run test:browser
npm run build
```

## Preguntas que conviene poder responder

- ¿Por qué se simula la API en las pruebas de React? Para aislar los comportamientos de interfaz; una verificación de extremo a extremo debe usar el backend real.
- ¿Qué ocurre si se intenta abrir el panel sin rol ADMIN? La API rechaza sus rutas; esconder un botón en frontend no reemplaza la autorización del servidor.
- ¿Qué significa eliminar un accesorio que ya aparece en un pedido? Se desactiva para mantener el historial y se excluye del catálogo público.
- ¿Dónde se guarda el JWT? En el almacenamiento local del navegador para esta demostración; una app productiva puede elegir una estrategia de cookies seguras y protección XSS más estricta.
- ¿Se cobra el pedido? No. Es una solicitud que se confirma fuera de la aplicación.
