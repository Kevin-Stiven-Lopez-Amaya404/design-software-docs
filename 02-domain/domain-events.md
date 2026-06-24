# Eventos de dominio

## Formato minimo

Todo evento debe incluir:

- `event_id`
- `event_type`
- `occurred_at`
- `source`
- `correlation_id`
- `actor_id`, cuando exista actor humano o tecnico
- `data`

## Eventos sugeridos

| Evento | Productor | Consumidores probables |
|---|---|---|
| `UserAuthenticated` | `iam-service` | `audit-service`, `monitoring-service` |
| `RolePermissionChanged` | `iam-service` | `audit-service` |
| `ReferenceDataChanged` | `reference-data-service` | Todos |
| `ActorRegistered` | `actors-service` | `academic-management-service`, `scheduling-service` |
| `ActorUpdated` | `actors-service` | `academic-management-service`, `scheduling-service`, `audit-service` |
| `CurriculumUpdated` | `academic-management-service` | `scheduling-service`, `monitoring-service`, `document-service` |
| `CohortCreated` | `academic-management-service` | `scheduling-service`, `monitoring-service` |
| `CohortUpdated` | `academic-management-service` | `scheduling-service`, `monitoring-service`, `audit-service` |
| `EnvironmentAvailabilityChanged` | `training-environment-service` | `scheduling-service` |
| `SchedulePlanned` | `scheduling-service` | `monitoring-service`, `audit-service` |
| `ScheduleConflictDetected` | `scheduling-service` | `monitoring-service` |
| `TrainingSessionExecuted` | `scheduling-service` | `monitoring-service`, `document-service`, `audit-service` |
| `AttendanceTraceRegistered` | `scheduling-service` | `monitoring-service`, `audit-service` |
| `EvidenceSubmitted` | `document-service` | `monitoring-service`, `audit-service` |
| `PdfGenerationRequested` | `document-service` | `document-service` |
| `PdfGenerated` | `document-service` | `audit-service`, `monitoring-service` |
| `LearnerProgressUpdated` | `monitoring-service` | `document-service`, `audit-service` |
| `PolicyViolationDetected` | `monitoring-service` | `audit-service` |
| `OperationalAlertRaised` | `monitoring-service` | `audit-service`, `document-service` |
| `AuditEvidenceRegistered` | `audit-service` | `monitoring-service` |
