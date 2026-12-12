# Documentación de API REST — Vcars

**Base local:** `http://127.0.0.1:8080/api`  
**OpenAPI:** `http://127.0.0.1:8080/api-docs`  
**Swagger UI:** `http://127.0.0.1:8080/swagger-ui.html`  
**Formato:** JSON UTF-8. Para rutas autenticadas: `Authorization: Bearer <token>`.

## Endpoints

| Método | Ruta | Acceso | Descripción |
| --- | --- | --- | --- |
| GET | `/accessories` | Público | Lista accesorios activos; filtros opcionales `category`, `fitment`, `search`. |
| GET | `/accessories/{slug}` | Público | Obtiene un accesorio activo. |
| POST | `/auth/register` | Público | Crea cuenta USER y entrega JWT. |
| POST | `/auth/login` | Público | Valida credenciales y entrega JWT. |
| GET | `/auth/me` | JWT | Devuelve identidad y rol de la sesión. |
| POST | `/orders` | Público o JWT | Registra pedido; asociado a la cuenta si el token es válido. |
| GET | `/orders/mine` | JWT | Lista los pedidos asociados al usuario autenticado. |
| GET | `/admin/accessories` | ADMIN | Lista accesorios activos e inactivos, incluidos `databaseId` y `active`. |
| POST | `/admin/accessories` | ADMIN | Crea accesorio. Respuesta `201`. |
| PUT | `/admin/accessories/{databaseId}` | ADMIN | Actualiza accesorio por ID numérico de base de datos. |
| DELETE | `/admin/accessories/{databaseId}` | ADMIN | Retira accesorio; puede archivarlo si tiene referencias históricas. Respuesta `204`. |
| GET | `/admin/orders` | ADMIN | Lista pedidos ordenados por fecha descendente. |
| PATCH | `/admin/orders/{id}/status` | ADMIN | Cambia estado del pedido. |
| DELETE | `/admin/orders/{id}` | ADMIN | Elimina el pedido y sus líneas asociadas. Respuesta `204`. |
| GET | `/health` | Público | Estado básico de la API. |

## Ejemplos de cuerpos

### Registro

```json
{
  "fullName": "Jocsan Nahuelan",
  "email": "cliente@example.cl",
  "password": "una-clave-de-8-o-mas"
}
```

### Respuesta de autenticación

```json
{
  "token": "<JWT>",
  "tokenType": "Bearer",
  "expiresIn": 3600000,
  "user": { "id": 12, "fullName": "Jocsan Nahuelan", "email": "cliente@example.cl", "role": "USER" }
}
```

### Crear o actualizar accesorio

```json
{
  "slug": "carbon-aero-kit",
  "name": "Carbon Aero Kit",
  "label": "Splitter y difusor en carbono",
  "description": "Componentes aerodinámicos para uso en pista.",
  "category": "aero",
  "price": 1249000,
  "stock": 5,
  "art": "aero",
  "tone": "amber",
  "tag": "SERIE TRACK",
  "fitment": ["Porsche 911 GT3 RS"]
}
```

### Crear pedido

```json
{
  "customerName": "Jocsan Nahuelan",
  "email": "cliente@example.cl",
  "phone": "+56 9 1234 5678",
  "commune": "Buin",
  "items": [{ "slug": "carbon-aero-kit", "quantity": 1 }]
}
```

### Cambiar estado

```json
{ "status": "CONFIRMED" }
```

Estados válidos: `PENDING_CONFIRMATION`, `CONFIRMED`, `CANCELLED`. Los errores usan `timestamp`, `status`, `error`, `message` y, cuando aplica, `fields` con errores de validación. Los DTO de solicitud y respuesta completos se mantienen en `backend/src/main/java/cl/vcars/dto/` y OpenAPI es la referencia ejecutable.
