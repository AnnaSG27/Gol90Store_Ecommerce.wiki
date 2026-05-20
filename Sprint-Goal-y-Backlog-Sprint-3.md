# Sprint Goal y Backlog — Sprint 3

> **Sprint:** 3 — Producto Final
> **Duración:** Segunda quincena de mayo 2026
> **Equipo:** Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham

---

## Sprint Goal

> *"Estabilizar el MVP V2, desplegarlo en una nube pública, ejecutar pruebas de usabilidad con usuarios reales y entregar manual de usuario y caso de negocio finales."*

---

## Historias ejecutadas en Sprint 3

| ID | Historia | Puntos | Estado |
|---|---|---|---|
| HU-S3-01 | Estabilización del backend: env-driven settings, WhiteNoise, healthz, entrypoint condicional | 3 SP | Completado |
| HU-S3-02 | Dockerfiles de producción para backend (gunicorn) y frontend (standalone) | 3 SP | Completado |
| HU-S3-03 | Docker Compose de producción y `.env.prod.example` para VM GCE | 2 SP | Completado |
| HU-S3-04 | Despliegue en VM Google Compute Engine con IP estática y firewall | 5 SP | Completado |
| HU-S3-05 | Pruebas de usabilidad con 7 participantes (protocolo Sprint 2 ejecutado) | 5 SP | Completado |
| HU-S3-06 | Ajustes de UX post-usabilidad: F-01 talla, F-02 panel vendedor, F-03 texto demo, F-04 mis pedidos | 3 SP | Completado |
| HU-S3-07 | Manual de usuario (comprador, vendedor, admin) | 3 SP | Completado |
| HU-S3-08 | Caso de negocio v3: sección de viabilidad técnica y operativa | 2 SP | Completado |
| HU-S3-09 | Casos de prueba manuales CTC-01..CTC-10 y reporte | 2 SP | Completado |
| HU-S3-10 | Wiki Sprint 3: todos los entregables publicados | 2 SP | Completado |

**Total ejecutado:** 30 Story Points

---

## Historias diferidas a Sprint 4 (hipotético)

Derivadas de los hallazgos de usabilidad (ver [Pruebas de Usabilidad — Resultados](Pruebas-de-Usabilidad-Resultados)):

| ID | Historia | Puntos | Hallazgo origen |
|---|---|---|---|
| HU-S4-01 | Sistema de toasts global (react-hot-toast) para feedback visual en cambios de estado y errores | 2 SP | F-05 |
| HU-S4-02 | Rediseño de `/checkout/success` con resumen visual del pedido y CTA a "Mis pedidos" | 3 SP | F-06 |
| HU-S4-03 | Filtros por estado y rango de fechas en `/seller/orders` con paginación | 5 SP | F-07 |
| HU-S4-04 | Rediseño barra de filtros del catálogo: visible, no colapsado, con conteo de resultados | 5 SP | F-08 |

**Total diferido:** 15 Story Points

---

## Criterios de éxito del Sprint 3

| Criterio | Meta | Resultado |
|---|---|---|
| Aplicación desplegada en nube pública | URL accesible desde navegador externo | ✅ `http://<IP_DE_LA_VM>:3000` |
| Pruebas de usabilidad ejecutadas | 7 participantes, 8 tareas | ✅ 27/30 tareas completadas |
| Tasa de éxito usabilidad | ≥ 80% | ✅ 82,1% |
| Tests automatizados pasando | 56 tests OK | ✅ 56/56 |
| Manual de usuario entregado | Cubre 3 roles | ✅ Comprador, vendedor, admin |
| Caso de negocio v3 entregado | Con sección de viabilidad | ✅ 9 secciones |

---

*Sprint Goal y Backlog Sprint 3 — Producto Final.*
*Equipo: Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham.*
