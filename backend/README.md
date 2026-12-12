# Vcars API

Backend REST construido con Spring Boot, Spring Security, JWT y Spring Data JPA.

## Requisitos

- JDK 17 o superior
- Maven Wrapper incluido

## Ejecución en Windows

Desde esta carpeta ejecuta:

```powershell
.\mvnw.cmd spring-boot:run
```

La API queda disponible en `http://127.0.0.1:8080`. Swagger UI: `http://127.0.0.1:8080/swagger-ui.html`.

## Base de datos

H2 se configura por defecto y guarda sus datos bajo `data/`. Para PostgreSQL configura las variables de entorno indicadas en `src/main/resources/application-postgres.yml` y activa el perfil `postgres`.

## Seguridad

Registro y login devuelven JWT. Las rutas administrativas exigen el rol `ADMIN`; las solicitudes protegidas envían `Authorization: Bearer <token>`.

Consulta [API REST](../docs/api.md) e [integración](../docs/integracion.md) para el listado de endpoints y la conexión con el frontend.
