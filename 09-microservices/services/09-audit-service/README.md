# audit-service

## Responsabilidad

Gestiona auditoria, cumplimiento, retencion documental, evidencias de cumplimiento y trazabilidad normativa.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `audit-api` | API | Consultar eventos auditables, evidencias y reportes de cumplimiento. |
| `compliance-worker` | Worker | Procesar retencion, reglas de cumplimiento y evidencias. |

## Datos propios

- auditoria
- evento_auditable
- evidencia_cumplimiento
- politica_retencion
- revision_cumplimiento

## No responsabilidades

- No corrige datos de negocio.
- No sustituye logs locales de cada servicio.
- No decide reglas institucionales no confirmadas.

## Eventos

- `AuditEvidenceRegistered`
- `RetentionPolicyApplied`
- `ComplianceFindingCreated`
