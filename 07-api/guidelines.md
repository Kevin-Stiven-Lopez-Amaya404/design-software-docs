# Lineamientos de API

## Reglas generales

- Cada API debe tener contrato OpenAPI versionado.
- Toda solicitud debe propagar `correlation_id`.
- Los endpoints no deben exponer nombres de tablas internas.
- Las respuestas de error deben incluir codigo, mensaje claro y correlation ID.
- Las APIs deben validar permisos con `iam-service`.
- Los cambios incompatibles requieren nueva version o decision explicita.

## Convenciones sugeridas

| Elemento | Convencion |
|---|---|
| Version | `/api/v1/...` |
| Identificadores | UUID |
| Fechas | ISO 8601 |
| Paginacion | `page`, `page_size`, `total` |
| Filtros | Query params documentados |
| Trazabilidad | Header `X-Correlation-Id` |

## Contratos prioritarios

- `iam-api`
- `reference-data-api`
- `academic-management-api`
- `schedules-api`
- `actors-api`
- `document-api`
- `monitoring-api`
- `audit-api`
