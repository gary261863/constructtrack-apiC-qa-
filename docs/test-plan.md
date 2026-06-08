# Test Plan — ConstructTrack API QA

> Plan de pruebas funcionales y técnicas para la API de gestión de inventario de construcción.  
> Versión: 1.0 · Fase: 1 — Análisis y diseño  
> Sistema: ConstructTrack API · Stack: NestJS 10 · PostgreSQL 16 · Prisma 5 · Docker

---

## 1. Alcance

### 1.1 En alcance

- Pruebas funcionales de todos los endpoints REST documentados (37 endpoints)
- Validación de control de acceso por rol (5 niveles: SUPER_ADMIN → VIEWER)
- Pruebas de trazabilidad de movimientos de inventario
- Validación del sistema de alertas automáticas (cron job + trigger manual)
- Pruebas de integridad referencial entre módulos
- Pruebas de seguridad básica: JWT, escalada de privilegios, validación de DTOs
- Automatización de casos críticos con Jest + Supertest
- Pruebas de regresión antes de cada despliegue productivo

### 1.2 Fuera de alcance (versión 1.0)

- Pruebas de rendimiento bajo carga masiva (> 1000 usuarios concurrentes)
- Pruebas de UI (no existe frontend en este proyecto)
- Pruebas de base de datos directa (acceso vía ORM únicamente)
- Pruebas de infraestructura cloud o Kubernetes

---

## 2. Objetivos

| Objetivo | Métrica de éxito |
|---|---|
| Validar que cada endpoint responde correctamente según el rol autenticado | 0 bypasses de autorización |
| Verificar integridad de la cadena de trazabilidad en Movements | `stockBefore`/`stockAfter` correctos en 100% de los movimientos |
| Validar que el sistema de alertas no genera duplicados | 0 alertas duplicadas en ejecución concurrente |
| Detectar errores de validación de DTOs | 100% de inputs inválidos rechazan con HTTP 400 |
| Asegurar que los reportes devuelven datos correctamente agregados | Resultados verificados contra BD directamente |

---

## 3. Entorno de pruebas

### 3.1 Configuración local

```bash
# 1. Clonar el repositorio del sistema
git clone <repo>
cd constructtrack-api

# 2. Configurar variables de entorno
cp .env.example .env

# 3. Levantar base de datos
docker-compose up postgres -d

# 4. Ejecutar migraciones y seed
npm run prisma:migrate
npm run prisma:seed

# 5. Iniciar API
npm run start:dev

# 6. Verificar Swagger
open http://localhost:3000/api/docs
```

### 3.2 Variables de entorno requeridas

```env
DATABASE_URL=postgresql://user:pass@localhost:5432/constructtrack_db
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=7d
ALERT_CHECK_INTERVAL_MINUTES=30
```

### 3.3 Credenciales de prueba (post-seed)

| Rol | Email | Password | Nivel |
|---|---|---|---|
| SUPER_ADMIN | admin@constructtrack.com | Admin123! | 5 |
| WAREHOUSE_MANAGER | manager@constructtrack.com | Manager123! | 3 |
| OPERATOR | operator@constructtrack.com | Operator123! | 2 |
| ADMIN | *(crear manualmente)* | — | 4 |
| VIEWER | *(crear manualmente)* | — | 1 |

> **Nota:** Para los roles ADMIN y VIEWER no hay credenciales en el seed. Deben crearse vía `POST /auth/register` autenticado como SUPER_ADMIN antes de iniciar las pruebas.

### 3.4 Herramientas

| Herramienta | Uso |
|---|---|
| Postman / Bruno | Pruebas manuales y exploración de endpoints |
| Jest + Supertest | Tests automatizados de integración |
| Newman | Ejecución de colección Postman en CI |
| GitHub Actions | Pipeline de CI/CD para ejecución automática |
| pgAdmin (`localhost:5050`) | Verificación directa de estado de BD |
| Docker Compose | Entorno reproducible de pruebas |

---

## 4. Estrategia de pruebas

### 4.1 Niveles de prueba

```
Nivel 1 — Autenticación y autorización
  └── Validar JWT y jerarquía de roles antes que cualquier funcionalidad

Nivel 2 — CRUD básico por módulo
  └── Operaciones create/read/update/delete con datos válidos

Nivel 3 — Validación de negocio
  └── Reglas de negocio: tipos de medición, umbrales, trazabilidad

Nivel 4 — Integración entre módulos
  └── Movimiento → Inventory → Alerts → Reports

Nivel 5 — Casos negativos y de borde
  └── Inputs inválidos, recursos inexistentes, condiciones extremas
```

### 4.2 Prioridad de ejecución

| Prioridad | Módulo | Justificación |
|---|---|---|
| P1 | Auth | Sin auth validada, el resto de las pruebas no es confiable |
| P2 | Movements | Núcleo de trazabilidad; todos los demás módulos dependen de él |
| P3 | Inventory | Estado del stock es la fuente de verdad del sistema |
| P4 | Alerts | Depende de Inventory; validar cron y deduplicación |
| P5 | Materials | Prerequisito para Movements |
| P6 | Reports | Depende de Movements y Cost Centers |
| P7 | Projects & Cost Centers | Soporte a Movements y Reports |
| P8 | Users | Gestión administrativa |

### 4.3 Tipos de prueba por módulo

| Módulo | Funcional | Autorización | Borde | Integración | Automatizado |
|---|---|---|---|---|---|
| Auth | ✅ | ✅ | ✅ | — | ✅ Fase 3 |
| Movements | ✅ | ✅ | ✅ | ✅ | ✅ Fase 3 |
| Inventory | ✅ | ✅ | ✅ | ✅ | ✅ Fase 3 |
| Alerts | ✅ | ✅ | ✅ | ✅ | Fase 3 |
| Materials | ✅ | ✅ | ✅ | — | Fase 3 |
| Reports | ✅ | ✅ | ✅ | ✅ | Fase 3 |
| Projects & CC | ✅ | ✅ | ✅ | ✅ | Fase 3 |
| Users | ✅ | ✅ | — | — | Fase 3 |

---

## 5. Casos de prueba por módulo

Los casos de prueba detallados se documentan en archivos individuales por módulo:

| Archivo | Módulo | Estado |
|---|---|---|
| `test-cases/TC-AUTH.md` | Auth | 🔲 Pendiente |
| `test-cases/TC-MOVEMENTS.md` | Movements | 🔲 Pendiente |
| `test-cases/TC-INVENTORY.md` | Inventory | 🔲 Pendiente |
| `test-cases/TC-ALERTS.md` | Alerts | 🔲 Pendiente |
| `test-cases/TC-MATERIALS.md` | Materials | 🔲 Pendiente |
| `test-cases/TC-REPORTS.md` | Reports | 🔲 Pendiente |
| `test-cases/TC-PROJECTS.md` | Projects & Cost Centers | ✅ Completo (18 casos) |
| `test-cases/TC-USERS.md` | Users | 🔲 Pendiente |

---

## 6. Criterios de aceptación globales

### 6.1 Criterios de paso (PASS)

Un caso de prueba pasa si:
- El código HTTP de respuesta coincide con el esperado
- El body de respuesta contiene todos los campos requeridos con los tipos correctos
- Los datos devueltos corresponden al estado real de la BD (verificado con pgAdmin)
- El tiempo de respuesta es inferior a 2000ms en entorno local
- No se registran errores inesperados en los logs del servidor

### 6.2 Criterios de fallo (FAIL)

Un caso de prueba falla si:
- El código HTTP difiere del esperado (ej. 200 donde se espera 403)
- El body contiene campos faltantes o con tipos incorrectos
- La BD queda en estado inconsistente tras la operación
- Se produce un error 500 donde se esperaba 400 o 404
- El tiempo de respuesta supera los 5000ms

### 6.3 Criterios de bloqueo (BLOCKER)

Se suspenden las pruebas del módulo si:
- El entorno Docker no levanta correctamente
- Las migraciones de Prisma fallan
- El endpoint de login no responde (Auth es prerequisito de todo)
- La BD no persiste datos entre requests

---

## 7. Gestión de bugs

### 7.1 Clasificación de severidad

| Severidad | Criterio | Ejemplo |
|---|---|---|
| **Critical** | Sistema inutilizable o brecha de seguridad | Login acepta cualquier password |
| **High** | Funcionalidad core rota o datos incorrectos | `stockAfter` calculado mal en EXIT |
| **Medium** | Funcionalidad secundaria rota | Filtro de fecha ignorado en listados |
| **Low** | Problema menor, workaround disponible | Mensaje de error poco descriptivo |

### 7.2 Ciclo de vida del bug

```
Detectado → Documentado (BUG-XXX.md) → Asignado → En corrección → Verificado → Cerrado
                                                                         ↓
                                                               Rechazado → Reabierto
```

### 7.3 Plantilla de bug

Ver `bug-reports/BUG-TEMPLATE.md`

---

## 8. Riesgos identificados

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Cron job de alertas genera duplicados en trigger manual concurrente | Alta | Alto | Probar con lock de BD o flag de ejecución |
| `stockBefore`/`stockAfter` incorrecto en condiciones de concurrencia | Media | Crítico | Tests con requests paralelos en Movements |
| Cost center con `projectId` inexistente crea registro huérfano | Media | Alto | Verificar FK en schema de Prisma |
| `GET /reports/movement-history` sin límite de período causa timeout | Alta | Alto | Probar con rango de fechas de 1 año completo |
| Soft delete no aplicado en Materials → hard delete contamina historial | Media | Alto | Verificar con GET post-delete |
| Herencia de roles incorrecta permite acceso con rol de nivel menor | Baja | Crítico | Probar cada endpoint con cada rol explícitamente |

---

## 9. Fases del proyecto QA

| Fase | Descripción | Estado |
|---|---|---|
| **Fase 1** | Análisis y diseño del plan de pruebas | ✅ En curso |
| **Fase 2** | Pruebas funcionales manuales | 🔲 Pendiente |
| **Fase 3** | Automatización (Jest + Supertest + Newman) | 🔲 Pendiente |
| **Fase 4** | Seguridad y protección de datos | 🔲 Pendiente |
| **Fase 5** | Pruebas de regresión y estabilidad | 🔲 Pendiente |
| **Fase 6** | Gestión de bugs y reportes de calidad | 🔲 Continuo |

---

## 10. Referencias

- `docs/architecture-map.md` — Mapa de módulos y criticidad
- `docs/coverage-matrix.md` — Matriz de cobertura por endpoint y rol
- `test-cases/` — Casos de prueba detallados por módulo
- `bug-reports/` — Bugs documentados
- `automated-tests/` — Suite de pruebas automatizadas

---

*Documento generado como parte del plan de pruebas QA — Fase 1: Análisis y diseño*
