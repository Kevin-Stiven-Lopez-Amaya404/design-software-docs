# Datos

> Estado: Consolidado inicial | Ultima actualizacion: 2026-06-24

Esta carpeta documenta la vista global de datos: entidades compartidas, diccionario conceptual, estrategia de migracion y anexos SQL/DBML de referencia.

## Diferencia con otras carpetas

- `02-domain` describe entidades de negocio y reglas conceptuales.
- `06-data` describe datos compartidos, ownership, referencias SQL/DBML y estrategia de cambios.
- `09-microservices/services/<servicio>/data-model.md` describe el modelo interno de cada servicio.

## Documentos

| Archivo | Proposito |
|---|---|
| [models.md](./models.md) | Vista global de modelos y ownership inicial. |
| [data-dictionary.md](./data-dictionary.md) | Diccionario de entidades y campos relevantes. |
| [migration-strategy.md](./migration-strategy.md) | Estrategia de migraciones y separacion por servicio. |
| [reference/database_postgres_prj_edu_horarios.sql](./reference/database_postgres_prj_edu_horarios.sql) | SQL de referencia tomado de la ultima version del ZIP. |
| [reference/database_postgres_prj_edu_horarios.dbml](./reference/database_postgres_prj_edu_horarios.dbml) | DBML de referencia tomado de la ultima version del ZIP. |

## Nota importante

El SQL/DBML original modela una base amplia. Para microservicios, ese modelo debe dividirse por ownership; no se debe implementar como una unica base compartida entre servicios.
