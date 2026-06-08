# Architecture Map — ConstructTrack API QA

> Mapa de módulos del sistema y su clasificación por criticidad de prueba.  
> Sistema: REST API de gestión de inventario de construcción  
> Stack: NestJS 10 · PostgreSQL 16 · Prisma 5 · Docker · JWT

---

## Clasificación de criticidad

| Nivel | Criterio |
|---|---|
| 🔴 **Alta** | Un fallo rompe la trazabilidad de inventario, compromete la seguridad o hace el sistema inutilizable |
| 🟡 **Media** | Un fallo impacta la operación diaria, los reportes o las alertas automáticas |
| 🟢 **Normal** | Un fallo afecta funciones de soporte administrativo sin impacto inmediato en inventario |

---

## Módulos — Criticidad Alta

### Auth
**Endpoints:** `POST /auth/login` · `POST /auth/register` · `GET /auth/profile`

**Por qué es crítico:** Toda la seguridad del sistema depende de este módulo. Un fallo en la validación de JWT o en la jerarquía de roles expone endpoints protegidos a usuarios no autorizados.

**Riesgos identificados:**
- Token expirado o manipulado aceptado como válido
- Registro de usuarios accesible a roles no autorizados (OPERATOR, VIEWER)
- Información sensible expuesta en mensajes de error de autenticación
- Herencia numérica de roles (`SUPER_ADMIN=5 > ADMIN=4 > ... > VIEWER=1`) no respetada

---

### Movements ⚠️ Núcleo de trazabilidad
**Endpoints:** `POST /movements` · `GET /movements` · `GET /movements/:id` · `GET /movements/by-material/:id` · `GET /movements/by-project/:id`

**Por qué es crítico:** Es el corazón del sistema. Cada movimiento debe registrar un snapshot inmutable de `stockBefore` y `stockAfter`. Un error aquí contamina todo el historial de trazabilidad.

**Tipos de movimiento:** `ENTRY` · `EXIT` · `TRANSFER` · `ADJUSTMENT` · `RETURN`

**Riesgos identificados:**
- `stockBefore`/`stockAfter` calculado incorrectamente en condiciones de concurrencia
- `TRANSFER` entre almacenes actualiza solo el origen pero no el destino
- Movimiento creado con `materialId` o `warehouseId` inexistente sin validación
- Filtros de fecha (`dateFrom`/`dateTo`) sin sanitizar permiten inyección
- `destinationWarehouseId` no requerido en `TRANSFER` — puede quedar nulo

**Captura de trazabilidad requerida por movimiento:**

```
quién:    requestedById + approvedById
qué:      materialId + quantity + unit
dónde:    warehouseId + destinationWarehouseId (en TRANSFER)
por qué:  projectId + costCenterId + referenceDoc + notes
snapshot: stockBefore + stockAfter (inmutable)
```

---

### Inventory
**Endpoints:** `GET /inventory` · `GET /inventory/low-stock` · `GET /inventory/:id` · `PATCH /inventory/:id/thresholds`

**Por qué es crítico:** Refleja el estado real del stock. Un desajuste entre el inventario y los movimientos hace que las alertas se disparen incorrectamente o no se disparen cuando deberían.

**Riesgos identificados:**
- Stock desincronizado tras un `TRANSFER` entre almacenes
- `PATCH /thresholds` accesible por OPERATOR o VIEWER (solo debe permitirse a WAREHOUSE_MANAGER o superior)
- `GET /inventory/low-stock` no devuelve ítems cuando el umbral mínimo es 0
- Alertas activas no incluidas en `GET /inventory/:id`

---

## Módulos — Criticidad Media

### Alerts
**Endpoints:** `GET /alerts` · `GET /alerts/summary` · `POST /alerts/check` · `PATCH /alerts/:id/acknowledge` · `GET /alerts/rules` · `POST /alerts/rules` · `DELETE /alerts/rules/:id`

**Comportamiento clave:** Cron job `@Cron(EVERY_30_MINUTES)` que:
1. Carga todos los registros de inventario con sus reglas
2. Compara stock actual contra umbrales
3. Crea alertas `LOW_STOCK` / `OUT_OF_STOCK` si se cruza el umbral (evitando duplicados)
4. Auto-resuelve alertas cuando el stock se recupera

**Riesgos identificados:**
- Trigger manual (`POST /alerts/check`) concurrente con el cron genera alertas duplicadas
- Alerta no se auto-resuelve cuando el stock se recupera por encima del umbral
- `DELETE /alerts/rules/:id` elimina una regla con alertas activas asociadas
- Contador del resumen (`GET /alerts/summary`) desactualizado por caché

---

### Materials
**Endpoints:** `GET /materials` · `POST /materials` · `GET /materials/:id` · `PATCH /materials/:id` · `DELETE /materials/:id` · `GET /materials/categories` · `POST /materials/categories`

**Tipos de medición:**

| Tipo | Unidades | Uso típico |
|---|---|---|
| `WEIGHT` | kg, ton, lb | Cemento, acero |
| `VOLUME` | m³, L | Arena, grava, líquidos |
| `COUNT` | unidades, cajas | Varillas (con `unitWeight`/`unitVolume` opcional) |

**Riesgos identificados:**
- `POST /materials` acepta `measurementType` inválido sin error de validación
- `DELETE` aplica hard delete en lugar de soft delete
- `PATCH` permite cambiar `measurementType` en un material con movimientos existentes
- Material eliminado (soft delete) visible en listados sin filtro

---

### Reports
**Endpoints:** `GET /reports/consumption` · `GET /reports/stock-snapshot` · `GET /reports/movement-history` · `GET /reports/cost-centers`

**Riesgos identificados:**
- Reporte de consumo agrupa incorrectamente por material o proyecto
- `GET /reports/movement-history` sin límite de período devuelve millones de registros → timeout
- Costos unitarios incorrectos en `stock-snapshot` cuando el material tiene historial de precios distintos
- `GET /reports/cost-centers` accesible por OPERATOR o VIEWER (debería restringirse a WAREHOUSE_MANAGER o superior)

---

## Módulos — Criticidad Normal

### Projects & Cost Centers
**Endpoints:** `POST /projects` · `GET /projects` · `GET /projects/:id` · `POST /projects/cost-centers` · `GET /projects/cost-centers/list`

**Riesgos identificados:**
- Código de proyecto duplicado aceptado sin error de unicidad
- Cost center creado con `projectId` inexistente (violación de FK silenciosa)
- `GET /cost-centers/list` sin filtro devuelve cost centers de todos los proyectos mezclados
- Eliminación de proyecto con movimientos asociados rompe la integridad referencial

---

### Users
**Endpoints:** `GET /auth/profile` (perfil propio) · gestión de usuarios (SUPER_ADMIN/ADMIN)

**Riesgos identificados:**
- Un usuario puede acceder al perfil de otro usuario con ID diferente
- Asignación de rol superior al propio (privilege escalation)
- Datos sensibles (hash de contraseña) expuestos en respuesta de perfil

---

## Componentes transversales

Estos componentes aplican a todos los módulos y deben validarse de forma cruzada:

| Componente | Validaciones requeridas |
|---|---|
| `JwtAuthGuard` | Token ausente → 401; token inválido → 401; token expirado → 401 |
| `RolesGuard` | Rol insuficiente → 403; comparación numérica correcta |
| Interceptor de respuesta unificada | Todas las respuestas en formato estándar `{data, meta, status}` |
| Paginación global | `page`, `limit`, `total` presentes en listados; valores extremos manejados |
| `class-validator` DTOs | Campos faltantes → 400; tipos incorrectos → 400; valores fuera de rango → 400 |
| Filtros de query | Parámetros desconocidos ignorados o rechazados, no filtran incorrectamente |

---

## Jerarquía de roles

```
SUPER_ADMIN  (5)  →  acceso total
ADMIN        (4)  →  gestión de usuarios y configuración
WAREHOUSE_MANAGER (3) → gestión de inventario y almacenes
OPERATOR     (2)  →  registro de movimientos
VIEWER       (1)  →  solo lectura
```

Los guards usan comparación numérica: un rol con nivel ≥ al requerido obtiene acceso.  
**Riesgo:** Si la comparación usa `>=` en lugar de `>` de forma incorrecta, roles adyacentes pueden ganar acceso no autorizado.

---

*Documento generado como parte del plan de pruebas QA — Fase 1: Análisis y diseño*
