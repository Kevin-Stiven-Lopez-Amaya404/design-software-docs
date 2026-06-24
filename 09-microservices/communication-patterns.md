# Patrones de comunicacion

## Sincrono

Usar API REST para consultas o comandos que requieren respuesta inmediata.

Reglas:

- Contrato OpenAPI versionado.
- Autenticacion y autorizacion obligatoria.
- `correlation_id` en headers.
- Timeouts y manejo de errores definidos.
- No exponer estructura interna de tablas.

## Asincrono

Usar eventos para cambios de estado, auditoria, trazabilidad y procesos desacoplados.

Reglas:

- Evento con `event_id`, `event_type`, `occurred_at`, `source`, `correlation_id` y `data`.
- Consumidores idempotentes.
- Reintentos controlados.
- Dead letter queue cuando aplique.
- Versionado de payloads.

## Workers

Los workers ejecutan tareas asincronas de un servicio padre. No deben convertirse en duenos de dominio.

Ejemplos:

- `pdf-renderer-worker` renderiza PDF para `document-service`.
- `conflict-validator-worker` evalua conflictos para `scheduling-service`.
- `alert-worker` procesa desviaciones para `monitoring-service`.
