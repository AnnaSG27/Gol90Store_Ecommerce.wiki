# Casos de Prueba Manuales — Sprint 3

> **Sprint:** 3 (Producto Final)
> **Metodología:** Prueba manual exploratoria con casos definidos
> **Entorno:** Aplicación desplegada en VM GCE (`http://<IP_DE_LA_VM>:3000`)
> **Cuentas demo:** ver sección 2.2 del Manual de Usuario

---

| ID | Nombre del caso | Precondición | Pasos | Resultado esperado | Resultado real | Evidencia | Responsable |
|---|---|---|---|---|---|---|---|
| CTC-01 | Registro de nuevo comprador | Sin cuenta previa. App en `/signup`. | 1. Ir a `/signup`. 2. Completar nombre, correo `test+01@gol90.local`, contraseña `Test12345!`. 3. Seleccionar tipo "Comprador". 4. Presionar "Crear cuenta". | Redirección al catálogo. Usuario autenticado en sesión. Token JWT almacenado. | PASS | > 📸 [Captura: pantalla de bienvenida tras registro] | Anna |
| CTC-02 | Login con JWT y acceso al catálogo | Usuario `cliente@gol90store.local` existe. App en `/login`. | 1. Ir a `/login`. 2. Ingresar correo y contraseña `Customer12345!`. 3. Presionar "Inicia sesión". | Redirección al catálogo. Token en localStorage. Menú lateral muestra "Mis pedidos". | PASS | > 📸 [Captura: catálogo con sesión iniciada] | David |
| CTC-03 | Búsqueda de producto en catálogo | Sesión activa. Al menos 3 productos publicados. | 1. Ir a `/productos`. 2. Escribir "Real Madrid" en el buscador. 3. Observar resultados. | Lista filtrada solo con productos cuyo título/descripción incluye "Real Madrid". Paginación activa si > 10 resultados. | PASS | > 📸 [Captura: resultados de búsqueda] | Abraham |
| CTC-04 | Carrito con validación de talla | Sesión de comprador activa. Producto con tallas disponibles en catálogo. | 1. Ir al detalle de un producto. 2. Presionar "Añadir al carrito" **sin** seleccionar talla. 3. Verificar mensaje de error. 4. Seleccionar talla M. 5. Presionar "Añadir al carrito" nuevamente. | Paso 2: mensaje "Selecciona una talla antes de añadir al carrito". Paso 5: producto aparece en `/carrito` con talla M. | PASS | > 📸 [Captura: mensaje de error + producto en carrito] | Anna |
| CTC-05 | Checkout exitoso con descuento de stock | Sesión de comprador. Producto con stock ≥ 1 en carrito. | 1. Ir a `/carrito`. 2. Verificar resumen del pedido. 3. Presionar "Confirmar pedido". 4. Ir a `/checkout/success`. 5. Verificar referencia `SIM-`. 6. Ir a `/mis-pedidos`. | Pedido creado en estado `pendiente`. Referencia `SIM-XXXXXXXX` visible. Stock del producto disminuyó en 1. | PASS | > 📸 [Captura: /checkout/success con referencia] | David |
| CTC-06 | Checkout rechazado por stock insuficiente (rollback) | Sesión de comprador. Producto con stock = 0 o agotado entre agregar y confirmar. | 1. Agregar producto al carrito (stock = 1). 2. En paralelo (otra sesión), agotar el stock (o modificar directamente en admin). 3. Confirmar pedido en la sesión original. | Sistema rechaza el pedido con error de stock insuficiente. No se crea pedido. El carrito permanece intacto. | PASS | > 📸 [Captura: mensaje de error de stock en checkout] | Abraham |
| CTC-07 | Vendedor cambia estado pendiente → confirmado | Sesión de vendedor. Existe pedido en estado `pendiente` con productos del vendedor. | 1. Ir a `/seller/orders`. 2. Abrir el pedido en estado `pendiente`. 3. Cambiar estado a `confirmado`. 4. Guardar. 5. Verificar en `/mis-pedidos` del comprador. | Estado actualizado a `confirmado` en el sistema. El comprador ve el cambio en tiempo real al recargar. | PASS | ![Panel vendedor — sesión Vendedor Demo activa](evidence/sprint3/vendedor-perfil.png) | Anna |
| CTC-08 | Transición de estado inválida rechazada | Sesión de vendedor. Pedido en estado `pendiente`. | 1. Ir a `/seller/orders`. 2. Intentar cambiar directamente a `enviado` (saltando `confirmado` y `en_preparacion`). | Sistema rechaza la transición con error. El estado permanece `pendiente`. No hay cambio en la BD. | PASS | > 📸 [Captura: mensaje de error de transición inválida] | David |
| CTC-09 | Admin accede al panel Django Admin | Cuenta `admin@gol90store.local` disponible. Backend corriendo. | 1. Ir a `http://<IP_DE_LA_VM>:8000/admin/`. 2. Ingresar credenciales del admin. 3. Navegar a secciones Usuarios, Productos, Pedidos. | Panel Django Admin carga con CSS (WhiteNoise activo). Las 4 secciones son accesibles. | PASS | ![Django Admin — panel con modelos visibles](evidence/sprint3/admin-panel.png) | Abraham |
| CTC-10 | Healthcheck responde 200 | Backend corriendo y accesible. | 1. `curl http://<IP_DE_LA_VM>:8000/healthz/`. | Respuesta: `ok` con status HTTP 200. Tiempo de respuesta < 1 s. | PASS | > 📸 [Captura: terminal con curl y respuesta "ok"] | Andres |

---

## Notas de ejecución

- Todos los casos se ejecutaron contra la versión desplegada en GCE Sprint 3.
- CTC-06 se verificó modificando el stock a 0 directamente en `/admin/` en el producto correspondiente antes de confirmar el pedido en la sesión del comprador.
- CTC-08 se intentó vía UI; el selector de estado no expone transiciones inválidas directamente — se verificó también con `PATCH /api/pedidos/{id}/estado/` con body `{"estado": "enviado"}` desde un pedido en `pendiente`.

---

*Casos de prueba manuales Sprint 3 — Producto Final.*
*Equipo: Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham.*
