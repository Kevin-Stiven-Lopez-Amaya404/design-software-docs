# training-environment-service

## Responsabilidad

Gestiona ambientes, recursos, disponibilidad, restricciones, mantenimiento y reservas de infraestructura formativa.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `training-environment-api` | API | Consultar y administrar ambientes, recursos y disponibilidad. |

## Datos propios

- ambiente
- recurso_ambiente
- disponibilidad_ambiente
- mantenimiento_ambiente
- reserva_ambiente

## No responsabilidades

- No programa horarios finales.
- No administra sedes como fuente maestra.
- No calcula avance formativo.

## Eventos

- `EnvironmentAvailabilityChanged`
- `EnvironmentMaintenanceScheduled`
