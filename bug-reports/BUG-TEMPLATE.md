# BUG-[NUMBER] — [Título corto del bug]

> **Fecha:** YYYY-MM-DD  
> **Reportado por:** [Nombre]  
> **Módulo:** Auth | Materials | Movements | Inventory | Alerts | Reports | Projects | Users  
> **Severidad:** Critical | High | Medium | Low  
> **Estado:** Open | In Progress | Fixed | Verified | Closed | Rejected

---

## Descripción

[Descripción clara y concisa del comportamiento incorrecto observado.]

---

## Pasos para reproducir

1. Autenticar como `[ROL]` en `POST /api/v1/auth/login`
2. Ejecutar `[MÉTODO] [ENDPOINT]` con el siguiente body:
```json
{
  "campo": "valor"
}
```
3. Observar la respuesta

---

## Resultado actual

```json
{
  "statusCode": 000,
  "message": "..."
}
```

[Descripción del comportamiento incorrecto.]

---

## Resultado esperado

```json
{
  "statusCode": 000,
  "message": "..."
}
```

[Descripción del comportamiento correcto.]

---

## Evidencia

| Tipo | Recurso |
|---|---|
| Screenshot | `evidence/BUG-[NUMBER]-screenshot.png` |
| Log del servidor | `evidence/BUG-[NUMBER]-log.txt` |
| Video | *(opcional)* |

---

## Clasificación

| Campo | Valor |
|---|---|
| **Endpoint** | `MÉTODO /api/v1/...` |
| **Rol utilizado** | SUPER_ADMIN / ADMIN / WAREHOUSE_MANAGER / OPERATOR / VIEWER |
| **HTTP obtenido** | `000` |
| **HTTP esperado** | `000` |
| **Entorno** | Local / Staging / Producción |
| **Reproducible** | Siempre / Intermitente / Una vez |
| **Caso de prueba relacionado** | TC-XXX-000 |
| **Caso bloqueado** | Sí / No — [qué casos bloquea si aplica] |

---

## Clasificación de severidad

| Nivel | Criterio |
|---|---|
| **Critical** | Brecha de seguridad o sistema completamente inutilizable |
| **High** | Funcionalidad core rota o datos incorrectos en BD |
| **Medium** | Funcionalidad secundaria rota, workaround disponible |
| **Low** | Problema menor de UX, mensaje de error poco claro |

---

## Historial

| Fecha | Acción | Responsable |
|---|---|---|
| YYYY-MM-DD | Bug reportado | [Nombre] |
| YYYY-MM-DD | Asignado a | [Nombre] |
| YYYY-MM-DD | Fix desplegado en staging | [Nombre] |
| YYYY-MM-DD | Verificado y cerrado | [Nombre] |

---

*ConstructTrack API QA — bug-reports/*
