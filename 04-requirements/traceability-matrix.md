# Matriz de trazabilidad inicial

Esta matriz conecta los requerimientos funcionales con el servicio responsable, los datos principales, los eventos esperados y las historias de usuario relacionadas. La uso para comprobar que ningun requisito quede suelto.

| Requisito | Servicio principal | Datos principales | Eventos esperados | Historias relacionadas |
|---|---|---|---|---|
| RF-001 | `reference-data-service` | regional, centro_formacion, sede, jornada, modalidad, parametros | `ReferenceDataChanged` | HU-006 |
| RF-002 | `actors-service` | instructor, aprendiz, coordinador, directivo, auditor, usuario_ref | `ActorRegistered`, `ActorUpdated` | HU-006 |
| RF-003 | `academic-management-service` | programa_formacion, competencia, resultado_aprendizaje, RAP | `CurriculumUpdated` | HU-008 |
| RF-004 | `academic-management-service` | ficha, oferta_formativa, periodo, programa | `CohortCreated`, `CohortUpdated` | HU-003, HU-004, HU-008 |
| RF-005 | `training-environment-service` | ambiente, recurso, disponibilidad, restriccion | `EnvironmentAvailabilityChanged` | HU-001 |
| RF-006 | `scheduling-service` | horario, sesion, franja_horaria, ficha, instructor, ambiente | `SchedulePlanned`, `ScheduleChanged` | HU-001, HU-002 |
| RF-007 | `scheduling-service` | validacion_horario, conflicto, causa, entidad_afectada | `ScheduleConflictDetected` | HU-001 |
| RF-008 | `scheduling-service` | ejecucion_sesion, asistencia, novedad, incidencia | `TrainingSessionExecuted`, `AttendanceTraceRegistered` | HU-002 |
| RF-009 | `academic-management-service` | proyecto_formativo, hito, entregable, dependencia | `FormativeProjectMilestoneReached` | HU-008 |
| RF-010 | `document-service` | evidencia, documento, RAP, proyecto, aprendiz, ficha | `EvidenceSubmitted`, `EvidenceValidated` | HU-004, HU-008 |
| RF-011 | `monitoring-service` | indicador, avance, alerta, desviacion | `LearnerProgressUpdated`, `PolicyViolationDetected` | HU-003, HU-004, HU-008 |
| RF-012 | `document-service` | plantilla, acta, reporte, documento_generado | `PdfGenerationRequested`, `PdfGenerated` | HU-005, HU-007 |
| RF-013 | `monitoring-service` | alerta, desviacion, riesgo, incumplimiento | `OperationalAlertRaised`, `PolicyViolationDetected` | HU-003 |
| RF-014 | `audit-service` | auditoria, evento_auditable, evidencia_cumplimiento | `AuditEvidenceRegistered` | HU-002, HU-005, HU-006 |
| RF-015 | Todos los servicios | eventos, contratos, correlation_id, source_service | Eventos del [catalogo de eventos](../09-microservices/event-catalog.md) | HU-005 |

## Revision para agentes

- Todo RF debe aparecer una vez en esta matriz.
- Todo evento usado aqui debe existir en el catalogo de eventos o debe agregarse alli.
- Toda historia de usuario debe conectarse con uno o mas RF.
- Si un requisito no tiene historia, debe justificarse como requisito tecnico, transversal o pendiente de historia.
