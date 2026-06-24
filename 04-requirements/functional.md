# Requerimientos funcionales

| ID | Requerimiento | Servicio responsable principal |
|---|---|---|
| RF-001 | Gestionar regionales, centros de formacion, sedes, jornadas, modalidades y catalogos base. | `reference-data-service` |
| RF-002 | Gestionar instructores, aprendices, coordinadores, directivos y auditores. | `actors-service` |
| RF-003 | Gestionar programas de formacion, competencias, RAP y relaciones curriculares. | `academic-management-service` |
| RF-004 | Gestionar fichas, oferta formativa, periodos y asociacion con programas. | `academic-management-service` |
| RF-005 | Gestionar ambientes, recursos, disponibilidad y restricciones. | `training-environment-service` |
| RF-006 | Programar horarios por ficha, instructor, ambiente, jornada y periodo. | `scheduling-service` |
| RF-007 | Detectar conflictos de horario, ambiente, instructor y capacidad. | `scheduling-service` |
| RF-008 | Registrar ejecucion real de sesiones, asistencia, novedades e incidencias. | `scheduling-service` |
| RF-009 | Gestionar proyectos formativos, hitos, entregables y dependencias. | `academic-management-service` |
| RF-010 | Relacionar evidencias con RAP, proyecto, aprendiz y ficha. | `document-service` |
| RF-011 | Medir avance por aprendiz, ficha, RAP, evidencia, proyecto y sesion. | `monitoring-service` |
| RF-012 | Generar reportes, actas y documentos PDF. | `document-service` |
| RF-013 | Emitir alertas por desviaciones, riesgos o incumplimientos. | `monitoring-service` |
| RF-014 | Registrar auditoria de acciones sensibles y decisiones relevantes. | `audit-service` |
| RF-015 | Exponer eventos para integracion y trazabilidad. | Todos los servicios |
