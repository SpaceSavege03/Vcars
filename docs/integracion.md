# Integración, instalación y entrega — Vcars

## Requisitos

- Node.js compatible con Vite 8 y npm.
- JDK 17 o superior. El Maven Wrapper descarga la versión de Maven requerida.
- Chromium (Chrome) para ejecutar las pruebas de navegador.

## Arranque local

En una terminal PowerShell:

```powershell
cd backend
`$env:VCARS_ADMIN_EMAIL = "admin@vcars.local"
`$env:VCARS_ADMIN_PASSWORD = "define-una-clave-segura"
.\mvnw.cmd spring-boot:run
```

En otra terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env.local
npm run dev
```

Abre `http://127.0.0.1:5173`. La variable `VITE_API_URL` del frontend debe apuntar a `http://127.0.0.1:8080/api`. El backend permite por defecto los puertos locales de Vite; si cambia el origen, agrega el origen exacto a `VCARS_CORS_ORIGINS`.

## Flujo de integración

1. `App.jsx` solicita el catálogo público; si la API no responde, conserva los productos locales.
2. El carrito almacena cantidades en `localStorage`; al finalizar, el cliente convierte cada línea a `{slug, quantity}` y envía los datos del comprador.
3. Tras login o registro, el token y usuario se guardan como `vcars-session`. `data/api.js` añade el encabezado Bearer a las peticiones posteriores.
4. En el montaje de la aplicación se valida la sesión con `GET /auth/me`. Si falla, se elimina la sesión local.
5. Los usuarios ADMIN abren el panel, que consume `GET/POST/PUT/DELETE /admin/accessories` y `GET/PATCH/DELETE /admin/orders`.
6. Spring Security valida el JWT y los controladores administrativos exigen `ROLE_ADMIN`; la autorización del servidor es la barrera real, aunque la interfaz oculte acciones.

## Configuración de datos y seguridad

- Desarrollo usa H2 en archivo (`backend/data/`), carga accesorios de ejemplo al primer inicio y conserva datos entre reinicios.
- PostgreSQL se habilita con `SPRING_PROFILES_ACTIVE=postgres` y `VCARS_DATABASE_URL`, `VCARS_DATABASE_USERNAME`, `VCARS_DATABASE_PASSWORD`.
- Define `VCARS_JWT_SECRET` como clave Base64 privada de al menos 32 bytes y configura `VCARS_JWT_EXPIRATION_MS` según el entorno.
- Provisiona el primer administrador con `VCARS_ADMIN_EMAIL` y `VCARS_ADMIN_PASSWORD`; los valores deben ser secretos de entorno, nunca parte del repositorio.
- `VCARS_CORS_ORIGINS` contiene una lista separada por comas de orígenes autorizados.
- En producción usa HTTPS, una clave JWT privada y una base de datos administrada; el secreto incluido por defecto es solo de desarrollo.

## Pruebas y compilación

```powershell
cd frontend
npm run test:browser
npm run build
```

`test:browser` abre Chromium mediante Vitest Browser y Playwright. Las pruebas frontend simulan `fetch`: comprueban contratos observados desde la interfaz, pero no sustituyen una prueba de integración con un backend y base de datos reales. Para la API:

```powershell
cd backend
.\mvnw.cmd test
```

La generación de cobertura de líneas/ramas no está configurada. Consulta [el informe de pruebas](test-report.md) antes de presentar cifras.

## Paquetes separados

Entrega como archivos independientes `Vcars-frontend.zip`, `Vcars-backend.zip` y `Vcars-documentacion.zip`. El ZIP del frontend incluye su `public/assets/`; el paquete backend no incluye datos locales ni credenciales. Extrae los tres en una carpeta común manteniendo sus nombres de carpeta.
