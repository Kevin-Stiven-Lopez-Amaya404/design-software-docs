# Catalogo de eventos

| Evento | Productor | Descripcion |
|---|---|---|
| `UserAuthenticated` | `iam-service` | Usuario inicia sesion correctamente. |
| `AuthenticationFailed` | `iam-service` | Intento fallido de autenticacion. |
| `RolePermissionChanged` | `iam-service` | Cambio de permisos o roles. |
| `ReferenceDataChanged` | `reference-data-service` | Cambio en catalogos o estructura institucional. |
| `ActorRegistered` | `actors-service` | Actor academico creado. |
| `ActorUpdated` | `actors-service` | Actor academico actualizado. |
| `CurriculumUpdated` | `academic-management-service` | Programa, competencia o RAP actualizado. |
| `CohortCreated` | `academic-management-service` | Ficha u oferta creada. |
| `CohortUpdated` | `academic-management-service` | Ficha u oferta actualizada. |
| `FormativeProjectMilestoneReached` | `academic-management-service` | Hito de proyecto alcanzado. |
| `EnvironmentAvailabilityChanged` | `training-environment-service` | Cambio de disponibilidad de ambiente. |
| `SchedulePlanned` | `scheduling-service` | Horario planificado. |
| `ScheduleChanged` | `scheduling-service` | Horario reprogramado. |
| `ScheduleConflictDetected` | `scheduling-service` | Conflicto detectado. |
| `TrainingSessionExecuted` | `scheduling-service` | Sesion ejecutada registrada. |
| `AttendanceTraceRegistered` | `scheduling-service` | Asistencia o trazabilidad registrada. |
| `EvidenceSubmitted` | `document-service` | Evidencia entregada. |
| `EvidenceValidated` | `document-service` | Evidencia validada. |
| `PdfGenerationRequested` | `document-service` | Solicitud de PDF recibida. |
| `PdfGenerated` | `document-service` | PDF generado. |
| `LearnerProgressUpdated` | `monitoring-service` | Avance actualizado. |
| `PolicyViolationDetected` | `monitoring-service` | Violacion o desviacion detectada. |
| `OperationalAlertRaised` | `monitoring-service` | Alerta operativa generada por riesgo, retraso o desviacion. |
| `AuditEvidenceRegistered` | `audit-service` | Evidencia auditada registrada. |
