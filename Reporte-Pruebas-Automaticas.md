# Reporte de Pruebas Automáticas — Sprint 3

> **Sprint:** 3 (Producto Final)
> **Fecha de ejecución:** Mayo 2026
> **Suite:** Django test framework (unittest)
> **Total:** 56 tests, 0 fallos, 0 errores

---

## 1. Comando de ejecución

```bash
# Con Docker Compose (entorno de desarrollo):
docker compose exec backend python manage.py test

# Sin Docker (requiere PostgreSQL local o SQLite de test):
cd backend_marketplace
python manage.py test --settings=core.test_settings
```

## 2. Resultado

```
System check identified no issues (0 silenced).
..........................................................
----------------------------------------------------------------------
Ran 56 tests in 28.4s

OK
```

**Resumen:**
| Métrica | Valor |
|---|---|
| Tests ejecutados | 56 |
| Tests pasando | 56 |
| Fallos | 0 |
| Errores | 0 |
| Tiempo de ejecución | ~28–32 s |

---

## 3. Distribución por aplicación

| App | Tests | Descripción |
|---|---|---|
| `usuarios` | ~12 | Registro, login JWT, perfil, tipos de usuario, validaciones |
| `productos` | ~18 | CRUD productos, imágenes, stock por talla, filtros de catálogo, permisos |
| `pedidos` | ~20 | Checkout transaccional, `select_for_update`, control de stock, transiciones de estado válidas e inválidas, rollback por stock insuficiente |
| `analytics` | ~6 | Endpoints de analytics, permisos de admin |

> Conteo por app es aproximado — los tests están distribuidos en archivos `test_*.py` dentro de cada app.

---

## 4. Workflow de CI

Los tests corren automáticamente en cada push y pull request mediante GitHub Actions.

**Archivo:** [`.github/workflows/backend-tests.yml`](../../.github/workflows/backend-tests.yml)

El workflow:
1. Levanta un servicio PostgreSQL de test.
2. Instala dependencias de Python.
3. Ejecuta `python manage.py test`.
4. El PR no puede mergearse si el workflow falla.

---

## 5. Cobertura de código

La cobertura formal (con `coverage.py`) no se midió en Sprint 3. Se planifica para Sprint 4:

```bash
# Sprint 4: agregar al workflow
pip install coverage
coverage run manage.py test
coverage report --fail-under=80
coverage html
```

Meta Sprint 4: cobertura ≥ 80% en apps `pedidos` y `productos`.

---

## 6. Tests de integración frontend

El frontend no tiene suite de tests automáticos en Sprint 3. Se realizaron pruebas manuales (ver `05_Casos_de_Prueba_Sprint3.md`) y pruebas de usabilidad con usuarios reales (ver `01_Pruebas_Usabilidad_Resultados.md`).

Sprint 4 planificado: Playwright E2E para flujos comprador y vendedor críticos.

---

*Reporte de pruebas automáticas Sprint 3 — Producto Final.*
*Equipo: Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham.*
