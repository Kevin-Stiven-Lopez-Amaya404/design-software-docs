# Observabilidad

## Objetivo

Permitir seguimiento tecnico y funcional de la plataforma.

## Senales minimas

- Logs estructurados por servicio.
- Trazas con `correlation_id`.
- Metricas de latencia, errores y disponibilidad.
- Eventos de negocio relevantes.
- Alertas por conflictos, fallos de workers, errores de PDF y desviaciones.

## Servicios con foco especial

- `scheduling-service`: conflictos, cambios y ejecucion real.
- `document-service`: cola de PDF, errores de plantilla y documentos generados.
- `monitoring-service`: alertas e indicadores.
- `audit-service`: eventos auditables y retencion.
