# Diccionario de datos inicial

## Estructura institucional

| Entidad | Descripcion | Owner |
|---|---|---|
| `regional` | Nivel geografico-institucional superior. | `reference-data-service` |
| `centro_formacion` | Centro adscrito a una regional. | `reference-data-service` |
| `sede` | Ubicacion fisica o administrativa asociada a un centro. | `reference-data-service` |
| `jornada` | Franja institucional de tiempo. | `reference-data-service` |
| `modalidad` | Modalidad de formacion, por ejemplo presencial o virtual. | `reference-data-service` |

## Seguridad

| Entidad | Descripcion | Owner |
|---|---|---|
| `usuario` | Identidad de acceso al sistema. | `iam-service` |
| `credencial` | Material de autenticacion; nunca debe exponerse en documentacion. | `iam-service` |
| `rol` | Agrupacion de permisos. | `iam-service` |
| `permiso` | Accion autorizable. | `iam-service` |
| `sesion` | Registro de inicio, vigencia y cierre de sesion. | `iam-service` |
| `refresh_token` | Token renovable controlado por seguridad. | `iam-service` |

## Actores

| Entidad | Descripcion | Owner |
|---|---|---|
| `instructor` | Actor responsable de orientar sesiones y actividades. | `actors-service` |
| `aprendiz` | Participante asociado a una ficha. | `actors-service` |
| `coordinador` | Actor con permisos de planeacion, seguimiento y validacion. | `actors-service` |
| `aprendiz_ficha` | Relacion entre aprendiz y ficha. | `actors-service` |

## Gestion academica

| Entidad | Descripcion | Owner |
|---|---|---|
| `programa_formacion` | Programa academico o formativo. | `academic-management-service` |
| `competencia` | Competencia del programa. | `academic-management-service` |
| `resultado_aprendizaje` | RAP asociado a competencias. | `academic-management-service` |
| `ficha` | Grupo/cohorte de aprendices. | `academic-management-service` |
| `proyecto_formativo` | Proyecto asociado al proceso formativo. | `academic-management-service` |

## Horarios y ejecucion

| Entidad | Descripcion | Owner |
|---|---|---|
| `horario` | Programacion de sesiones por ficha, instructor, ambiente y franja. | `scheduling-service` |
| `franja_horaria` | Bloque temporal usado en programacion. | `scheduling-service` |
| `validacion_horario` | Resultado de reglas de conflicto o consistencia. | `scheduling-service` |
| `cambio_horario` | Historial de reprogramaciones. | `scheduling-service` |
| `ejecucion_sesion` | Registro de lo realmente ejecutado. | `scheduling-service` |

## Documentos y auditoria

| Entidad | Descripcion | Owner |
|---|---|---|
| `evidencia` | Soporte relacionado con aprendiz, RAP, ficha o proyecto. | `document-service` |
| `plantilla_documento` | Plantilla versionada para reportes o actas. | `document-service` |
| `documento_generado` | PDF u otro documento generado desde payload autorizado. | `document-service` |
| `alerta` | Aviso por riesgo, desviacion o incumplimiento. | `monitoring-service` |
| `auditoria` | Evento sensible o evidencia de cumplimiento. | `audit-service` |
