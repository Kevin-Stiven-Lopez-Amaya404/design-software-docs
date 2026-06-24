# Vista inicial de despliegue

## Entornos

El repositorio documental se trabaja con ramas:

- `dev`: trabajo activo e integracion temprana.
- `qa`: revision funcional y tecnica.
- `staging`: validacion previa a entrega.
- `main`: version estable aprobada.

No se deben crear carpetas `dev/`, `qa/`, `staging/` ni `main/` dentro del repositorio.

## Componentes desplegables

La arquitectura documenta 17 componentes desplegables:

| Servicio | Componentes |
|---|---|
| `iam-service` | `iam-api` |
| `reference-data-service` | `reference-data-api` |
| `academic-management-service` | `academic-management-api` |
| `training-environment-service` | `training-environment-api` |
| `scheduling-service` | `schedules-api`, `scheduling-engine-workflow`, `conflict-validator-worker` |
| `actors-service` | `actors-api` |
| `document-service` | `document-api`, `template-api`, `pdf-renderer-worker`, `document-lifecycle-worker` |
| `monitoring-service` | `monitoring-api`, `alert-worker`, `observability-worker` |
| `audit-service` | `audit-api`, `compliance-worker` |

## Evolucion recomendada

1. Documentacion y contratos.
2. Prototipo local con contenedores.
3. CI/CD con validacion de Markdown, contratos y pruebas.
4. Ambientes desplegables.
5. Observabilidad y auditoria operativa.
