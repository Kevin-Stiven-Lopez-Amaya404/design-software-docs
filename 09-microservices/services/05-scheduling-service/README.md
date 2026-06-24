# scheduling-service

## Responsabilidad

Gestiona horarios, validacion de conflictos, cambios, sesiones ejecutadas, asistencia, novedades e incidencias runtime.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `schedules-api` | API | Crear, consultar, aprobar y reprogramar horarios. |
| `scheduling-engine-workflow` | Workflow | Orquestar estados de programacion y reprogramacion. |
| `conflict-validator-worker` | Worker | Validar conflictos de instructor, ambiente, ficha, jornada y capacidad. |

## Datos propios

- horario
- franja_horaria
- validacion_horario
- cambio_horario
- sesion_formativa
- ejecucion_sesion
- asistencia
- novedad_sesion

## No responsabilidades

- No administra datos maestros de instructores, aprendices o ambientes.
- No define diseno curricular.
- No genera documentos finales.

## Eventos

- `SchedulePlanned`
- `ScheduleChanged`
- `ScheduleConflictDetected`
- `TrainingSessionExecuted`
- `AttendanceTraceRegistered`
