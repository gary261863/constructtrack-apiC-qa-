# TC-PROJECTS — Casos de Prueba: Projects & Cost Centers

> Módulo: Projects & Cost Centers  
> Criticidad: 🟢 Normal  
> Total de casos: **18** (8 positivos · 7 negativos · 3 de borde)  
> Endpoints cubiertos: `POST /projects` · `GET /projects` · `GET /projects/:id` · `POST /projects/cost-centers` · `GET /projects/cost-centers/list`

---

## Contexto del módulo

El módulo Projects es el soporte financiero de todo el sistema. Aunque su criticidad individual es Normal, tiene dependencias hacia abajo con alto impacto:

- Los **movimientos** (`StockMovement`) referencian `projectId` y `costCenterId`
- Los **reportes de costos** (`GET /reports/cost-centers`) agregan datos por cost center
- Un `projectId` inválido en un movimiento contamina toda la trazabilidad financiera

**Jerarquía de acceso:**

| Acción | SA | AD | WM | OP | VI |
|---|---|---|---|---|---|
| Crear proyecto | ✅ | ✅ | ✅ | ❌ | ❌ |
| Listar / leer proyectos | ✅ | ✅ | ✅ | ✅ | ✅ |
| Crear cost center | ✅ | ✅ | ✅ | ❌ | ❌ |
| Listar cost centers | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Orden de ejecución recomendado

```
PRJ-001 → PRJ-006 → PRJ-007 (requiere CC-001) → CC-001 → CC-005
→ negativos (PRJ-002, PRJ-003, CC-002, CC-003)
→ bordes (PRJ-009, PRJ-010, CC-007)
```

---

## PRJ-001 — Crear proyecto con datos válidos

**Tipo:** Positivo | **Criticidad:** Normal | **Rol:** WAREHOUSE_MANAGER

**Endpoint:** `POST /api/v1/projects`

**Request body:**
```json
{
  "name": "Obra Norte 2025",
  "code": "OBR-N-25",
  "description": "Construcción sede norte",
  "startDate": "2025-07-01"
}
```

**Pasos:**
1. Autenticar como WAREHOUSE_MANAGER → obtener JWT
2. `POST /api/v1/projects` con el body anterior
3. Guardar el `id` devuelto para casos posteriores

**Resultado esperado:**
- HTTP `201 Created`
- Body contiene: `id` (UUID), `name`, `code`, `status: "ACTIVE"`, `createdAt`
- Proyecto recuperable con `GET /api/v1/projects/:id`
- Registro visible en BD (verificar con pgAdmin)

**Notas:** Este caso es prerequisito de PRJ-004, PRJ-007, CC-001, CC-004, CC-005 y CC-007.

---

## PRJ-002 — Crear proyecto — rol OPERATOR denegado

**Tipo:** Negativo | **Criticidad:** Alta | **Rol:** OPERATOR

**Endpoint:** `POST /api/v1/projects`

**Request body:**
```json
{
  "name": "Obra Sur",
  "code": "OBR-S-25"
}
```

**Pasos:**
1. Autenticar como OPERATOR → obtener JWT
2. `POST /api/v1/projects` con el body anterior

**Resultado esperado:**
- HTTP `403 Forbidden`
- Mensaje de error claro (no expone detalles internos del sistema)
- Proyecto **NO** creado en BD

---

## PRJ-003 — Crear proyecto — rol VIEWER denegado

**Tipo:** Negativo | **Criticidad:** Alta | **Rol:** VIEWER

**Endpoint:** `POST /api/v1/projects`

**Request body:**
```json
{
  "name": "Obra Este",
  "code": "OBR-E-25"
}
```

**Pasos:**
1. Autenticar como VIEWER → obtener JWT
2. `POST /api/v1/projects` con el body anterior

**Resultado esperado:**
- HTTP `403 Forbidden`
- Proyecto **NO** creado en BD

---

## PRJ-004 — Crear proyecto con código duplicado

**Tipo:** Negativo | **Criticidad:** Alta | **Rol:** ADMIN  
**Dependencia:** PRJ-001 debe estar ejecutado (existe proyecto con `code: "OBR-N-25"`)

**Endpoint:** `POST /api/v1/projects`

**Request body:**
```json
{
  "name": "Proyecto Duplicado",
  "code": "OBR-N-25"
}
```

**Pasos:**
1. Confirmar que PRJ-001 existe en BD
2. Autenticar como ADMIN → obtener JWT
3. `POST /api/v1/projects` con el mismo `code`

**Resultado esperado:**
- HTTP `409 Conflict` o `400 Bad Request`
- Error de unicidad claramente indicado
- Primer proyecto (PRJ-001) intacto en BD sin modificaciones

**Riesgo si falla:** Dos proyectos con el mismo código hacen que los reportes de costos sean ambiguos e incorrectos.

---

## PRJ-005 — Crear proyecto sin campo obligatorio `name`

**Tipo:** Negativo | **Criticidad:** Normal | **Rol:** ADMIN

**Endpoint:** `POST /api/v1/projects`

**Request body:**
```json
{
  "code": "OBR-X-25"
}
```

**Pasos:**
1. Autenticar como ADMIN → obtener JWT
2. `POST /api/v1/projects` sin el campo `name`

**Resultado esperado:**
- HTTP `400 Bad Request`
- Error de validación de `class-validator` indicando campo faltante (`name should not be empty` o similar)
- Sin registro en BD

---

## PRJ-006 — Listar proyectos — todos los roles pueden leer

**Tipo:** Positivo | **Criticidad:** Normal | **Rol:** VIEWER

**Endpoint:** `GET /api/v1/projects`

**Pasos:**
1. Autenticar como VIEWER → obtener JWT
2. `GET /api/v1/projects`

**Resultado esperado:**
- HTTP `200 OK`
- Array de proyectos con paginación (`page`, `limit`, `total`)
- Solo proyectos activos o filtrados según query params
- No incluye proyectos de otros tenants (si aplica)

---

## PRJ-007 — Obtener proyecto con cost centers incluidos

**Tipo:** Positivo | **Criticidad:** Alta | **Rol:** OPERATOR  
**Dependencia:** PRJ-001 y CC-001 deben estar ejecutados

**Endpoint:** `GET /api/v1/projects/:id`

**Pasos:**
1. Confirmar que PRJ-001 tiene al menos un cost center asociado (CC-001)
2. Autenticar como OPERATOR → obtener JWT
3. `GET /api/v1/projects/<id de PRJ-001>`

**Resultado esperado:**
- HTTP `200 OK`
- Body incluye array `costCenters` con: `id`, `name`, `code`
- No incluye cost centers de otros proyectos
- Datos de proyecto (`name`, `code`, `status`) correctos

---

## PRJ-008 — Obtener proyecto inexistente

**Tipo:** Negativo | **Criticidad:** Normal | **Rol:** ADMIN

**Endpoint:** `GET /api/v1/projects/:id`

**Pasos:**
1. Autenticar como ADMIN → obtener JWT
2. `GET /api/v1/projects/00000000-0000-0000-0000-000000000000`

**Resultado esperado:**
- HTTP `404 Not Found`
- **No** HTTP `500`
- Mensaje descriptivo (ej. `"Project not found"`)

---

## PRJ-009 — Listar proyectos con BD vacía

**Tipo:** Borde | **Criticidad:** Normal | **Rol:** ADMIN

**Endpoint:** `GET /api/v1/projects`

**Pasos:**
1. Usar entorno limpio o eliminar todos los proyectos de BD
2. Autenticar como ADMIN → obtener JWT
3. `GET /api/v1/projects`

**Resultado esperado:**
- HTTP `200 OK`
- Array vacío `[]`
- Paginación con `total: 0`
- **No** HTTP `404` ni `500`

---

## PRJ-010 — Proyecto referenciado en movimientos — integridad referencial

**Tipo:** Borde | **Criticidad:** Alta | **Rol:** ADMIN  
**Dependencia:** PRJ-001, CC-001 y un movimiento con `projectId` asociado

**Endpoint:** `GET /api/v1/projects/:id` + `GET /api/v1/movements/by-project/:id`

**Pasos:**
1. Crear un movimiento (`POST /movements`) con `projectId` del PRJ-001
2. Intentar modificar el proyecto (PATCH si existe)
3. Consultar `GET /movements/by-project/<id de PRJ-001>`
4. Verificar que el movimiento mantiene su `projectId` y datos correctos

**Resultado esperado:**
- Los movimientos históricos conservan `projectId` aunque el proyecto sea modificado
- `GET /movements/by-project/:id` devuelve los movimientos sin pérdida de datos
- Si existe DELETE de proyectos: debe ser rechazado con `409` si hay movimientos asociados

**Riesgo si falla:** Movimientos quedan huérfanos → reportes de costos con datos faltantes.

---

## CC-001 — Crear cost center con proyecto válido

**Tipo:** Positivo | **Criticidad:** Normal | **Rol:** WAREHOUSE_MANAGER  
**Dependencia:** PRJ-001 debe estar ejecutado

**Endpoint:** `POST /api/v1/projects/cost-centers`

**Request body:**
```json
{
  "name": "Centro Estructuras",
  "code": "CC-EST-01",
  "projectId": "<id de PRJ-001>"
}
```

**Pasos:**
1. Obtener el `id` del proyecto creado en PRJ-001
2. Autenticar como WAREHOUSE_MANAGER → obtener JWT
3. `POST /api/v1/projects/cost-centers` con el body anterior
4. Guardar el `id` del cost center para casos posteriores

**Resultado esperado:**
- HTTP `201 Created`
- Body contiene: `id`, `name`, `code`, `projectId`
- Cost center visible en `GET /api/v1/projects/<id de PRJ-001>` dentro del array `costCenters`

---

## CC-002 — Crear cost center — rol OPERATOR denegado

**Tipo:** Negativo | **Criticidad:** Alta | **Rol:** OPERATOR

**Endpoint:** `POST /api/v1/projects/cost-centers`

**Request body:**
```json
{
  "name": "CC Operativo",
  "code": "CC-OP-01",
  "projectId": "<id válido>"
}
```

**Pasos:**
1. Autenticar como OPERATOR → obtener JWT
2. `POST /api/v1/projects/cost-centers` con el body anterior

**Resultado esperado:**
- HTTP `403 Forbidden`
- Cost center **NO** creado en BD

---

## CC-003 — Crear cost center con `projectId` inexistente

**Tipo:** Negativo | **Criticidad:** Alta | **Rol:** ADMIN

**Endpoint:** `POST /api/v1/projects/cost-centers`

**Request body:**
```json
{
  "name": "CC Fantasma",
  "code": "CC-FF-01",
  "projectId": "00000000-0000-0000-0000-000000000000"
}
```

**Pasos:**
1. Autenticar como ADMIN → obtener JWT
2. `POST /api/v1/projects/cost-centers` con `projectId` que no existe en BD

**Resultado esperado:**
- HTTP `400 Bad Request` o `404 Not Found`
- Error de FK claramente indicado
- **Sin** registro en BD

**Riesgo si falla:** Cost center huérfano → `GET /reports/cost-centers` puede retornar datos incorrectos o lanzar error 500.

---

## CC-004 — Crear cost center con código duplicado en el mismo proyecto

**Tipo:** Negativo | **Criticidad:** Alta | **Rol:** ADMIN  
**Dependencia:** CC-001 debe estar ejecutado

**Endpoint:** `POST /api/v1/projects/cost-centers`

**Request body:**
```json
{
  "name": "CC Estructuras Duplicado",
  "code": "CC-EST-01",
  "projectId": "<mismo id que CC-001>"
}
```

**Pasos:**
1. Confirmar que CC-001 existe con `code: "CC-EST-01"` en el proyecto
2. Autenticar como ADMIN → obtener JWT
3. `POST /api/v1/projects/cost-centers` con el mismo `code` y `projectId`

**Resultado esperado:**
- HTTP `409 Conflict` o `400 Bad Request`
- Error de unicidad claramente indicado
- Primer CC (CC-001) intacto sin modificaciones

**Nota:** El mismo código en proyectos diferentes debería ser permitido. Validar que la unicidad es por `(code, projectId)` y no solo por `code`.

---

## CC-005 — Listar cost centers filtrados por proyecto

**Tipo:** Positivo | **Criticidad:** Alta | **Rol:** VIEWER  
**Dependencia:** Dos proyectos distintos con cost centers creados

**Endpoint:** `GET /api/v1/projects/cost-centers/list?projectId=<id>`

**Pasos:**
1. Crear un segundo proyecto (ej. `code: "OBR-S-25"`) con su propio cost center
2. Autenticar como VIEWER → obtener JWT
3. `GET /api/v1/projects/cost-centers/list?projectId=<id de PRJ-001>`
4. Verificar que solo devuelve cost centers del proyecto solicitado

**Resultado esperado:**
- HTTP `200 OK`
- Array contiene **solo** los cost centers del `projectId` solicitado
- **No** incluye cost centers del segundo proyecto
- `total` refleja solo los del proyecto filtrado

**Riesgo si falla:** Un operador de una obra accede a los centros de costo de otra obra → fuga de información financiera.

---

## CC-006 — Listar cost centers sin filtro — devuelve todos

**Tipo:** Positivo | **Criticidad:** Normal | **Rol:** ADMIN

**Endpoint:** `GET /api/v1/projects/cost-centers/list`

**Pasos:**
1. Confirmar que existen cost centers en al menos 2 proyectos distintos
2. Autenticar como ADMIN → obtener JWT
3. `GET /api/v1/projects/cost-centers/list` sin query params

**Resultado esperado:**
- HTTP `200 OK`
- Array con todos los cost centers de todos los proyectos
- Paginación correcta con `total`, `page`, `limit`

---

## CC-007 — Cost center usado en movimiento — integridad en reportes

**Tipo:** Borde | **Criticidad:** Alta | **Rol:** ADMIN  
**Dependencia:** CC-001 y un movimiento con `costCenterId` asociado

**Endpoint:** `GET /api/v1/reports/cost-centers`

**Pasos:**
1. Crear movimiento con `costCenterId` = id de CC-001 y `quantity: 10`, `unitCost: 500`
2. Autenticar como ADMIN → obtener JWT
3. `GET /api/v1/reports/cost-centers?dateFrom=<inicio>&dateTo=<fin>`
4. Verificar que el costo aparece correctamente agregado bajo CC-001

**Resultado esperado:**
- CC-001 aparece en el reporte con costo total correcto (`10 × 500 = 5000`)
- El costo **no** aparece duplicado
- El costo **no** aparece en otro cost center
- Si se agregan múltiples movimientos: el total es la suma correcta de todos

**Riesgo si falla:** Reportes financieros con datos incorrectos → decisiones de compra o presupuesto equivocadas.

---

## CC-008 — Crear cost center sin campo `name`

**Tipo:** Negativo | **Criticidad:** Normal | **Rol:** ADMIN

**Endpoint:** `POST /api/v1/projects/cost-centers`

**Request body:**
```json
{
  "code": "CC-SIN-NOMBRE",
  "projectId": "<id válido>"
}
```

**Pasos:**
1. Autenticar como ADMIN → obtener JWT
2. `POST /api/v1/projects/cost-centers` sin el campo `name`

**Resultado esperado:**
- HTTP `400 Bad Request`
- Error de validación de `class-validator` indicando campo faltante
- Sin registro en BD

---

## Resumen de casos

| ID | Tipo | Criticidad | Endpoint | Rol | Estado |
|---|---|---|---|---|---|
| PRJ-001 | Positivo | Normal | POST /projects | WM | 🔲 |
| PRJ-002 | Negativo | Alta | POST /projects | OP | 🔲 |
| PRJ-003 | Negativo | Alta | POST /projects | VI | 🔲 |
| PRJ-004 | Negativo | Alta | POST /projects | AD | 🔲 |
| PRJ-005 | Negativo | Normal | POST /projects | AD | 🔲 |
| PRJ-006 | Positivo | Normal | GET /projects | VI | 🔲 |
| PRJ-007 | Positivo | Alta | GET /projects/:id | OP | 🔲 |
| PRJ-008 | Negativo | Normal | GET /projects/:id | AD | 🔲 |
| PRJ-009 | Borde | Normal | GET /projects | AD | 🔲 |
| PRJ-010 | Borde | Alta | GET + Movements | AD | 🔲 |
| CC-001 | Positivo | Normal | POST /cost-centers | WM | 🔲 |
| CC-002 | Negativo | Alta | POST /cost-centers | OP | 🔲 |
| CC-003 | Negativo | Alta | POST /cost-centers | AD | 🔲 |
| CC-004 | Negativo | Alta | POST /cost-centers | AD | 🔲 |
| CC-005 | Positivo | Alta | GET /cost-centers/list | VI | 🔲 |
| CC-006 | Positivo | Normal | GET /cost-centers/list | AD | 🔲 |
| CC-007 | Borde | Alta | GET /reports/cost-centers | AD | 🔲 |
| CC-008 | Negativo | Normal | POST /cost-centers | AD | 🔲 |

---

*Documento generado como parte del plan de pruebas QA — Fase 1: Análisis y diseño*
