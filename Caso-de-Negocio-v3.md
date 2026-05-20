# Caso de Negocio — Gol90 Store (v3, Sprint 3)

> **Proyecto:** Gol90 Store — Marketplace de camisetas de fútbol
> **Versión:** 3.0 — Sprint 3 Producto Final
> **Equipo:** Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham
> **Fecha:** Mayo 2026

---

## 1. Resumen ejecutivo

Gol90 Store es un marketplace multi-vendedor especializado en camisetas de fútbol —clubes, selecciones y referencias retro— dirigido a revendedores colombianos que hoy operan informalmente a través de Instagram y WhatsApp. El producto entrega catálogo digital, carrito, checkout transaccional con control de inventario y un panel de gestión para el vendedor, eliminando la fricción operativa de la venta informal.

Al cierre del Sprint 3, la plataforma está desplegada en nube pública (VM GCE), cuenta con 56 pruebas automatizadas pasando, un flujo completo comprador-vendedor-admin validado con 7 usuarios reales, y un caso de negocio que muestra viabilidad técnica, operativa y financiera. Se recomienda avanzar a un piloto controlado con 10 vendedores reales durante el siguiente trimestre.

---

## 2. Problema y oportunidad

Los revendedores de camisetas de fútbol en Colombia son un segmento atomizado: operan desde cuentas de Instagram o grupos de WhatsApp, sin inventario digital, sin trazabilidad de pedidos y sin canal propio. Sus principales fricciones son:

- **Gestión manual de pedidos:** pedidos por DM, sin confirmación automática ni control de stock.
- **Pérdida de ventas por desorden:** sin carrito ni reserva de stock, venden lo mismo a dos compradores simultáneos.
- **Nula trazabilidad:** no saben cuánto vendieron, a quién ni cuándo.
- **Dependencia de plataformas de terceros:** Instagram puede desmonetizar o bloquear cuentas sin aviso.

La oportunidad es clara: un canal propio, liviano y especializado reduce esas fricciones y le da al vendedor control de su operación sin la complejidad de montar una tienda completa en Shopify o WooCommerce.

---

## 3. Solución y propuesta de valor

Gol90 Store ofrece:

| Funcionalidad | Beneficio para el vendedor | Beneficio para el comprador |
|---|---|---|
| Catálogo digital con galería | Vitrina profesional sin saber diseño | Navegar productos sin pedir precio por DM |
| Carrito + checkout transaccional | Pedidos confirmados automáticamente | Experiencia de compra familiar |
| Control de inventario por talla | Sin sobreventa; stock actualizado en tiempo real | Siempre sabe si hay stock disponible |
| Panel de gestión de pedidos | Flujo ordenado: pendiente → confirmado → enviado → entregado | Seguimiento del estado de su pedido |
| Pago simulado (MVP) | Acepta pedidos sin pasarela real en demo | Proceso claro, sin fricción técnica |
| Panel de administración Django | Auditoría y soporte centralizado | — |

---

## 4. Mercado objetivo

**Vendedores (lado oferta):**
- Revendedores de camisetas de fútbol que operan por Instagram y WhatsApp en Colombia.
- Estimación exploratoria: ~12.000 cuentas activas con perfil "camisetas fútbol Colombia" en Instagram (basado en relevamiento manual de búsquedas, no en datos de la plataforma — **estimación aproximada**).
- Segmento primario: vendedores con 10–50 ventas/mes, sin tienda digital propia.
- Segmento secundario: tiendas barriales con surtido de camisetas que quieren canal online.

**Compradores (lado demanda):**
- Hinchas colombianos de 18–35 años, compradores habituales de indumentaria deportiva online.
- Ya compran en Mercado Libre y Falabella; buscan referencias específicas (retro, clubes locales) que los grandes marketplaces no tienen.

> ⚠️ Los números de mercado son estimaciones basadas en relevamiento exploratorio del equipo. No provienen de estudios de mercado formales.

---

## 5. Modelo de negocio

| Palanca | Descripción | Ingresos proyectados (escenario base) |
|---|---|---|
| Comisión por venta | 8% sobre el valor de cada pedido confirmado | Principal fuente de ingresos |
| Plan premium vendedor | $29.000 COP/mes para vendedores con > 30 ventas/mes: badge "Vendedor verificado", posicionamiento prioritario en catálogo | Ingresos recurrentes |

**Flujo de valor:**
1. Vendedor publica productos en Gol90 Store.
2. Comprador navega, agrega al carrito y confirma el pedido.
3. El vendedor gestiona el pedido y lo entrega.
4. Gol90 Store retiene el 8% en la liquidación (cuando se integre la pasarela real).

---

## 6. Viabilidad del proyecto

### 6.1 Viabilidad técnica

**Stack comprobado:**
- Backend: Django 6.0.2 + Django REST Framework 3.15 + Simple JWT — stack maduro con amplia adopción en producción.
- Frontend: Next.js 16 + React 19 + TypeScript + Bun — soporte standalone para despliegue en contenedor.
- Base de datos: PostgreSQL 16 con transacciones atómicas (`select_for_update`) para checkout sin sobreventa.
- Infraestructura: VM GCE `e2-small` con Docker Compose — sencillo de operar y suficiente para el volumen esperado en piloto.

**Calidad del código:**
- **56 tests automatizados pasando** al cierre del Sprint 3 (modelos, vistas, flujo checkout, transiciones de estado).
- Deployment validado en GCE: 3 contenedores (db, backend, frontend) corriendo con Docker Compose.
- `python manage.py check --deploy` sin errores críticos.

**Riesgos técnicos identificados y mitigados:**
| Riesgo | Probabilidad | Mitigación Sprint 4 |
|---|---|---|
| Integración pasarela de pago real (Wompi/MercadoPago) | Media | Historia planificada; API bien documentada |
| Escalabilidad de imágenes de productos | Media | Cloud Storage o S3 en Sprint 4 |
| CSRF/XSS en formularios de upload | Baja | WhiteNoise + CSRF_TRUSTED_ORIGINS configurados; revisión de seguridad pendiente |

### 6.2 Viabilidad operativa

**Equipo:** 4 personas durante 3 sprints (Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham).

**Proceso:**
- Ceremonias Scrum cumplidas en los 3 sprints: Planning, Dailies, Review, Retrospectiva.
- 0 issues críticos abiertos al cierre del Sprint 3.
- Backlog Sprint 4 definido con 4 historias derivadas de pruebas de usabilidad reales.

**Operación post-MVP (6 primeros meses):**
- 1 desarrollador part-time (mantenimiento, pasarela, bugs).
- 1 customer success part-time (onboarding de vendedores, soporte).
- Total: ~2 personas a tiempo parcial — manejable en etapa de piloto.

### 6.3 Conclusión de viabilidad

El proyecto es **viable técnica y operativamente**. Las dependencias críticas (pasarela de pago, escalabilidad de imágenes) son conocidas, de bajo riesgo y con camino de resolución claro en Sprint 4. El equipo demostró capacidad de entrega continua en 3 sprints con calidad comprobada.

---

## 7. Análisis costo-beneficio

### Costos

| Ítem | Costo estimado |
|---|---|
| Infraestructura VM GCE (`e2-small` + IP) | ~$17 USD/mes (~$204 USD/año) |
| Infraestructura piloto (6 meses) | ~$102 USD |
| Desarrollo 1 FTE 6 meses (dev junior Colombia) | ~$12.000.000 COP |
| Customer success 0.5 FTE 6 meses | ~$6.000.000 COP |
| **Total 6 meses** | **~$18.000.000 COP + $102 USD infra** |

### Beneficios (escenario base)

| Mes | Vendedores activos | Ventas/vendedor/mes | Ticket promedio | Comisión 8% |
|---|---|---|---|---|
| 1–2 | 5 | 10 | $80.000 COP | $320.000 COP/mes |
| 3–4 | 15 | 12 | $80.000 COP | $1.152.000 COP/mes |
| 5–6 | 30 | 15 | $85.000 COP | $3.060.000 COP/mes |

**Ingresos acumulados 6 meses (escenario base):** ~$13.064.000 COP.

**Punto de equilibrio estimado:** ~14 meses con crecimiento sostenido a 30 vendedores activos promedio con 15 ventas/mes.

> Los números asumen que la pasarela de pago real está integrada desde el mes 1 del piloto (no en el MVP académico actual).

---

## 8. Riesgos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Competencia de marketplaces grandes (ML, Falabella) | Alta | Medio | Diferenciación por especialización (camisetas retro, clubes locales no listados en grandes plataformas) |
| Dependencia de pasarela de pago (Wompi/MP) | Media | Alto | Plan B: integración con múltiples pasarelas; inicio con Wompi como principal |
| Churn de vendedores si la plataforma no genera ventas rápido | Media | Alto | Onboarding activo, soporte 1:1 en primeros 3 meses; meta de 10 ventas en el primer mes |
| Issues de copyright con marcas deportivas (Nike, Adidas, clubes) | Alta | Alto | Cláusula en TyC que responsabiliza al vendedor; revisión manual de primeros uploads |
| Fraudes (pedidos falsos, no entrega) | Baja-Media | Medio | Sistema de estados con trazabilidad completa; Sprint 4: reseñas y reputación de vendedor |
| Dependencia del equipo académico post-curso | Alta | Medio | Documentación técnica completa; código en GitHub público con licencia abierta |

---

## 9. Conclusión y recomendación

Gol90 Store demostró en 3 sprints que el MVP es técnicamente sólido, operativamente entregable y financieramente viable bajo supuestos razonables. Las pruebas de usabilidad con 7 usuarios reales confirmaron que el flujo comprador-vendedor es funcional y comprensible, con 4 mejoras de bajo esfuerzo ya aplicadas y 4 historias bien definidas para Sprint 4.

**Recomendación:** avanzar a un **piloto controlado de 10 vendedores reales** durante el siguiente trimestre (julio–septiembre 2026), con integración de pasarela de pago real (Wompi) como requisito previo al lanzamiento. El piloto permite validar la retención de vendedores, el volumen de transacciones reales y los costos operativos antes de cualquier inversión significativa de marketing o infraestructura.

---

*Caso de negocio versión 3 — Sprint 3 Producto Final.*
*Equipo: Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham.*
