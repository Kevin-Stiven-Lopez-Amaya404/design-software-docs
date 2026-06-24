# Catalogo de servicios

Este catalogo deja clara la version oficial de servicios. Sirve para que la revision no tome el CSV de candidatos como estructura final.

| Servicio oficial | Componentes desplegables | Agrupa candidatos del CSV | Prioridad |
|---|---|---|---|
| `iam-service` | `iam-api` | `auth-service`, parte de `secrets-vault-service` | P0 |
| `reference-data-service` | `reference-data-api` | `institutional-structure-service`, `parameter-service` | P0 |
| `academic-management-service` | `academic-management-api` | `program-catalog-service`, `cohort-offering-service`, `formative-project-service` | P0 |
| `training-environment-service` | `training-environment-api` | `infrastructure-service` | P1 |
| `scheduling-service` | `schedules-api`, `scheduling-engine-workflow`, `conflict-validator-worker` | `schedule-service`, `attendance-trace-service`, parte de `workflow-service`, parte de `scheduler-service` | P0 |
| `actors-service` | `actors-api` | `actor-service` | P0 |
| `document-service` | `document-api`, `template-api`, `pdf-renderer-worker`, `document-lifecycle-worker` | `evidence-service`, `pdf-worker-service`, `artifact-store-service` | P0 |
| `monitoring-service` | `monitoring-api`, `alert-worker`, `observability-worker` | `learner-progress-service`, `notification-service`, `reporting-service`, parte de `observability-service` | P0 |
| `audit-service` | `audit-api`, `compliance-worker` | `audit-compliance-service`, parte de `control-plane-service`, parte de `eval-lab-service` | P0 |

## Candidatos diferidos

| Candidato | Decision |
|---|---|
| `model-router-service` | Diferir hasta que exista necesidad real de IA multi-modelo. |
| `memory-service` | Diferir; no mezclar memoria agentica con dominio academico. |
| `tool-gateway-service` | Diferir a plataforma agentica/operacional, no al MVP formativo. |
| `run-state-service` | Diferir; aplica a ejecucion de agentes, no al core academico. |
| `integration-sync-service` | Mantener como capacidad futura o componente cuando se confirmen fuentes maestras. |

## Regla de revision

Si un agente propone crear un servicio que no aparece como oficial, primero debe justificarlo con una decision arquitectonica o una pregunta abierta resuelta.
