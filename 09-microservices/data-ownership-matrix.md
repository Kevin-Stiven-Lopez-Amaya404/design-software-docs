# Matriz de ownership de datos

| Dato | Owner | Lectores frecuentes | Medio de acceso |
|---|---|---|---|
| Usuarios, roles, permisos y sesiones | `iam-service` | Todos | API/token claims/eventos |
| Regionales, centros, sedes, jornadas y catalogos | `reference-data-service` | Todos | API/eventos |
| Programas, competencias, RAP, fichas y proyectos | `academic-management-service` | Scheduling, documentos, monitoreo | API/eventos |
| Ambientes, recursos y disponibilidad | `training-environment-service` | Scheduling, monitoreo | API/eventos |
| Horarios, conflictos, cambios y sesiones ejecutadas | `scheduling-service` | Documentos, monitoreo, auditoria | API/eventos |
| Instructores, aprendices y coordinadores | `actors-service` | Academico, scheduling, documentos | API/eventos |
| Evidencias, plantillas y PDFs | `document-service` | Monitoreo, auditoria | API/eventos |
| Alertas, desviaciones e indicadores | `monitoring-service` | Coordinacion, auditoria | API/eventos |
| Auditoria y cumplimiento | `audit-service` | Auditores, directivos autorizados | API/reportes |
