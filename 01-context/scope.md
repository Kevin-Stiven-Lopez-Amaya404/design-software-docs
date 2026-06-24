# Alcance y no alcance

## Alcance funcional

- Gestionar estructura institucional: regionales, centros de formacion, sedes y ambientes.
- Gestionar actores: instructores, aprendices, coordinadores, auditores y administradores.
- Gestionar programas de formacion, competencias, RAP y evidencias.
- Gestionar fichas, oferta formativa y relacion con programas.
- Programar horarios por ficha, instructor, ambiente, jornada y periodo.
- Detectar conflictos de horario, ambiente e instructor.
- Registrar ejecucion real de sesiones, asistencia, novedades e incidencias.
- Relacionar proyectos formativos con fichas, entregables, hitos, evidencias y dependencias.
- Medir avance por aprendiz, ficha, RAP, evidencia y proyecto.
- Generar reportes, actas y documentos PDF trazables.
- Emitir eventos para integracion, auditoria y observabilidad.
- Proveer tablero de avance runtime, desviaciones y alertas.

## No alcance

- No reemplazar SOFIA Plus.
- No crear una fuente maestra institucional sin autorizacion.
- No inventar reglas internas SENA no confirmadas.
- No mezclar horarios, evidencias, aprendices, proyectos y diseno curricular en una sola base o servicio.
- No almacenar credenciales, secretos o datos personales innecesarios en documentacion.
- No usar agentes, prompts o automatizaciones como sustituto de politicas de seguridad, autorizacion y auditoria.

## Supuestos

- Las fuentes maestras institucionales se integraran o sincronizaran solo cuando se confirme mecanismo y autorizacion.
- El MVP prioriza trazabilidad, horarios, seguridad, datos de referencia, actores, documentos y auditoria.
- Los servicios tendran bases separadas y contratos explicitos.
- Los anexos SQL/DBML son referencia de modelado, no una orden de implementar un monolito de base de datos.

## Restricciones

- Separacion estricta de responsabilidades por servicio.
- Auditoria obligatoria sobre acciones sensibles.
- Correlation ID en APIs, eventos y procesos asincronos.
- Minimo privilegio para usuarios, servicios y agentes.
- Proteccion de datos personales bajo normativa colombiana aplicable.
