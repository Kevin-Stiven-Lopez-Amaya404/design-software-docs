# Microservicios

> Estado: Consolidado inicial | Ultima actualizacion: 2026-06-24

Esta carpeta es el nucleo tecnico del proyecto. Documenta los servicios oficiales, sus responsabilidades, componentes, eventos, datos, dependencias y reglas de frontera.

## Documentos globales

| Archivo | Proposito |
|---|---|
| [service-catalog.md](./service-catalog.md) | Catalogo oficial de 9 servicios y 17 componentes. |
| [communication-patterns.md](./communication-patterns.md) | Patrones de comunicacion entre servicios. |
| [dependency-map.md](./dependency-map.md) | Dependencias funcionales y tecnicas. |
| [storage-and-documents.md](./storage-and-documents.md) | Manejo de evidencias, plantillas, documentos y PDFs. |
| [data-ownership-matrix.md](./data-ownership-matrix.md) | Ownership de datos por servicio. |
| [event-catalog.md](./event-catalog.md) | Eventos principales. |
| [service-boundary-rules.md](./service-boundary-rules.md) | Reglas para no mezclar responsabilidades. |
| [service-readiness-checklist.md](./service-readiness-checklist.md) | Checklist antes de implementar un servicio. |

## Servicios oficiales

| Orden | Servicio | Responsabilidad |
|---|---|---|
| 01 | `iam-service` | Identidad, autenticacion, autorizacion, roles, permisos, sesiones y auditoria de acceso. |
| 02 | `reference-data-service` | Estructura institucional y catalogos base. |
| 03 | `academic-management-service` | Programas, competencias, RAP, fichas, oferta y proyectos formativos. |
| 04 | `training-environment-service` | Ambientes, recursos, disponibilidad y restricciones. |
| 05 | `scheduling-service` | Horarios, conflictos, cambios y ejecucion real de sesiones. |
| 06 | `actors-service` | Instructores, aprendices, coordinadores y relaciones institucionales. |
| 07 | `document-service` | Evidencias, plantillas, reportes, actas y PDF. |
| 08 | `monitoring-service` | Alertas, indicadores, desviaciones y observabilidad funcional. |
| 09 | `audit-service` | Auditoria, cumplimiento, retencion y evidencia normativa. |

## Relacion con el CSV original

El CSV de 28 microservicios se conserva como insumo. La version oficial agrupa capacidades candidatas en servicios mas estables para evitar fragmentacion prematura.
