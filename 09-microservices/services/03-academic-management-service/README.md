# academic-management-service

## Responsabilidad

Gestiona programas de formacion, competencias, RAP, fichas, oferta y proyectos formativos.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `academic-management-api` | API | Administrar estructura academica y proyectos formativos. |

## Datos propios

- programa_formacion
- linea_tecnologica
- red_conocimiento
- competencia
- resultado_aprendizaje
- ficha
- oferta_formacion
- proyecto_formativo
- proyecto_hito
- proyecto_dependencia

## No responsabilidades

- No registra ejecucion real de sesiones.
- No genera documentos PDF.
- No administra credenciales ni permisos.

## Eventos

- `CurriculumUpdated`
- `CohortCreated`
- `FormativeProjectCreated`
- `FormativeProjectMilestoneReached`
