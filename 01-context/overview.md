# Contexto general

## Problema

La ejecucion formativa requiere coordinar fichas, aprendices, instructores, ambientes, jornadas, programas, proyectos formativos, evidencias, novedades y reportes. Cuando esa informacion queda fragmentada, es dificil responder preguntas basicas:

- Que estaba programado?
- Que se ejecuto realmente?
- Quien participo?
- Que evidencia se entrego?
- Que avance tiene una ficha, aprendiz, RAP, evidencia o proyecto?
- Donde aparecen desviaciones, conflictos o riesgos?
- Que soporte documental existe para auditoria?

## Proposito de la solucion

Construir una plataforma modular para trazabilidad de ejecucion formativa, orientada a coordinadores, instructores y actores autorizados. La plataforma debe permitir seguimiento operativo, generacion documental, alertas y auditoria sin convertirse en fuente maestra institucional.

## Principios de contexto

- Trabajar con un lenguaje comun: ficha, jornada, ambiente, RAP, evidencia, aprendiz, instructor y proyecto formativo deben tener significado estable.
- Separar documentacion conceptual, tecnica y operativa.
- Mantener trazabilidad de decisiones, eventos, datos y responsabilidades.
- Evitar reglas inventadas. Toda regla SENA debe venir de una fuente validada o de una decision explicita del product owner.
- Proteger datos personales y limitar el acceso por rol, sede y necesidad real.

## Relacion con otras carpetas

- `00-governance` define como trabaja el equipo.
- `02-domain` modela las entidades, reglas y eventos del negocio.
- `03-product` describe la vision y el valor esperado.
- `04-requirements` convierte el contexto en requerimientos verificables.
- `06-data` documenta la persistencia global y referencias SQL/DBML.
- `09-microservices` define servicios, fronteras y componentes desplegables.
