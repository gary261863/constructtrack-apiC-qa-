# constructtrack-api-qa

Suite completa de QA sobre **ConstructTrack API** — sistema REST de gestión de inventario de construcción construido con NestJS · PostgreSQL · Prisma · Docker.

Este repositorio documenta el proceso completo de aseguramiento de calidad: análisis de arquitectura, plan de pruebas, matriz de cobertura por rol, casos de prueba por módulo, automatización y gestión de bugs.

![Test Cases](https://img.shields.io/badge/casos%20de%20prueba-18%20Projects%20%7C%20más%20en%20progreso-blue)
![Endpoints](https://img.shields.io/badge/endpoints%20cubiertos-37-informational)
![Roles](https://img.shields.io/badge/roles%20validados-5-blueviolet)
![Phase](https://img.shields.io/badge/fase%20actual-1%20%E2%80%94%20Análisis%20y%20diseño-yellow)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Sistema bajo prueba

| Campo               | Detalle                                                                        |
| ------------------- | ------------------------------------------------------------------------------ |
| **API**             | ConstructTrack — gestión de inventario de materiales de construcción           |
| **Stack**           | NestJS 10 · PostgreSQL 16 · Prisma 5 · Docker Compose                          |
| **Auth**            | JWT + jerarquía de 5 roles (SUPER_ADMIN → VIEWER)                              |
| **Módulos**         | Auth · Materials · Movements · Inventory · Alerts · Reports · Projects · Users |
| **Docs originales** | `GET /api/docs` (Swagger UI)                                                   |

---

## Estado del proyecto QA

| Fase       | Descripción                           | Entregables                                                                   | Estado       |
| ---------- | ------------------------------------- | ----------------------------------------------------------------------------- | ------------ |
| **Fase 1** | Análisis y diseño del plan de pruebas | Mapa de arquitectura · Matriz de cobertura · Plan de pruebas · TCs por módulo | 🟡 En curso  |
| **Fase 2** | Pruebas funcionales manuales          | Ejecución de casos de prueba · reporte de resultados                          | 🔲 Pendiente |
| **Fase 3** | Automatización                        | Jest + Supertest · Postman/Newman · GitHub Actions CI                         | 🔲 Pendiente |
| **Fase 4** | Seguridad                             | Checklist de seguridad · pruebas de escalada de privilegios                   | 🔲 Pendiente |
| **Fase 5** | Regresión y estabilidad               | Suite de regresión · pruebas de carga básica                                  | 🔲 Pendiente |
| **Fase 6** | Bugs y reportes de calidad            | Dashboard de bugs · reportes semanales                                        | 🔲 Continuo  |

---

## Estructura del repositorio

```
constructtrack-api-qa/
│
├── docs/
│   ├── architecture-map.md        # Mapa de 8 módulos clasificados por criticidad
│   ├── coverage-matrix.md         # 37 endpoints × 5 roles × criticidad × riesgo
│   └── test-plan.md               # Plan completo: alcance, entorno, criterios, riesgos
│
├── test-cases/
│   ├── TC-PROJECTS.md             # ✅ 18 casos (positivos, negativos, borde)
│   ├── TC-AUTH.md                 # 🔲 Pendiente
│   ├── TC-MOVEMENTS.md            # 🔲 Pendiente
│   ├── TC-INVENTORY.md            # 🔲 Pendiente
│   ├── TC-ALERTS.md               # 🔲 Pendiente
│   ├── TC-MATERIALS.md            # 🔲 Pendiente
│   ├── TC-REPORTS.md              # 🔲 Pendiente
│   └── TC-USERS.md                # 🔲 Pendiente
│
├── automated-tests/
│   ├── jest/                      # Integration tests (Jest + Supertest)
│   ├── postman/                   # Colección E2E exportada
│   └── reports/                   # Reportes de ejecución HTML
│
├── bug-reports/
│   ├── BUG-TEMPLATE.md            # Plantilla estándar de reporte
│   └── BUG-001.md                 # (se añaden durante Fase 2)
│
├── security/
│   └── security-checklist.md      # Checklist de seguridad (Fase 4)
│
└── .github/
    └── workflows/
        └── qa-ci.yml              # Ejecución automática en PRs (Fase 3)
```

---

## Cobertura actual (Fase 1)

| Módulo                  | Endpoints | Criticidad | TCs documentados          |
| ----------------------- | --------- | ---------- | ------------------------- |
| Auth                    | 3         | 🔴 Alta    | 🔲 Pendiente              |
| Movements               | 5         | 🔴 Alta    | 🔲 Pendiente              |
| Inventory               | 4         | 🔴 Alta    | 🔲 Pendiente              |
| Alerts                  | 7         | 🟡 Media   | 🔲 Pendiente              |
| Materials               | 7         | 🟡 Media   | 🔲 Pendiente              |
| Reports                 | 4         | 🟡 Media   | 🔲 Pendiente              |
| Projects & Cost Centers | 5         | 🟢 Normal  | ✅ 18 casos               |
| Users                   | 2         | 🟢 Normal  | 🔲 Pendiente              |
| **Total**               | **37**    | —          | **18 casos documentados** |

---

## Herramientas QA

| Herramienta          | Uso                                   |
| -------------------- | ------------------------------------- |
| **Jest + Supertest** | Tests de integración automatizados    |
| **Postman / Newman** | Colección E2E + ejecución en CI       |
| **GitHub Actions**   | Pipeline automático en cada PR        |
| **Docker Compose**   | Entorno reproducible de pruebas       |
| **pgAdmin**          | Verificación directa del estado de BD |

---

## Hallazgos destacados (Fase 1 — análisis estático)

Riesgos identificados solo con análisis de arquitectura, antes de ejecutar una sola prueba:

- **Alertas duplicadas:** `POST /alerts/check` (trigger manual) puede ejecutarse concurrentemente con el cron job de 30 minutos sin mecanismo de lock, generando alertas duplicadas para el mismo ítem de inventario.
- **Stock inconsistente en TRANSFER:** Un movimiento de tipo `TRANSFER` actualiza el stock del almacén origen pero si falla a mitad de la transacción, el almacén destino puede no recibir el incremento correspondiente.
- **Cost center huérfano:** `POST /projects/cost-centers` no valida en el DTO que el `projectId` exista — si Prisma no tiene FK estricta, se puede crear un cost center sin proyecto asociado que rompe `GET /reports/cost-centers`.
- **Fuga de datos entre proyectos:** `GET /projects/cost-centers/list` sin el query param `projectId` devuelve cost centers de todos los proyectos, incluyendo los de otras obras.
- **Soft delete no garantizado:** El README indica soft delete para Materials, pero no hay constraint visible en la arquitectura que impida un hard delete accidental desde el ORM.

---

## Cómo ejecutar el entorno de pruebas

```bash
# 1. Clonar el sistema bajo prueba
git clone <repo-constructtrack>
cd constructtrack-api

# 2. Variables de entorno
cp .env.example .env

# 3. Levantar base de datos
docker-compose up postgres -d

# 4. Migraciones y seed
npm run prisma:migrate
npm run prisma:seed

# 5. Iniciar API
npm run start:dev

# 6. Verificar que levantó
curl http://localhost:3000/api/docs
```

### Credenciales de prueba (post-seed)

| Rol               | Email                       | Password     |
| ----------------- | --------------------------- | ------------ |
| SUPER_ADMIN       | admin@constructtrack.com    | Admin123!    |
| WAREHOUSE_MANAGER | manager@constructtrack.com  | Manager123!  |
| OPERATOR          | operator@constructtrack.com | Operator123! |

> Los roles ADMIN y VIEWER deben crearse manualmente via `POST /auth/register` autenticado como SUPER_ADMIN.

---

## Documentación de referencia

- [`docs/architecture-map.md`](docs/architecture-map.md) — Mapa de módulos y clasificación por criticidad
- [`docs/coverage-matrix.md`](docs/coverage-matrix.md) — Matriz completa de cobertura por endpoint y rol
- [`docs/test-plan.md`](docs/test-plan.md) — Plan de pruebas: alcance, estrategia, criterios y riesgos
- [`test-cases/TC-PROJECTS.md`](test-cases/TC-PROJECTS.md) — Casos de prueba: Projects & Cost Centers
- [`bug-reports/BUG-TEMPLATE.md`](bug-reports/BUG-TEMPLATE.md) — Plantilla estándar de reporte de bugs

---

## Autor

**Alex Gary Silvestre**  
QA Engineer  
[LinkedIn] · [Portfolio]

---

_MIT License_
