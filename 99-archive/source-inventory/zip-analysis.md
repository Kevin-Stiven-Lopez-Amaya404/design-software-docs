# Analisis de fuentes ZIP

> Fecha de analisis: 2026-06-24

Este documento registra que se encontro en cada ZIP y como se uso en la reorganizacion del repositorio.

## Resumen de decisiones

- Se ignoran carpetas `.git`, logs internos, objetos Git y duplicados tecnicos.
- Se toma `trabajo-nuevo/ultima_version` como fuente vigente para seguridad y modelo relacional.
- Se conserva la version 1.0 como referencia historica, no como estructura principal.
- Se conserva el SQL/DBML vigente en `06-data/reference/`.
- Se conserva evidencia visual en `assets/images/source-zips/`.
- El CSV de 28 microservicios se usa como insumo, pero la arquitectura oficial queda consolidada en 9 servicios y 17 componentes desplegables.

## `informacion.zip`

| Documento | Uso en el repo |
|---|---|
| `00-contexto-inicial (1).md` | Base para `01-context/overview.md`. |
| `01-alcance-y-no-alcance (1).md` | Base para `01-context/scope.md`. |
| `02-vision-producto (1).md` | Base para `03-product/vision.md`. |
| `03-modulos-paleta-sena (1).md` | Referencia para UI y fronteras funcionales. |
| `04-microservicios-fronteras (1).md` | Insumo para consolidar servicios en `09-microservices/`. |
| `05-arquitectura-eventos (1).md` | Base para `02-domain/domain-events.md` y `09-microservices/event-catalog.md`. |
| `06-preguntas-abiertas (1).md` | Base para `15-project-control/open-questions.md`. |
| `07-normatividad-sena (1).md` | Base para decisiones de cumplimiento y riesgos. |
| `08-requerimientos-funcionales.md` | Base para `04-requirements/functional.md`. |
| `09-requerimientos-no-funcionales.md` | Base para `04-requirements/non-functional.md`. |
| `10-reglas-para-agentes.md` | Base para reglas de frontera, agentes y seguridad. |
| `ADR-0002-no-sofia-plus-replacement.md` | Movido como ADR aceptada en `05-architecture/decisions/records/`. |
| `estructura.txt` | Base para estructura de `09-microservices/`. |
| `informe_analitico.md` | Base para consolidacion de alcance y riesgos. |
| `microservices_catalog.csv` | Catalogo candidato de 28 servicios, consolidado en 9 servicios oficiales. |

## `sena-explication.zip`

| Documento | Uso en el repo |
|---|---|
| `00-governance.md` | Refuerza explicacion de `00-governance/`. |
| `01-context.md` | Refuerza `01-context/README.md` y glosario. |
| `contexto-completo.md` | Insumo de lectura global y estructura narrativa. |
| `context.png` | Conservado en `assets/images/source-zips/context.png`. |
| `governance.png` | Conservado en `assets/images/source-zips/governance.png`. |

## `seguridad.zip`

| Zona | Decision |
|---|---|
| `version 1.0/modelo relacional` | Historico; contiene justificacion por tabla y SQL de 40 tablas. |
| `version 1.0/modo_seguridad` | Historico; aporta ideas sobre Auth Security Service, pantallas y permisos. |
| `version 1.0/modulos db` | Historico; aporta agrupacion modular inicial. |
| `version 2.0/Documentacion` | Fuente vigente para seguridad, mitigaciones, entidades y propuesta. |
| `version 2.0/modelo relacional` | Fuente vigente para SQL/DBML de 44 tablas. |
| `.git/` | Ignorado. No debe importarse al repositorio documental. |

## `trabajo-nuevo.zip`

| Zona | Decision |
|---|---|
| `modelo relacional`, `modo_seguridad`, `modulos db` | Version antigua o duplicada; usar solo como referencia historica. |
| `ultima_version/Documentacion` | Fuente vigente equivalente a seguridad 2.0. |
| `ultima_version/modelo relacional` | Fuente vigente usada para `06-data/reference/`. |
| `ultima_version/modulos db/Captura.PNG` | Conservado como imagen de soporte. |
| `.git/` y `.MERGE_MSG.swp` | Ignorados. No son documentacion del producto. |

## Archivos conservados como anexos

- [SQL de referencia](../../06-data/reference/database_postgres_prj_edu_horarios.sql)
- [DBML de referencia](../../06-data/reference/database_postgres_prj_edu_horarios.dbml)
- [Imagen contexto](../../assets/images/source-zips/context.png)
- [Imagen gobernanza](../../assets/images/source-zips/governance.png)
- [Modelo relacional](../../assets/images/source-zips/modelo-relacional.png)
- [Captura modulos DB](../../assets/images/source-zips/modulos-db-captura.png)
