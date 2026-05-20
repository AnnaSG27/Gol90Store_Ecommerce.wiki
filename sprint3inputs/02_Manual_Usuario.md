# Manual de Usuario — Gol90 Store

> **Página Wiki sugerida:** `Manual de Usuario`
> **Versión:** Sprint 3 (Producto Final)
> **Aplicación:** Gol90 Store — tienda online de camisetas de fútbol
> **URL pública:** *(reemplazar tras el despliegue — ver sección Despliegue de la Wiki)*

---

## Índice

1. [Bienvenida](#1-bienvenida)
2. [Antes de empezar](#2-antes-de-empezar)
3. [Manual del comprador](#3-manual-del-comprador)
4. [Manual del vendedor](#4-manual-del-vendedor)
5. [Manual del administrador](#5-manual-del-administrador)
6. [Preguntas frecuentes](#6-preguntas-frecuentes)
7. [Soporte y contacto](#7-soporte-y-contacto)

---

## 1. Bienvenida

**Gol90 Store** es una tienda online especializada en camisetas de fútbol —clubes, selecciones y referencias retro— pensada para emprendedores que hoy venden por Instagram y WhatsApp y quieren operar con un canal propio, ordenado y profesional.

La plataforma soporta dos roles principales: el **comprador** (cliente final que navega el catálogo y compra) y el **vendedor** (emprendedor que registra productos, recibe pedidos y administra su operación). Adicionalmente existe un rol **administrador** con acceso al panel Django Admin.

Este manual está organizado para que cada rol encuentre rápido lo que necesita.

---

## 2. Antes de empezar

### 2.1 Requisitos

- Navegador moderno: Chrome, Firefox, Safari o Edge (últimas 2 versiones).
- Conexión a internet estable.
- No requiere instalación de software.

### 2.2 Cuentas demo disponibles

Para evaluación y demostración, la plataforma incluye tres cuentas precargadas:

| Rol | Correo | Contraseña |
|---|---|---|
| Comprador | `cliente@gol90store.local` | `Customer12345!` |
| Vendedor | `vendedor@gol90store.local` | `Seller12345!` |
| Administrador | `admin@gol90store.local` | `Admin12345!` |

> ⚠️ Estas credenciales son **solo para entorno de demostración académica**. En un despliegue productivo real deben rotarse o deshabilitarse.

### 2.3 Glosario rápido

| Término | Significado |
|---|---|
| Catálogo | Listado público de productos disponibles. |
| Producto | Una camiseta con título, descripción, precio, imágenes, tallas y stock por talla. |
| Carrito | Lista temporal de productos elegidos antes de confirmar la compra. Se guarda en tu navegador. |
| Pedido | Resultado de un checkout exitoso; tiene un identificador, estado y referencia de pago. |
| Pago simulado | El cobro no es real; se emite una referencia `SIM-{uuid}` con fines de demostración. |
| Estado del pedido | `pendiente → confirmado → en preparación → enviado → entregado` (o `cancelado`). |
| Panel vendedor | Sección privada accesible solo a usuarios con tipo `freelancer` o `ambos`. |

---

## 3. Manual del comprador

### 3.1 Explorar el catálogo (sin crear cuenta)

1. Abre la URL pública de Gol90 Store.
2. En la página de inicio, presiona el botón verde **"Ir al catálogo"**.
3. Verás el listado de camisetas disponibles, cada una con foto, nombre, precio y vendedor.

> 💡 No necesitas iniciar sesión para navegar el catálogo. Solo para comprar.

### 3.2 Buscar y filtrar productos

En la página `/productos`:

- **Buscar por palabra:** escribe el nombre del equipo o término en la caja de búsqueda (ej. "Real Madrid", "retro").
- **Filtrar por precio:** usa los campos *precio mínimo* y *precio máximo*.
- **Ordenar:** por más reciente, precio ascendente o precio descendente.

Los resultados se paginan automáticamente.

### 3.3 Ver el detalle de un producto

1. Toca cualquier tarjeta de producto.
2. Se abre `/productos/{id}` con la galería de imágenes (hasta 3), descripción completa, precio, tallas disponibles y el nombre del vendedor.
3. Selecciona la **talla** que quieras (botón).
4. Ajusta la **cantidad** si vas a llevar más de uno.
5. Presiona **"Añadir al carrito"**.

> ⚠️ Si no seleccionas talla, el sistema te avisará "Selecciona una talla antes de añadir al carrito".

### 3.4 Crear tu cuenta

Antes de comprar necesitas una cuenta. Si ya la tienes, salta al paso 3.5.

1. En el menú superior derecho, presiona **"Crear cuenta"** o ve a `/signup`.
2. Completa el formulario en dos pasos:
   - **Paso 1:** datos básicos (nombre, correo, contraseña).
   - **Paso 2:** tipo de usuario (selecciona **Comprador**).
3. Presiona **"Crear cuenta"**.
4. Serás redirigido automáticamente al catálogo, ya con sesión iniciada.

### 3.5 Iniciar sesión

1. Ve a `/login` o presiona **"Iniciar sesión"** en el menú.
2. Ingresa tu correo (placeholder de ejemplo: `hincha@gol90store.com`) y contraseña.
3. Presiona **"Inicia sesión"**.

Si las credenciales son correctas, te llevará al catálogo. Si no, verás un mensaje en rojo bajo el formulario.

### 3.6 Revisar el carrito

1. En el menú, presiona el icono del carrito o ve a `/carrito`.
2. Verás la lista de productos seleccionados con cantidad, talla, precio unitario y subtotal.
3. Puedes:
   - **Aumentar/disminuir** la cantidad con los botones `+` / `−`.
   - **Eliminar** un producto con el botón de basura.
   - **Vaciar carrito** con el enlace al final de la lista.
4. A la derecha verás el **Resumen del pedido** con el total.

> 💡 El carrito se guarda en tu navegador (`localStorage`). Si cierras y vuelves, los productos siguen ahí. Si cambias de dispositivo, no.

### 3.7 Confirmar el pedido (checkout)

1. Desde `/carrito`, presiona el botón verde **"Confirmar pedido"**.
2. El sistema procesa el pago **simulado** y emite una referencia `SIM-XXXXXXXX`.
3. Si todo va bien:
   - El stock se descuenta automáticamente.
   - Tu pedido queda en estado `pendiente`.
   - Eres redirigido a `/checkout/success` con la referencia de pago.
4. Si el stock se agotó mientras estabas en el carrito, el sistema revertirá la operación y te mostrará un error.

> ⚠️ El pago es **simulado**: no se cobra a ninguna tarjeta real ni se conecta con pasarela. Esto está documentado y es parte del alcance académico del MVP.

### 3.8 Consultar el estado de tus pedidos

1. En el menú lateral, presiona **"Mis pedidos"** o ve a `/mis-pedidos`.
2. Verás la lista de todos tus pedidos con:
   - Identificador del pedido.
   - Fecha.
   - Estado actual (con color: amarillo pendiente, azul confirmado/en preparación, verde enviado/entregado, gris cancelado).
   - Total.
3. Toca un pedido para ver el detalle: productos, talla, cantidad, precio y dirección.

Los estados posibles son:

| Estado | Significado |
|---|---|
| `pendiente` | El vendedor aún no ha confirmado tu pedido. |
| `confirmado` | El vendedor confirmó que tiene stock y procederá. |
| `en preparación` | El vendedor está alistando tu pedido. |
| `enviado` | El pedido salió y está en camino. |
| `entregado` | Recibiste el pedido. |
| `cancelado` | El pedido fue cancelado (por ti o por el vendedor). |

### 3.9 Editar tu perfil

1. En el menú lateral, presiona **"Mi perfil"** o ve a `/profile`.
2. Edita los campos que quieras: nombre, teléfono, dirección, ciudad, país.
3. Presiona **"Guardar cambios"**.

### 3.10 Cerrar sesión

En el menú lateral, abajo del todo, presiona **"Cerrar sesión"**. Volverás a la página de inicio sin token activo.

---

## 4. Manual del vendedor

> El vendedor es un usuario con tipo `freelancer` o `ambos`. En el sidebar verá un ítem adicional: **"Panel vendedor"**.

### 4.1 Acceder al panel del vendedor

1. Inicia sesión con una cuenta de tipo vendedor.
2. En el sidebar, presiona **"Panel vendedor"** (junto al ítem aparece un badge con el número de pedidos pendientes).
3. Llegas al dashboard del vendedor en `/seller`.

### 4.2 Registrar un producto nuevo

1. En el panel vendedor, ve a **"Mis productos"** (`/seller/products`).
2. Presiona el botón **"+ Nuevo producto"** o ve a `/seller/products/new`.
3. Completa el formulario:
   - **Título** (obligatorio): nombre de la camiseta.
   - **Descripción** (obligatorio): detalles, temporada, marca.
   - **Categoría**: clubes, selecciones, retro u otra.
   - **Precio** (obligatorio, en pesos colombianos).
   - **Tallas y stock**: indica cuántas unidades tienes por talla (S, M, L, XL, XXL).
   - **Imágenes**: sube hasta 3 imágenes (JPG o PNG).
4. Presiona **"Publicar producto"**.
5. Si todo está correcto, serás redirigido al listado de tus productos y verás el nuevo en estado `publicado`.

### 4.3 Editar un producto

1. En `/seller/products`, presiona el botón **"Editar"** sobre cualquier producto.
2. Modifica los campos necesarios.
3. Presiona **"Guardar cambios"**.

> 💡 Si pones el stock total en `0`, el producto queda automáticamente en estado `agotado` y deja de aparecer al comprador.

### 4.4 Eliminar (descatalogar) un producto

1. En `/seller/products`, presiona el botón **"Eliminar"** sobre el producto.
2. Confirma la acción.
3. El producto pasa a estado `agotado` (no se borra de la base de datos para preservar el histórico de pedidos antiguos).

### 4.5 Ver pedidos recibidos

1. En el panel vendedor, ve a **"Pedidos"** (`/seller/orders`).
2. Verás la lista de pedidos que contienen productos tuyos, con:
   - Identificador del pedido.
   - Comprador.
   - Estado actual.
   - Total.
   - Fecha.

### 4.6 Cambiar el estado de un pedido

1. En `/seller/orders`, toca el pedido que quieres gestionar.
2. Verás el detalle del pedido y un selector de estado.
3. Cambia el estado según corresponda. Solo se permiten transiciones válidas:

```
pendiente → confirmado → en_preparacion → enviado → entregado
                          ↑
                        cancelado (permitido hasta en_preparacion)
```

4. El cambio se guarda inmediatamente y el comprador podrá verlo en su `/mis-pedidos`.

> ⚠️ No puedes saltarte estados. Por ejemplo, no puedes pasar directamente de `pendiente` a `enviado`. El sistema rechazará la transición.

### 4.7 Buenas prácticas operativas

- Confirma los pedidos en menos de 24 horas para mantener buena reputación.
- Si vas a cancelar un pedido, hazlo antes de que pase a `en_preparacion`: después, el sistema no permite cancelar.
- Mantén las imágenes de los productos en buena calidad: la primera imagen es la que se ve en el catálogo.
- Si subes una nueva versión del producto (cambio de temporada), edita el existente en lugar de crear uno nuevo, para no fragmentar tu inventario.

---

## 5. Manual del administrador

El administrador accede al panel Django Admin para soporte técnico y auditoría.

### 5.1 Acceder al admin

1. Ve a `/admin/` en la URL del backend.
2. Inicia sesión con la cuenta administrador.
3. Verás las secciones: Usuarios, Productos, Pedidos, Pagos.

### 5.2 Acciones disponibles

- **Usuarios:** alta, baja y cambio de tipo de usuario.
- **Productos:** edición de cualquier producto (incluso de otros vendedores).
- **Pedidos:** consulta de todos los pedidos del sistema, ver pagos asociados, forzar cambios de estado (solo casos excepcionales).
- **Pagos:** revisar referencias `SIM-XXX` y su estado.

> ⚠️ Como administrador, evita modificar pedidos sin coordinación con el vendedor: rompe la trazabilidad operativa.

---

## 6. Preguntas frecuentes

**¿El pago es real?**
No. Es un pago simulado con referencia `SIM-XXXXXXXX`. No se cobra a ninguna tarjeta. Está documentado como parte del alcance académico del MVP.

**¿Por qué no veo "Panel vendedor"?**
Porque tu cuenta es de tipo `cliente`. Solo cuentas de tipo `freelancer` o `ambos` ven ese ítem.

**¿Puedo comprar un producto de mi propio inventario?**
Técnicamente sí, pero no es recomendable: confunde tu propio histórico de pedidos.

**¿Qué pasa si pierdo conexión a mitad del checkout?**
La operación se hace en una transacción atómica. O se completa entera o no se completa: no quedarás cobrado sin pedido.

**¿Cómo recupero mi contraseña?**
En esta versión MVP la recuperación de contraseña no está implementada en frontend. Contacta al administrador o usa el formulario de soporte.

**¿Funciona en celular?**
Sí. La interfaz es responsive. Para una experiencia óptima en pantallas pequeñas, usa el menú hamburguesa.

---

## 7. Soporte y contacto

Para incidentes, dudas o reportes:

- **Repositorio:** https://github.com/AnnaSG27/Gol90Store_Ecommerce
- **Issues:** https://github.com/AnnaSG27/Gol90Store_Ecommerce/issues
- **Equipo del proyecto:** Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham

---

## Anexo A — Referencia rápida de pantallas

| Pantalla | URL | Rol |
|---|---|---|
| Home | `/` | Público |
| Catálogo | `/productos` | Público |
| Detalle de producto | `/productos/{id}` | Público |
| Login | `/login` | Público |
| Registro | `/signup` | Público |
| Carrito | `/carrito` | Público (requiere login para checkout) |
| Checkout exitoso | `/checkout/success` | Comprador |
| Mis pedidos | `/mis-pedidos` | Comprador |
| Mi perfil | `/profile` | Cualquier autenticado |
| Panel vendedor | `/seller` | Vendedor |
| Pedidos del vendedor | `/seller/orders` | Vendedor |
| Mis productos | `/seller/products` | Vendedor |
| Nuevo producto | `/seller/products/new` | Vendedor |
| Editar producto | `/seller/products/{id}/edit` | Vendedor |
| Admin Django | `/admin/` (backend) | Administrador |

---

*Manual de usuario producido como entregable del Sprint 3 — Producto Final.*
*Próximas mejoras planeadas (Sprint 4 hipotético): video tutorial de 3 minutos del flujo comprador, mini-tour interactivo embebido en la primera visita.*
