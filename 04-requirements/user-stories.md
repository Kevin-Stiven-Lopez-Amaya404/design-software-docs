# Historias de usuario iniciales

Estas historias ayudan a explicar que necesita cada perfil y como se conecta con los requerimientos. Las dejo en formato simple para que puedan ser revisadas por personas o agentes sin perder trazabilidad.

| ID | Perfil | Historia | Criterio de aceptacion inicial | Requisitos relacionados |
|---|---|---|---|---|
| HU-001 | Coordinador academico | Como coordinador academico, quiero consultar conflictos de horario antes de publicar una programacion para corregir asignaciones a tiempo. | El sistema muestra tipo de conflicto, causa, ficha, instructor, ambiente, franja afectada y accion sugerida. | RF-006, RF-007, RNF-004 |
| HU-002 | Instructor | Como instructor, quiero registrar la ejecucion real de una sesion para dejar evidencia de cumplimiento. | La sesion queda ligada al horario, ficha, ambiente, fecha, usuario, estado de ejecucion y correlation ID. | RF-008, RF-014, RNF-002, RNF-004 |
| HU-003 | Coordinador academico | Como coordinador academico, quiero ver avance por ficha para detectar retrasos o desviaciones. | El tablero muestra avance por ficha, RAP, evidencia, proyecto y sesiones ejecutadas. | RF-011, RF-013, RNF-005 |
| HU-004 | Aprendiz | Como aprendiz, quiero consultar mis evidencias y mi avance permitido para conocer mi estado formativo. | El aprendiz solo ve informacion autorizada para su ficha, perfil y permisos. | RF-010, RF-011, RNF-001, RNF-006 |
| HU-005 | Auditor | Como auditor, quiero revisar trazabilidad documental para soportar una revision. | El sistema permite consultar eventos, documentos, usuario origen, fecha, cambios relevantes y evidencias de auditoria. | RF-012, RF-014, RF-015, RNF-002, RNF-007 |
| HU-006 | Administrador | Como administrador, quiero gestionar roles y permisos para aplicar minimo privilegio. | Los permisos se asignan por rol, quedan asociados al usuario correspondiente y todo cambio queda auditado. | RF-002, RF-014, RNF-001, RNF-002 |
| HU-007 | Coordinador academico | Como coordinador academico, quiero generar reportes o actas en PDF para entregar soporte formal del seguimiento. | El documento se genera desde una plantilla versionada y conserva solicitante, fecha, origen y estado. | RF-012, RNF-007, RNF-012 |
| HU-008 | Responsable academico | Como responsable academico, quiero relacionar proyectos formativos con fichas, hitos y evidencias para hacer seguimiento al avance. | El proyecto muestra ficha asociada, hitos, entregables, dependencias y evidencias relacionadas. | RF-009, RF-010, RF-011 |

## Reglas de revision

- Cada historia debe tener un perfil claro.
- Cada historia debe estar conectada con al menos un requerimiento funcional.
- Si una historia toca seguridad, auditoria, datos personales o documentos, tambien debe conectarse con requerimientos no funcionales.
- Si una historia no puede trazarse a un requisito, debe revisarse antes de pasar a estable.
