# BIT-MOD-EJEMPLO-APLICACIONFINANZAS

> aplicacion de finanzas

**Cliente:** EJEMPLO | **País:** EC | **Dominio:** modernizacion

---

## Estructura del repositorio

| Carpeta | Qué va aquí |
|---|---|
| `docs/diagramas/` | Diagramas de arquitectura, flujos, ER |
| `docs/arquitectura/` | Decisiones técnicas (ADRs), diseño del sistema |
| `docs/iac/` | Infraestructura como código (Bicep, Terraform, ARM) |
| `docs/manuales/` | Manuales técnicos y de usuario final |
| `docs/def/requisitosnegocio/` | Especificaciones funcionales, requisitos de negocio |
| `src/frontend/web/` | Frontend web (React, Angular, Blazor, etc.) |
| `src/frontend/powerapps/` | Apps Power Apps |
| `src/frontend/teams-copilot/` | Apps para Microsoft Teams / Copilot |
| `src/backend/api/` | APIs, servicios backend, lógica de negocio |
| `src/ia/agents/` | Agentes de IA |
| `src/ia/functions/` | Azure Functions para IA |
| `src/ia/models/` | Modelos, entrenamiento, evaluación |
| `src/ia/observability/` | Trazas, auditoría, monitoreo de IA |
| `src/integration/connectors/` | Conectores con sistemas externos |
| `src/integration/data/` | Integración y procesamiento de datos |
| `data/sql/` | Scripts SQL, esquemas, migraciones |
| `data/cosmosdb/` | Configuración y scripts Cosmos DB |
| `data/ai-search/` | Índices y configuración Azure AI Search |
| `tests/` | Pruebas de negocio, QA, evidencias de validación |
| `.github/workflows/` | Pipelines CI/CD — GitHub Actions |
| `.azuredevops/pipelines/` | Pipelines CI/CD — Azure DevOps |

> **Pruebas internas** (unitarias, integración) van dentro de cada componente: `src/backend/api/tests/`, `src/frontend/web/tests/`, etc.
> **Pruebas de negocio y QA** van en la raíz `tests/`.

---

## Flujo de ramas (Gitflow)

```
main ──────────────────────────────────────── producción, siempre estable
  └── developer ──────────────────────────── integración y desarrollo
        ├── feature/xxx ──── nueva funcionalidad (se fusiona a developer)
        ├── qa ──────────── validación de calidad (desde developer)
        └── release/x.y ─── preparación de versión (→ main + developer)

hotfix/x.y.z ─── corrección urgente desde main (→ main + developer)
```

| Rama | Propósito | Quién trabaja aquí |
|---|---|---|
| `main` | Producción. Solo recibe merges desde `release/*` o `hotfix/*` | Tech Lead / CI |
| `developer` | Integración de features. Base de desarrollo diario | Todo el equipo |
| `qa` | Validación de calidad antes de release | QA / Tester |
| `feature/*` | Una funcionalidad o tarea. Se crea desde `developer` | Desarrollador |
| `release/*` | Estabilización de una versión. Se crea desde `developer` | Tech Lead |
| `hotfix/*` | Corrección urgente en producción. Se crea desde `main` | Tech Lead |

**Regla de oro:** Nunca se hace push directo a `main`. Todo cambio entra por Pull Request.
