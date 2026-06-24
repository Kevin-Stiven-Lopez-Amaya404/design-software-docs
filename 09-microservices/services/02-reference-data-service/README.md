# reference-data-service

## Responsabilidad

Administra estructura institucional y catalogos base usados por los demas servicios.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `reference-data-api` | API | Gestionar regionales, centros, sedes, jornadas, modalidades y parametros. |

## Datos propios

- regional
- centro_formacion
- sede
- jornada
- modalidad
- tipo_ambiente
- tipo_contrato
- parametro_sistema

## No responsabilidades

- No administra horarios.
- No administra usuarios ni perfiles academicos.
- No resuelve reglas transaccionales de negocio.

## Eventos

- `ReferenceDataChanged`
- `InstitutionalStructureChanged`
