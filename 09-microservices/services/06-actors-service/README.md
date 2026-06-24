# actors-service

## Responsabilidad

Gestiona actores academicos e institucionales: instructores, aprendices, coordinadores, directivos y relaciones con fichas, competencias o sedes.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `actors-api` | API | Administrar actores y relaciones academicas. |

## Datos propios

- instructor
- aprendiz
- coordinador
- directivo
- aprendiz_ficha
- instructor_competencia
- actor_sede

## No responsabilidades

- No autentica usuarios.
- No administra horarios.
- No calcula avance.

## Eventos

- `ActorRegistered`
- `ActorUpdated`
- `InstructorAvailabilityChanged`
