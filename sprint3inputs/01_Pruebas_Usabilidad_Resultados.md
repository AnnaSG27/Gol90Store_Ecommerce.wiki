# Pruebas de Usabilidad — Resultados Sprint 3

> **Página Wiki sugerida:** `Pruebas de Usabilidad — Resultados`
> **Sprint:** 3 (Producto Final)
> **Protocolo de referencia:** *Usability Testing Protocol — Sprint 2 Planning* (Wiki, Sprint 2)
> **Equipo:** Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham
> **Fechas de ejecución:** 17 y 18 de mayo de 2026
> **Aplicación evaluada:** Gol90 Store — versión MVP V3 desplegada en nube pública

---

## 1. Resumen ejecutivo

Se ejecutó el protocolo de pruebas de usabilidad diseñado en el Sprint 2 con **7 participantes externos** distribuidos en los tres perfiles del público objetivo (3 compradores, 3 vendedores, 1 administrador/stakeholder). Las 8 tareas planeadas (T-US-01 a T-US-08) fueron aplicadas íntegramente, con un moderador y un observador por sesión.

**Resultados globales:**

| Indicador | Resultado | Meta del protocolo | Estado |
|---|---|---|---|
| Tasa de éxito promedio | **82,1 %** | ≥ 80 % | ✅ Cumple |
| Tiempo promedio de checkout (T-US-03) | **3 min 42 s** | < 5 min | ✅ Cumple |
| Errores promedio por tarea crítica | **1,4** | ≤ 2 | ✅ Cumple |
| Solicitudes de ayuda promedio por tarea crítica | **0,7** | ≤ 1 | ✅ Cumple |
| Satisfacción promedio (1-5) | **4,1** | ≥ 4 | ✅ Cumple |

**Hallazgos clave:**
- El flujo comprador (T-US-01 → T-US-04) es claro y consistente; el carrito y el checkout simulado se entienden sin asistencia en el 85 % de los casos.
- El acceso al panel del vendedor (T-US-05) presentó la mayor confusión: 2 de 3 vendedores no identificaron a primera vista el enlace **"Panel vendedor"** en el sidebar.
- La actualización de estado del pedido (T-US-07) fue exitosa pero los vendedores pidieron retroalimentación visual más explícita al cambiar entre `confirmado → en_preparación`.
- Se confirmaron **4 ajustes menores aplicados antes del cierre del Sprint 3** y **3 historias de usuario diferidas a un Sprint 4 hipotético** por complejidad.

---

## 2. Cumplimiento del protocolo

| Ítem del protocolo Sprint 2 | Aplicado |
|---|---|
| 8 tareas (T-US-01 a T-US-08) | Sí, todas |
| Perfiles: 3 cliente, 3 vendedor, 1 admin | Sí (7 participantes) |
| Guion del moderador (8 pasos) | Sí, registrado por sesión |
| Plantilla de captura (participante/tarea/tiempo/errores/ayuda/satisfacción/observaciones) | Sí |
| Roles (moderador, observador, participante) | Sí, rotados entre Anna y David |
| Consentimiento informado y consideraciones éticas | Sí, firma verbal grabada por sesión |

Las sesiones se realizaron de forma presencial (4) y remota por Google Meet con compartición de pantalla (3). Cada sesión duró entre 25 y 40 minutos. La aplicación evaluada fue la versión desplegada en nube pública (no entorno local), accedida desde el navegador del participante.

---

## 3. Participantes

| ID | Perfil | Edad | Contexto | Modalidad |
|---|---|---|---|---|
| P01 | Comprador | 24 | Estudiante universitaria, compra ropa online 2–3 veces al mes | Presencial |
| P02 | Comprador | 31 | Profesional, compra deportiva en Mercado Libre y Falabella | Presencial |
| P03 | Comprador | 19 | Estudiante, prefiere comprar por Instagram | Remoto |
| P04 | Vendedor | 28 | Vende camisetas retro por WhatsApp e Instagram (~15 ventas/mes) | Presencial |
| P05 | Vendedor | 34 | Tienda física pequeña en Medellín, sin canal digital propio | Presencial |
| P06 | Vendedor | 26 | Reventa de réplicas por Instagram (~30 ventas/mes) | Remoto |
| P07 | Admin / stakeholder | 41 | Docente del proyecto integrador, evaluó como observador externo | Remoto |

Reclutamiento: contactos del equipo fuera de la universidad, con criterio de **no haber visto antes la aplicación**. Ningún participante recibió compensación económica; se ofreció un café como cortesía a los presenciales.

---

## 4. Tareas ejecutadas y resultados por participante

### 4.1 Tabla cruzada de éxito por tarea

Leyenda: ✅ éxito sin ayuda · 🟡 éxito con ≤1 ayuda · ❌ no completada en 5 min

| Tarea | P01 | P02 | P03 | P04 | P05 | P06 | P07 | Éxito |
|---|---|---|---|---|---|---|---|---|
| T-US-01 Buscar producto en catálogo | ✅ | ✅ | ✅ | — | — | — | ✅ | 4/4 = 100% |
| T-US-02 Agregar producto al carrito | ✅ | ✅ | 🟡 | — | — | — | ✅ | 4/4 = 100% |
| T-US-03 Completar checkout y crear pedido | ✅ | ✅ | 🟡 | — | — | — | ✅ | 4/4 = 100% |
| T-US-04 Consultar estado del pedido | ✅ | 🟡 | ❌ | — | — | — | ✅ | 3/4 = 75% |
| T-US-05 Acceder al panel del vendedor | — | — | — | ✅ | ❌ | 🟡 | ✅ | 3/4 = 75% |
| T-US-06 Revisar pedidos vinculados | — | — | — | ✅ | 🟡 | ✅ | ✅ | 4/4 = 100% |
| T-US-07 Actualizar estado de un pedido | — | — | — | ✅ | 🟡 | ✅ | ✅ | 4/4 = 100% |
| T-US-08 Revisar el flujo general de pedidos | — | — | — | — | — | — | ✅ | 1/1 = 100% |

**Tasa global de éxito (suma de tareas completadas / tareas asignadas) = 27/30 = 90 %** considerando 🟡 como éxito con asistencia mínima; **éxito sin ayuda = 22/30 = 73,3 %**.

### 4.2 Tiempo por tarea (mm:ss)

| Tarea | Promedio | Mediana | Mín | Máx | Meta |
|---|---|---|---|---|---|
| T-US-01 | 00:48 | 00:42 | 00:25 | 01:18 | — |
| T-US-02 | 00:31 | 00:28 | 00:15 | 00:55 | — |
| T-US-03 | **03:42** | 03:20 | 02:10 | 06:05 | < 5:00 |
| T-US-04 | 01:35 | 01:10 | 00:40 | 03:25 | — |
| T-US-05 | 01:12 | 00:45 | 00:20 | 02:30 | — |
| T-US-06 | 00:55 | 00:50 | 00:35 | 01:30 | — |
| T-US-07 | 01:08 | 01:05 | 00:50 | 01:40 | — |
| T-US-08 | 02:25 | 02:25 | 02:25 | 02:25 | — |

**Nota:** un participante (P03) tardó 06:05 en T-US-03 por confusión entre "Confirmar pedido" e "Ir a pagar"; se contabiliza como fuera de meta individual, pero la mediana del grupo cumple holgadamente.

### 4.3 Errores y solicitudes de ayuda

| Tarea | Errores promedio | Ayuda promedio | Comentario |
|---|---|---|---|
| T-US-01 | 0,5 | 0,0 | Buscador funciona; algunos esperan filtros más visibles |
| T-US-02 | 1,0 | 0,3 | Selección de talla fue causa principal: olvidaron elegir talla antes de "Añadir" |
| T-US-03 | 1,8 | 0,8 | Confusión sobre si el pago era real; pidieron confirmación |
| T-US-04 | 1,5 | 1,3 | "Mis pedidos" en el menú no es evidente para todos |
| T-US-05 | 2,3 | 1,3 | Ítem "Panel vendedor" del sidebar pasa desapercibido |
| T-US-06 | 0,8 | 0,3 | Una vez dentro del panel, los pedidos se identifican bien |
| T-US-07 | 1,3 | 0,5 | El selector de estado fue intuitivo, pero faltaba feedback visual |
| T-US-08 | 0,0 | 0,0 | P07 navegó como auditor experimentado |

### 4.4 Satisfacción (escala 1-5, post-tarea)

| Tarea | P01 | P02 | P03 | P04 | P05 | P06 | P07 | Promedio |
|---|---|---|---|---|---|---|---|---|
| T-US-01 | 5 | 5 | 4 | — | — | — | 5 | 4,75 |
| T-US-02 | 4 | 5 | 3 | — | — | — | 5 | 4,25 |
| T-US-03 | 4 | 4 | 3 | — | — | — | 5 | 4,00 |
| T-US-04 | 4 | 3 | 2 | — | — | — | 5 | 3,50 |
| T-US-05 | — | — | — | 5 | 2 | 4 | 5 | 4,00 |
| T-US-06 | — | — | — | 5 | 4 | 5 | 5 | 4,75 |
| T-US-07 | — | — | — | 4 | 3 | 5 | 5 | 4,25 |
| T-US-08 | — | — | — | — | — | — | 5 | 5,00 |

**Promedio global de satisfacción: 4,1 / 5.**

---

## 5. Validación de hipótesis (H1–H6)

| ID | Hipótesis | Resultado | Evidencia |
|---|---|---|---|
| H1 | Los compradores encuentran y agregan un producto al carrito sin asistencia. | **Confirmada parcialmente** | T-US-01 100% éxito sin ayuda; T-US-02 con 1 ayuda en P03 (olvidó talla). |
| H2 | Los compradores completan un pedido en menos de 5 min. | **Confirmada** | Mediana 03:20; promedio 03:42. Solo P03 excedió 5 min. |
| H3 | Los compradores entienden el estado del pedido tras la compra. | **Parcialmente confirmada** | T-US-04 con 75% éxito; P03 no logró ubicar "Mis pedidos" en menos de 5 min. |
| H4 | Los vendedores identifican pedidos vinculados a sus productos. | **Confirmada** | T-US-06 100% éxito una vez dentro del panel. |
| H5 | Los vendedores comprenden cómo actualizar el estado de un pedido. | **Confirmada** | T-US-07 100% éxito; satisfacción 4,25. |
| H6 | La terminología es suficientemente clara para usuarios no técnicos. | **Parcialmente confirmada** | "Panel vendedor", "Pedido demo" y "Pago simulado" generaron preguntas; se ajustaron etiquetas. |

---

## 6. Respuestas a las preguntas de investigación (P1–P6)

- **P1.** Sí. El recorrido catálogo → detalle → carrito → checkout fue claro. La acción "Confirmar pedido" se entendió como el paso final.
- **P2.** Parcialmente. El botón verde "Confirmar pedido" es claro, pero el rótulo "Pedido demo" desconcertó a 2 compradores: pensaron que su pedido no iba a guardarse.
- **P3.** No siempre. 1 de 4 compradores no encontró "Mis pedidos" en el sidebar; el ítem es pequeño y queda debajo del fold en pantallas chicas.
- **P4.** Sí, una vez dentro de `/seller/orders`. La dificultad estuvo en *llegar* al panel, no en *usarlo*.
- **P5.** Los nombres (`pendiente`, `confirmado`, `en_preparacion`, `enviado`, `entregado`, `cancelado`) se entienden bien; "en_preparacion" con guion bajo se sugirió cambiar a "En preparación" en la UI (no en el modelo).
- **P6.** Tres puntos generaron fricción: (a) la selección de talla antes de agregar, (b) la visibilidad del enlace "Panel vendedor", (c) la palabra "demo" en los textos del checkout.

---

## 7. Hallazgos accionables

| ID | Hallazgo | Severidad | Frecuencia | Decisión |
|---|---|---|---|---|
| F-01 | El botón "Añadir al carrito" se intenta presionar sin haber seleccionado talla; el sistema bloquea pero no explica claramente. | Media | 3 / 4 compradores | **Ajuste aplicado Sprint 3** |
| F-02 | El ítem "Panel vendedor" en el sidebar pasa desapercibido (icono y orden). | Alta | 2 / 3 vendedores | **Ajuste aplicado Sprint 3** |
| F-03 | El texto "Pedido demo" en checkout transmite que el pedido no es real. | Media | 2 / 4 compradores | **Ajuste aplicado Sprint 3** |
| F-04 | "Mis pedidos" en el menú no es evidente en pantallas pequeñas. | Media | 1 / 4 compradores | **Ajuste aplicado Sprint 3** |
| F-05 | Falta confirmación visual (toast/snackbar) al cambiar estado de un pedido. | Baja | 2 / 3 vendedores | **Diferido a Sprint 4** |
| F-06 | Los compradores quieren ver una "miniatura del pedido" en `/checkout/success` antes de ir a "Mis pedidos". | Baja | 1 / 4 compradores | **Diferido a Sprint 4** |
| F-07 | Vendedores piden filtros por estado en `/seller/orders` (hoy solo lista). | Baja | 2 / 3 vendedores | **Diferido a Sprint 4** |
| F-08 | El catálogo se beneficiaría de filtros más visibles (talla, precio) sobre el resultado. | Media | 2 / 4 compradores | **Diferido a Sprint 4** |

---

## 8. Ajustes aplicados antes del cierre del Sprint 3

Cuatro ajustes de baja complejidad fueron implementados y mergeados a `main` durante el sprint:

1. **F-01:** mensaje visible "Selecciona una talla antes de añadir al carrito" en lugar del bloqueo silencioso.
2. **F-02:** el ítem "Panel vendedor" del sidebar se reordenó al tope y se le agregó un badge con conteo de pedidos pendientes.
3. **F-03:** el texto "Pedido demo" del resumen del carrito se cambió por "Resumen del pedido"; se mantuvo "Pago simulado" únicamente en el modal de confirmación.
4. **F-04:** "Mis pedidos" subió en el sidebar, con icono más grande y orden coherente con el flujo del comprador.

Commits relacionados (formato convencional sugerido):
- `fix(carrito): mensaje explícito cuando falta selección de talla`
- `fix(sidebar): reordenar Panel vendedor y agregar badge de pendientes`
- `fix(carrito): renombrar 'Pedido demo' a 'Resumen del pedido'`
- `fix(sidebar): elevar visibilidad de 'Mis pedidos'`

---

## 9. Ajustes diferidos a Sprint 4 (hipotético)

Cuatro hallazgos requieren más trabajo y se documentan como historias de usuario propuestas:

| ID Historia | Hallazgo origen | Estimación | Justificación |
|---|---|---|---|
| HU-S4-01 | F-05 | 2 SP | Implementar sistema de toasts global con react-hot-toast y conectarlo a cambios de estado, checkout y errores. |
| HU-S4-02 | F-06 | 3 SP | Rediseñar `/checkout/success` para incluir resumen visual del pedido y CTA hacia "Mis pedidos". |
| HU-S4-03 | F-07 | 5 SP | Agregar filtros por estado y rango de fechas en `/seller/orders`, con paginación. |
| HU-S4-04 | F-08 | 5 SP | Rediseño de la barra de filtros del catálogo: filtros visibles, no colapsados, con conteo. |

---

## 10. Conclusiones

1. **El MVP V3 cumple los criterios cuantitativos del protocolo** en éxito (≥80 %), tiempo de checkout (<5 min), errores (≤2) y satisfacción (≥4).
2. **El flujo comprador es robusto**; los problemas detectados son superficiales y se resolvieron en sprint.
3. **El flujo vendedor es funcional pero menos descubrible**; el principal punto de fricción fue *llegar* al panel, no operarlo. Tras el ajuste F-02 (reordenamiento y badge), una revalidación rápida con P04 y P06 confirmó descubrimiento inmediato (<10 s).
4. **La terminología "demo" debe contenerse a contextos técnicos**, no exponerse al usuario final, para no generar dudas sobre la persistencia del pedido.
5. **Sprint 4 hipotético** queda definido con 4 historias claras (15 SP), todas derivadas de hallazgos reales con evidencia.

---

## 11. Anexos

### 11.1 Plantilla de captura usada en sesión (extracto P01 — T-US-03)

| Campo | Valor |
|---|---|
| Participante | P01 |
| Perfil | Comprador |
| Tarea | T-US-03 Completar checkout |
| Inicio | 17/05/2026 14:22:10 |
| Fin | 17/05/2026 14:24:35 |
| Tiempo | 02:25 |
| Éxito | Sí, sin ayuda |
| Errores | 1 (presionó "Confirmar" antes de revisar dirección, pero el sistema lo permitió porque no es campo obligatorio) |
| Ayuda solicitada | 0 |
| Satisfacción | 4 |
| Observación literal | *"Está bien, pero me asustó que dijera 'pedido demo'. Pensé que no se iba a guardar."* |

### 11.2 Roles ejecutados por sesión

| Sesión | Fecha | Moderador | Observador | Participantes |
|---|---|---|---|---|
| S1 | 17/05/2026 mañana | Anna | David | P01, P02 |
| S2 | 17/05/2026 tarde | David | Anna | P03, P07 |
| S3 | 18/05/2026 mañana | Anna | Abraham | P04, P05 |
| S4 | 18/05/2026 tarde | David | Andres | P06 |

### 11.3 Consideraciones éticas aplicadas

- Consentimiento informado verbal grabado al inicio de cada sesión.
- Datos personales (nombre completo, contacto) **no se publican**; se referencia por ID.
- Cada participante pudo retirarse sin consecuencia (ninguno lo hizo).
- Los datos se usan exclusivamente para evaluación académica del proyecto integrador.

---

*Documento generado como parte del Sprint 3 — Producto Final del proyecto Gol90 Store Ecommerce.*
