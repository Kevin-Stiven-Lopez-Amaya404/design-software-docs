# Mapa de dependencias

| Servicio | Depende de | Motivo |
|---|---|---|
| `iam-service` | `reference-data-service` | Validar sede/estructura para acceso contextual. |
| `actors-service` | `iam-service`, `reference-data-service` | Relacionar perfil academico con usuario y sede. |
| `academic-management-service` | `reference-data-service`, `actors-service` | Asociar fichas, programas y proyectos con sedes/actores. |
| `training-environment-service` | `reference-data-service` | Ubicar ambientes por sede y catalogos. |
| `scheduling-service` | `actors-service`, `academic-management-service`, `training-environment-service`, `reference-data-service` | Programar sesiones con ficha, instructor, ambiente y jornada. |
| `document-service` | `academic-management-service`, `actors-service`, `scheduling-service` | Relacionar evidencias y documentos con procesos formativos. |
| `monitoring-service` | Eventos de todos los servicios | Calcular indicadores, alertas y desviaciones. |
| `audit-service` | Eventos de todos los servicios | Registrar evidencia de cumplimiento y acciones sensibles. |

## Dependencias prohibidas

- `scheduling-service` no debe consultar directamente tablas de `actors-service`.
- `document-service` no debe decidir reglas de avance academico.
- `monitoring-service` no debe convertirse en fuente de verdad de datos academicos.
- `audit-service` no debe reemplazar logs ni auditoria local de los servicios.
