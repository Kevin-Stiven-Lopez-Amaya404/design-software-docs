# Backlog tecnico

> Estado: Consolidado inicial | Ultima actualizacion: 2026-06-24

## Prioridad alta

| ID | Tarea | Motivo | Carpeta relacionada |
|---|---|---|---|
| TB-001 | Dividir SQL/DBML de referencia por ownership de servicio. | Evitar implementar una base compartida. | `06-data`, `09-microservices` |
| TB-002 | Completar `data-model.md` por cada servicio. | Documentar tablas internas reales y referencias externas. | `09-microservices/services/*` |
| TB-003 | Definir contratos OpenAPI iniciales. | Permitir integracion sin acoplar bases. | `07-api`, `09-microservices` |
| TB-004 | Definir AsyncAPI o contrato de eventos P0. | Formalizar trazabilidad y comunicacion asincrona. | `09-microservices/event-catalog.md` |
| TB-005 | Validar roles, permisos y sedes con product owner. | Seguridad depende de reglas institucionales confirmadas. | `09-microservices/services/01-iam-service` |
| TB-006 | Definir politica de retencion documental. | Evidencias, actas y PDFs pueden contener datos sensibles. | `09-microservices/services/07-document-service`, `13-operations` |

## Prioridad media

| ID | Tarea | Motivo | Carpeta relacionada |
|---|---|---|---|
| TB-007 | Crear matriz de pantallas y permisos. | La fuente de seguridad trae pantallas utiles que deben organizarse. | `12-ux-ui` |
| TB-008 | Definir estrategia de datos anonimizados para pruebas. | Evitar datos personales reales. | `11-quality`, `06-data` |
| TB-009 | Crear diagramas C4/UML desde la arquitectura consolidada. | Facilitar explicacion del proyecto. | `08-uml`, `assets/diagrams` |
| TB-010 | Definir flujo de integracion con fuentes maestras. | No reemplazar SOFIA Plus ni inventar fuente oficial. | `05-architecture`, `15-project-control` |

## Prioridad baja

| ID | Tarea | Motivo | Carpeta relacionada |
|---|---|---|---|
| TB-011 | Evaluar servicios diferidos de ecosistema agéntico. | `model-router`, `memory`, `tool-gateway` y similares no son MVP. | `99-archive`, futuro backlog |
