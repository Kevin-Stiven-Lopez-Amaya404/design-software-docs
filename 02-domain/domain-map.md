# Mapa de dominio

## Bounded contexts

| Contexto | Responsabilidad | Servicio relacionado |
|---|---|---|
| Identidad y acceso | Usuarios, credenciales, roles, permisos, sesiones, MFA y auditoria de acceso. | `iam-service` |
| Datos de referencia | Regionales, centros, sedes, jornadas, modalidades y catalogos base. | `reference-data-service` |
| Gestion academica | Programas, competencias, RAP, fichas, oferta y proyectos formativos. | `academic-management-service` |
| Ambientes de formacion | Ambientes, recursos, disponibilidad y restricciones. | `training-environment-service` |
| Programacion y ejecucion | Horarios, conflictos, cambios, sesiones ejecutadas, asistencia y novedades. | `scheduling-service` |
| Actores | Aprendices, instructores, coordinadores y relaciones institucionales. | `actors-service` |
| Documentos y evidencias | Evidencias, plantillas, reportes, actas y PDFs. | `document-service` |
| Seguimiento runtime | Alertas, desviaciones, indicadores y tableros. | `monitoring-service` |
| Auditoria y cumplimiento | Eventos auditables, retencion, evidencias de cumplimiento y trazabilidad normativa. | `audit-service` |

## Flujo principal

1. Datos de referencia define sedes, jornadas y catalogos.
2. Gestion academica define programas, RAP, fichas y proyectos.
3. Actores relaciona aprendices e instructores con la estructura.
4. Ambientes publica disponibilidad de espacios y recursos.
5. Scheduling programa, valida conflictos y registra ejecucion real.
6. Documentos recibe evidencias y genera reportes.
7. Monitoring calcula avance, desviaciones y alertas.
8. Audit conserva trazabilidad de acciones sensibles y evidencia de cumplimiento.

## Regla de frontera

Cada contexto puede referenciar IDs de otro contexto, pero no es dueno de sus datos internos.
