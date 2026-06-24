# monitoring-service

## Responsabilidad

Calcula alertas, desviaciones, indicadores, tableros runtime y observabilidad funcional del proceso formativo.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `monitoring-api` | API | Consultar indicadores, alertas y tableros. |
| `alert-worker` | Worker | Procesar reglas de alertas y desviaciones. |
| `observability-worker` | Worker | Consolidar trazas funcionales, metricas y eventos. |

## Datos propios

- alerta
- desviacion
- indicador
- tablero_runtime
- seguimiento_avance

## No responsabilidades

- No es fuente maestra de datos academicos.
- No modifica horarios, evidencias ni actores.
- No reemplaza auditoria formal.

## Eventos

- `LearnerProgressUpdated`
- `PolicyViolationDetected`
- `OperationalAlertRaised`
