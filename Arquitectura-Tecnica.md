# Arquitectura Técnica — Gol90 Store

> **Versión:** Sprint 3 (Producto Final)
> **Stack:** Django 6 + Next.js 16 + PostgreSQL 16 + Docker Compose

---

## 1. Arquitectura desplegada en VM GCE

```
                        Internet
                            │
              ┌─────────────┴──────────────┐
              │   VM GCE — IP fija pública  │
              │   (e2-small, us-central1)   │
              │                             │
              │  ┌─────────────────────┐    │
              │  │ frontend :3000      │◄───┼── Usuarios (navegador)
              │  │ Next.js 16          │    │
              │  │ standalone + bun    │    │
              │  └──────────┬──────────┘    │
              │             │ http          │
              │             │ NEXT_PUBLIC_  │
              │             │ API_URL:8000  │
              │  ┌──────────▼──────────┐    │
              │  │ backend  :8000      │◄───┼── /admin/, /api/, /healthz/
              │  │ Django 6 + DRF      │    │
              │  │ gunicorn 3 workers  │    │
              │  └──────────┬──────────┘    │
              │             │ red docker    │
              │  ┌──────────▼──────────┐    │
              │  │ db (sin puerto ext) │    │
              │  │ PostgreSQL 16-alpine│    │
              │  │ volumen pgdata_prod │    │
              │  └─────────────────────┘    │
              └─────────────────────────────┘
```

**Notas de la arquitectura Sprint 3:**
- Sin Nginx ni HTTPS (Sprint 4).
- Sin reverse proxy: acceso directo por puertos 3000 y 8000.
- La DB solo es accesible dentro de la red Docker interna.
- WhiteNoise sirve los archivos estáticos del admin Django directamente desde gunicorn.

---

## 2. Diagrama ER simplificado

```
┌─────────────────┐        ┌──────────────────────┐
│    Usuario      │        │      Producto         │
│─────────────────│        │──────────────────────│
│ id (UUID) PK   │        │ id (UUID) PK          │
│ email           │        │ titulo                │
│ password        │        │ descripcion           │
│ tipo_usuario    │        │ precio                │
│ nombre          │        │ categoria             │
│ telefono        │        │ estado                │
│ direccion       │◄───────│ vendedor_id (FK)      │
│ ciudad          │        │ creado_en             │
└────────┬────────┘        └──────────┬────────────┘
         │                            │
         │                ┌───────────▼──────────┐
         │                │   ImagenProducto      │
         │                │──────────────────────│
         │                │ id (UUID) PK          │
         │                │ producto_id (FK)      │
         │                │ imagen (FileField)    │
         │                │ orden                 │
         │                └──────────────────────┘
         │
         │  comprador_id  ┌──────────────────────┐
         └───────────────►│      Pedido           │
                          │──────────────────────│
                          │ id (UUID) PK          │
                          │ comprador_id (FK)     │
                          │ estado                │
                          │ total                 │
                          │ creado_en             │
                          └──────────┬────────────┘
                                     │
              ┌──────────────────────┘
              │
┌─────────────▼────────┐        ┌──────────────────────┐
│     PedidoItem        │        │        Pago           │
│──────────────────────│        │──────────────────────│
│ id (UUID) PK          │        │ id (UUID) PK          │
│ pedido_id (FK)        │        │ pedido_id (FK)        │
│ producto_id (FK)      │        │ referencia (SIM-...)  │
│ talla                 │        │ monto                 │
│ cantidad              │        │ estado                │
│ precio_unitario       │        │ creado_en             │
└───────────────────────┘        └──────────────────────┘
```

**Estados del pedido:**
```
pendiente → confirmado → en_preparacion → enviado → entregado
                ↓
            cancelado  (permitido hasta en_preparacion)
```

Las transiciones inválidas son rechazadas por el backend (`PATCH /api/pedidos/{id}/estado/`).

---

## 3. Secuencia de checkout (flujo crítico)

```
Cliente          Frontend          Backend             DB
   │                │                  │                │
   │ "Confirmar"    │                  │                │
   │────────────────►                  │                │
   │                │ POST /api/pedidos/checkout/       │
   │                │─────────────────►                 │
   │                │                  │ BEGIN TX        │
   │                │                  │────────────────►
   │                │                  │ SELECT ... FOR UPDATE (stock)
   │                │                  │────────────────►
   │                │                  │◄────────────────
   │                │                  │ [validar stock suficiente]
   │                │                  │                │
   │                │                  │ [Si stock OK:] │
   │                │                  │ UPDATE stock   │
   │                │                  │────────────────►
   │                │                  │ INSERT Pedido  │
   │                │                  │────────────────►
   │                │                  │ INSERT PedidoItems
   │                │                  │────────────────►
   │                │                  │ INSERT Pago(SIM-uuid)
   │                │                  │────────────────►
   │                │                  │ COMMIT          │
   │                │                  │────────────────►
   │                │ 201 {pedido, ref}│                │
   │                │◄─────────────────                 │
   │ /checkout/success               │                │
   │◄────────────────                  │                │
   │                │                  │                │
   │                │                  │ [Si stock insuficiente:]
   │                │                  │ ROLLBACK        │
   │                │                  │────────────────►
   │                │ 409 stock error  │                │
   │                │◄─────────────────                 │
   │ Error visible  │                  │                │
   │◄────────────────                  │                │
```

El `select_for_update()` garantiza que dos checkouts simultáneos del mismo producto no generen sobreventa.

---

*Arquitectura técnica Sprint 3 — Producto Final.*
*Equipo: Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham.*
