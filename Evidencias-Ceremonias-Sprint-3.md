# Evidencias de Ceremonias — Sprint 3

> **Sprint:** 3 — Producto Final
> **Período:** Segunda quincena de mayo 2026
> **Equipo:** Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham

---

## 1. Sprint Planning

| Campo | Detalle |
|---|---|
| **Fecha** | 12 de mayo de 2026 |
| **Duración** | 1.5 horas |
| **Asistentes** | Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham |
| **Modalidad** | Presencial |

**Acuerdos clave:**
- Sprint Goal definido: despliegue en VM GCE + usabilidad + manual + caso de negocio.
- Backlog priorizado: 10 historias, 30 SP total.
- Abraham responsable de coordinar las sesiones de usabilidad (17 y 18 de mayo).
- Andres responsable del despliegue en GCE (deadline: 16 de mayo para tener entorno listo antes de la usabilidad).
- David responsable del manual de usuario y ajustes de UI post-usabilidad.
- Anna responsable del caso de negocio v3 y la wiki.

> 📸 [Captura: tablero de planificación con historias y SP del Sprint 3]

---

## 2. Daily Stand-ups

Se realizaron daily stand-ups asincrónicos por canal de equipo durante las 2 semanas del sprint. Resumen de días clave:

| Fecha | Andres | Anna | David | Abraham |
|---|---|---|---|---|
| 13/05 | Configurando Dockerfiles prod | Redactando caso de negocio v3 | Avanzando manual vendedor | Preparando protocolo de usabilidad |
| 15/05 | VM levantada, healthz responde | Sección viabilidad técnica lista | Manual comprador completado | Reclutando participantes P01-P07 |
| 17/05 | Ajustando CORS/ALLOWED_HOSTS | Revisando wiki Sprint 2 | Moderando sesión S1 y S2 | Observando y tomando notas |
| 19/05 | Documentando despliegue | Finalizando wiki Sprint 3 | Aplicando ajustes F-01..F-04 | Redactando reporte de usabilidad |
| 20/05 | Revisión final y commit | Revisión final wiki | Tests manuales CTC-01..CTC-10 | Reporte automático de tests |

> 📸 [Captura: canal del equipo con mensajes de daily del 15 de mayo]

---

## 3. Sprint Review

| Campo | Detalle |
|---|---|
| **Fecha** | 20 de mayo de 2026 |
| **Duración** | 45 minutos |
| **Asistentes** | Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham + docente (stakeholder) |
| **Modalidad** | Presencial |

**Demo realizada:**
1. Acceso a `http://<IP_DE_LA_VM>:3000` desde el navegador del stakeholder.
2. Flujo comprador: login → búsqueda → carrito → checkout → mis pedidos.
3. Flujo vendedor: panel → pedidos recibidos → cambio de estado.
4. Admin: acceso a `/admin/` con CSS (WhiteNoise activo).
5. Resultados de usabilidad presentados: 82,1% de éxito, 4,1/5 de satisfacción.

**Feedback del stakeholder:**
- Positivo: fluidez del flujo comprador, claridad del panel vendedor tras los ajustes.
- Observación: agregar HTTPS en Sprint 4 antes de cualquier uso con usuarios reales.
- Observación: la sección "Pago simulado" debe ser más visible en el flujo de checkout.

![Demo Sprint Review — panel vendedor demo y admin en producción](evidence/sprint3/vendedor-perfil.png)
*Demo de la Sprint Review: Vendedor Demo autenticado en el frontend — flujo vendedor presentado al stakeholder.*

![Demo Sprint Review — Django Admin con modelos del sistema](evidence/sprint3/admin-panel.png)
*Admin panel demostrado durante la Review — CSS cargado, modelos accesibles.*

---

## 4. Sprint Retrospectiva

| Campo | Detalle |
|---|---|
| **Fecha** | 20 de mayo de 2026 (tras la Review) |
| **Duración** | 30 minutos |
| **Asistentes** | Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham |
| **Modalidad** | Presencial |

**¿Qué salió bien?**
- La usabilidad con usuarios reales fue la actividad más valiosa del sprint: los hallazgos fueron accionables y mejoraron el producto en días.
- El despliegue en VM fue más rápido de lo esperado gracias a los Dockerfiles bien configurados.
- El equipo cumplió el Sprint Goal completo sin deuda técnica nueva.

**¿Qué mejorar?**
- La coordinación de reclutamiento de participantes tardó más de lo esperado: empezar 1 semana antes en Sprint 4.
- Los ajustes de UI (F-01..F-04) se hicieron en paralelo a la usabilidad; en Sprint 4 hacerlos después de validar todos los hallazgos para no invalidar sesiones.

**Acciones para Sprint 4:**
1. Reclutar participantes de usabilidad con 2 semanas de anticipación.
2. Integrar pasarela de pago real (Wompi) como primera historia de Sprint 4.
3. Configurar HTTPS con Nginx + Certbot en la VM.

> 📸 [Captura: tablero de retrospectiva con notas del equipo]

---

*Evidencias de ceremonias Sprint 3 — Producto Final.*
*Equipo: Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham.*
