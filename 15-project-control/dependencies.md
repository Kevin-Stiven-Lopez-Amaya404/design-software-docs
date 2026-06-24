# Dependencias

## Dependencias de negocio

| Dependencia | Responsable por confirmar | Impacto |
|---|---|---|
| Fuente maestra de fichas, aprendices, instructores y programas | Product owner / SENA | Define integracion y ownership local. |
| Politica de proteccion de datos personales | Seguridad / juridico | Define minimizacion, permisos y retencion. |
| Politica documental y retencion de evidencias | Gestion documental | Define ciclo de vida de PDFs, actas y soportes. |
| Estados oficiales de proyectos formativos | Area academica | Define workflow y reportes. |

## Dependencias tecnicas

| Dependencia | Impacto |
|---|---|
| Contratos OpenAPI por servicio | Necesarios para integracion sin acoplar bases. |
| Catalogo de eventos | Necesario para monitoreo, auditoria y trazabilidad. |
| Estrategia de migracion por servicio | Necesaria para pasar del SQL de referencia a microservicios. |
| Observabilidad | Necesaria para operar workflows, workers y errores. |
