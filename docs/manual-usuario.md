# Manual de usuario — Vcars

## 1. Abrir la aplicación

Inicia el backend y el frontend siguiendo [la guía de integración](integracion.md). Abre `http://127.0.0.1:5173` en Chromium. Si la API está activa, el pie del catálogo indica **Catálogo conectado**; de lo contrario se usa el catálogo local y el pedido no se puede registrar.

## 2. Explorar vehículos y accesorios

1. Usa los botones del selector del hero o la sección **El Garage** para elegir Porsche 911 GT3 RS, Lamborghini Temerario o Ferrari F8 Tributo.
2. En **Accesorios**, elige una categoría, escribe una búsqueda o selecciona el vehículo compatible.
3. Revisa nombre, descripción, precio, stock y compatibilidad antes de agregar una pieza.

## 3. Preparar un pedido

1. Pulsa **Agregar al carrito** en uno o más productos.
2. Abre **Carrito**; usa `+` / `−` para cambiar cantidades o **Eliminar** para quitar una línea.
3. Pulsa **Continuar**, completa nombre, correo, teléfono y comuna, y elige **Preparar pedido**.
4. La confirmación muestra el número asignado por la API. Vcars no cobra en línea; el total y la disponibilidad se confirman antes del pago.

## 4. Crear una cuenta e iniciar sesión

1. Pulsa **Acceder** y elige **Regístrate** para crear una cuenta de cliente. Se requiere nombre, correo y contraseña de al menos 8 caracteres.
2. Para una cuenta existente, ingresa correo y contraseña y pulsa **Iniciar sesión**.
3. El espacio de cliente muestra pedidos que se hayan creado con esa sesión. Los pedidos realizados como visitante no se vinculan retroactivamente.
4. Pulsa **Cerrar sesión** para borrar la sesión del navegador.

## 5. Funciones de administrador

La cuenta ADMIN no se registra desde la página. Debe provisionarse en el servidor con `VCARS_ADMIN_EMAIL` y `VCARS_ADMIN_PASSWORD` antes de arrancar el backend. Inicia sesión en **Acceder**; el rol ADMIN mostrará **Abrir administración**.

### Accesorios

- **Nuevo:** completa slug en minúsculas con guiones, nombre, textos, categoría, precio, stock, arte, tono y vehículos compatibles separados por coma.
- **Editar:** elige un artículo y guarda los cambios.
- **Eliminar:** confirma la acción. Si el accesorio tiene referencias históricas, se archiva y deja de salir en el catálogo público para conservar los pedidos.

### Pedidos

Abre la pestaña **Pedidos**, revisa datos del cliente y líneas, elige `Pendiente de confirmación`, `Confirmado` o `Cancelado`, y pulsa **Guardar estado**.

El botón **Eliminar pedido** solicita confirmación y elimina la solicitud y sus líneas de pedido de la base de datos.

## 6. Video y formulario de contacto

La sección **Nacido para la pista** reproduce un video de YouTube incrustado; el enlace **Ver en YouTube** sirve como alternativa. El formulario **Hablemos de tu proyecto** valida campos y muestra una confirmación demostrativa; no envía correo ni guarda datos.

## 7. Ayuda si algo falla

- Comprueba que el backend escuche en `http://127.0.0.1:8080` y que `frontend/.env.local` apunte a su URL `/api`.
- Si el panel administrador devuelve `403`, verifica que la sesión sea de rol ADMIN. Si devuelve `401`, vuelve a iniciar sesión.
- Si el reproductor no carga, abre el enlace externo; el bloqueo puede depender de la configuración de privacidad o red del navegador.
