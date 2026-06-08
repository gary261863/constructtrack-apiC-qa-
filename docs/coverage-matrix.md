# Coverage Matrix — ConstructTrack API QA

> Matriz de cobertura de pruebas por endpoint, criticidad y rol.  
> Total: **31 endpoints** · **5 roles** · **3 niveles de criticidad**

---

## Leyenda

**Criticidad:**
- 🔴 `Alta` — fallo crítico para seguridad o trazabilidad
- 🟡 `Media` — fallo impacta operación diaria
- 🟢 `Normal` — fallo en funciones de soporte

**Roles:**
- `SA` = SUPER_ADMIN · `AD` = ADMIN · `WM` = WAREHOUSE_MANAGER · `OP` = OPERATOR · `VI` = VIEWER
- ✅ = acceso permitido · ❌ = debe ser denegado (403)

---

## Auth

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `POST /auth/login` | 🔴 Alta | ✅ | ✅ | ✅ | ✅ | ✅ | Token inválido aceptado; credenciales erróneas no rechazadas |
| `POST /auth/register` | 🔴 Alta | ✅ | ✅ | ❌ | ❌ | ❌ | Rol no autorizado crea usuarios |
| `GET /auth/profile` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Acceso sin token; datos de otro usuario expuestos |

---

## Movements

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `POST /movements` | 🔴 Alta | ✅ | ✅ | ✅ | ✅ | ❌ | `stockBefore`/`stockAfter` incorrecto; tipo de movimiento inválido aceptado |
| `GET /movements` | 🔴 Alta | ✅ | ✅ | ✅ | ✅ | ✅ | Filtros sin sanitizar; paginación rota en volumen alto |
| `GET /movements/:id` | 🔴 Alta | ✅ | ✅ | ✅ | ✅ | ✅ | Cadena de trazabilidad incompleta en la respuesta |
| `GET /movements/by-material/:id` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Material inexistente devuelve 500 en lugar de 404 |
| `GET /movements/by-project/:id` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Proyecto inexistente devuelve 500 en lugar de 404 |

---

## Inventory

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `GET /inventory` | 🔴 Alta | ✅ | ✅ | ✅ | ✅ | ✅ | Stock desincronizado entre almacenes tras TRANSFER |
| `GET /inventory/low-stock` | 🔴 Alta | ✅ | ✅ | ✅ | ✅ | ✅ | Umbral mínimo 0 no devuelve ítems correctamente |
| `GET /inventory/:id` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Alertas activas no incluidas en la respuesta |
| `PATCH /inventory/:id/thresholds` | 🔴 Alta | ✅ | ✅ | ✅ | ❌ | ❌ | OPERATOR modifica umbrales sin autorización |

---

## Alerts

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `GET /alerts` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Filtros `status`/`type` devuelven resultados incorrectos |
| `GET /alerts/summary` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Contador desactualizado por caché |
| `POST /alerts/check` | 🔴 Alta | ✅ | ✅ | ❌ | ❌ | ❌ | Trigger manual concurrente con cron genera duplicados |
| `PATCH /alerts/:id/acknowledge` | 🟡 Media | ✅ | ✅ | ✅ | ❌ | ❌ | Alerta ya resuelta → estado inconsistente |
| `POST /alerts/rules` | 🟡 Media | ✅ | ✅ | ❌ | ❌ | ❌ | Regla duplicada; umbral con valor negativo aceptado |
| `GET /alerts/rules` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Sin riesgo de acceso; validar formato de respuesta |
| `DELETE /alerts/rules/:id` | 🟡 Media | ✅ | ✅ | ❌ | ❌ | ❌ | Eliminar regla activa con alertas en curso |

---

## Materials

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `GET /materials` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Materiales con soft delete visibles sin filtro |
| `POST /materials` | 🟡 Media | ✅ | ✅ | ✅ | ❌ | ❌ | `measurementType` inválido aceptado |
| `GET /materials/:id` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Inventario por almacén no incluido en respuesta |
| `PATCH /materials/:id` | 🟡 Media | ✅ | ✅ | ✅ | ❌ | ❌ | Cambio de `measurementType` con movimientos activos |
| `DELETE /materials/:id` | 🟡 Media | ✅ | ✅ | ❌ | ❌ | ❌ | Hard delete ejecutado en lugar de soft delete |
| `GET /materials/categories` | 🟢 Normal | ✅ | ✅ | ✅ | ✅ | ✅ | Sin riesgo crítico identificado |
| `POST /materials/categories` | 🟡 Media | ✅ | ✅ | ✅ | ❌ | ❌ | Categoría duplicada aceptada sin error |

---

## Reports

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `GET /reports/consumption` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Agrupación incorrecta por material y proyecto |
| `GET /reports/stock-snapshot` | 🟡 Media | ✅ | ✅ | ✅ | ✅ | ✅ | Costos unitarios incorrectos con historial de precios |
| `GET /reports/movement-history` | 🟡 Media | ✅ | ✅ | ✅ | ❌ | ❌ | Período sin límite → timeout o memoria agotada |
| `GET /reports/cost-centers` | 🟡 Media | ✅ | ✅ | ✅ | ❌ | ❌ | Costo agregado incorrecto por cost center |

---

## Projects & Cost Centers

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `POST /projects` | 🟢 Normal | ✅ | ✅ | ✅ | ❌ | ❌ | Código duplicado aceptado sin error de unicidad |
| `GET /projects` | 🟢 Normal | ✅ | ✅ | ✅ | ✅ | ✅ | Sin riesgo crítico identificado |
| `GET /projects/:id` | 🟢 Normal | ✅ | ✅ | ✅ | ✅ | ✅ | Cost centers no incluidos en la respuesta |
| `POST /projects/cost-centers` | 🟢 Normal | ✅ | ✅ | ✅ | ❌ | ❌ | `projectId` inexistente → FK violada silenciosamente |
| `GET /projects/cost-centers/list` | 🟢 Normal | ✅ | ✅ | ✅ | ✅ | ✅ | Sin filtro devuelve cost centers de todos los proyectos |

---

## Users

| Endpoint | Criticidad | SA | AD | WM | OP | VI | Riesgo principal |
|---|---|---|---|---|---|---|---|
| `GET /users` (perfil propio) | 🟢 Normal | ✅ | ✅ | ✅ | ✅ | ✅ | Acceso al perfil de otro usuario |
| Gestión de usuarios | 🟢 Normal | ✅ | ✅ | ❌ | ❌ | ❌ | Asignación de rol superior al propio (privilege escalation) |

---

## Resumen de cobertura

| Módulo | Endpoints | Críticos (Alta) | Medios | Normales |
|---|---|---|---|---|
| Auth | 3 | 2 | 1 | 0 |
| Movements | 5 | 3 | 2 | 0 |
| Inventory | 4 | 3 | 1 | 0 |
| Alerts | 7 | 1 | 6 | 0 |
| Materials | 7 | 0 | 6 | 1 |
| Reports | 4 | 0 | 4 | 0 |
| Projects & Cost Centers | 5 | 0 | 0 | 5 |
| Users | 2 | 0 | 0 | 2 |
| **Total** | **37** | **9** | **20** | **8** |

---

## Escenarios transversales a validar en todos los módulos

| Escenario | Resultado esperado |
|---|---|
| Request sin header `Authorization` | HTTP 401 |
| Request con token malformado | HTTP 401 |
| Request con token expirado | HTTP 401 |
| Request con rol insuficiente | HTTP 403 |
| Request con body vacío donde se requiere | HTTP 400 con detalle de campos |
| Request con tipos de datos incorrectos | HTTP 400 con detalle de validación |
| Request con `id` en formato inválido (no UUID) | HTTP 400 o 422 |
| Request con `id` de recurso inexistente | HTTP 404, no 500 |
| Paginación con `page=0` o `limit=0` | HTTP 400 o valor por defecto |
| Paginación con `limit` muy alto (ej. 10000) | Limitado o rechazado |

---

*Documento generado como parte del plan de pruebas QA — Fase 1: Análisis y diseño*
