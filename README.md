# Vcars

Vcars es una tienda académica de accesorios de alto rendimiento para autos deportivos. La experiencia toma de las referencias el escenario oscuro, el auto central con revelado de luz, los emblemas y la entrada escalonada de la interfaz. El carrito vende accesorios y registra solicitudes de pedido; no procesa pagos.

## Estructura

```text
Vcars/
├── frontend/       React + Vite, catálogo, selector de autos y carrito
├── backend/        Spring Boot, API REST, autenticación JWT y JPA
└── frontend-assets.md
```

## Iniciar en desarrollo

Necesitas JDK 17+ y Node.js 20.19+. El backend incluye Maven Wrapper.

1. En una terminal, inicia la API:

   ```powershell
   cd backend
   .\mvnw.cmd spring-boot:run
   ```

2. En otra terminal, inicia la tienda:

   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

3. Abre `http://127.0.0.1:5173`. La API queda en `http://127.0.0.1:8080`; su documentación Swagger está en `http://127.0.0.1:8080/swagger-ui.html`.

La API usa H2 en un archivo local bajo `backend/data/` y carga el catálogo inicial al primer inicio. Si no está disponible, el frontend muestra el catálogo local de respaldo; el checkout requiere conexión para registrar un pedido.

Para cambiar la URL de la API, copia `frontend/.env.example` a `frontend/.env.local` y edita `VITE_API_URL`.

## Funciones

- Secuencia animada de penumbra, wordmark, iluminación del auto y aparición de la interfaz.
- Selector entre Porsche 911 GT3 RS, Lamborghini Temerario y Ferrari F8 Tributo.
- Catálogo con filtros por categoría, modelo y texto; precios en CLP.
- Carrito con edición de cantidades, eliminación y persistencia local.
- Registro de pedido conectado a la API y persistido en base de datos, sin cobro en línea.
- Registro/login con contraseña BCrypt, JWT y roles `USER` / `ADMIN`.
- CRUD administrativo de accesorios, listado de pedidos y actualización de estado.
- H2 para desarrollo y perfil PostgreSQL configurable por variables de entorno.

## Pruebas de navegador

Vitest Browser ejecuta cinco casos de navegador en el motor Chromium de Google Chrome mediante Playwright. Los casos viven en `frontend/src/App.browser.test.jsx`; el informe de resultados esta en `docs/test-report.md`.

```powershell
cd frontend
npm run test:browser
```

## Documentación técnica

- [API y configuración de base de datos](backend/README.md)
- [Mapa de imágenes utilizadas](frontend-assets.md)

## Paquetes publicados en GitHub

La publicación web incluye paquetes ZIP para descargar cada parte sin perder su estructura de carpetas. Descarga los paquetes de backend, frontend, imágenes y documentación que necesites y extrae su contenido en la misma carpeta para reconstruir el proyecto. Las imágenes están separadas por categoría para respetar el límite de carga de GitHub.
