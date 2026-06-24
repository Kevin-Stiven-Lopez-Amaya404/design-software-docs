# Modelos de datos

## Vista global

Los ZIP contienen dos enfoques:

- Un modelo relacional amplio para PRJ-EDU-HORARIOS, util como referencia academica y de relaciones.
- Una arquitectura objetivo por microservicios, donde cada servicio conserva su propio modelo interno.

La version consolidada adopta el segundo enfoque. El modelo relacional se conserva como anexo para no perder conocimiento, pero se reparte por ownership antes de implementar.

## Ownership inicial por servicio

| Servicio | Entidades propias sugeridas | Entidades referenciadas |
|---|---|---|
| `iam-service` | usuario, credencial, rol, permiso, rol_permiso, usuario_rol, sesion, refresh_token, mfa_configuracion, auditoria_seguridad | sede, actor |
| `reference-data-service` | regional, centro_formacion, sede, jornada, modalidad, tipo_ambiente, tipo_contrato, parametro_sistema | Ninguna o fuentes maestras externas |
| `academic-management-service` | programa_formacion, linea_tecnologica, red_conocimiento, competencia, resultado_aprendizaje, ficha, oferta_formacion, proyecto_formativo | actor, sede |
| `training-environment-service` | ambiente, recurso_ambiente, disponibilidad_ambiente, mantenimiento, reserva | sede, jornada |
| `scheduling-service` | horario, franja_horaria, sesion_formativa, validacion_horario, cambio_horario, conflicto_horario, ejecucion_sesion | ficha, instructor, ambiente |
| `actors-service` | aprendiz, instructor, coordinador, directivo, aprendiz_ficha, instructor_competencia | usuario, sede, programa |
| `document-service` | evidencia, documento, plantilla_documento, documento_generado, version_documento | aprendiz, ficha, RAP, proyecto |
| `monitoring-service` | alerta, desviacion, indicador, tablero_runtime, seguimiento_avance | eventos de todos los servicios |
| `audit-service` | auditoria, evidencia_cumplimiento, retencion_documental, evento_auditable | eventos de todos los servicios |

## Reglas de modelado

- Usar identificadores estables, preferiblemente UUID.
- Evitar joins entre bases de datos de servicios.
- Guardar referencias externas como IDs y snapshots minimos cuando sea necesario para auditoria.
- Registrar `created_at`, `updated_at` y usuario/correlation ID en cambios sensibles.
- Separar datos personales de datos operativos cuando sea posible.
- Mantener catalogos base en un servicio responsable y no duplicarlos como texto libre.

## Anexos tecnicos

- [SQL de referencia](./reference/database_postgres_prj_edu_horarios.sql)
- [DBML de referencia](./reference/database_postgres_prj_edu_horarios.dbml)
