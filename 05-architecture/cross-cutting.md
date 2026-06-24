# Criterios transversales

## Seguridad

- Autenticacion centralizada en `iam-service`.
- Autorizacion por rol, permiso, sede activa y contexto.
- MFA recomendado para administradores, coordinadores y acciones sensibles.
- Secretos fuera del repositorio y fuera de documentos Markdown.
- Minimo privilegio para usuarios, servicios, workers y agentes.

## Auditoria

- Toda accion sensible debe registrar actor, fecha, servicio, recurso, resultado y correlation ID.
- Los eventos de auditoria deben permitir reconstruir cambios relevantes.
- La generacion documental debe guardar plantilla, version, solicitante, payload autorizado y salida generada.

## Observabilidad

- Logs estructurados por servicio.
- Metricas de latencia, errores, colas, conflictos, documentos generados y eventos procesados.
- Trazas distribuidas con `correlation_id`.
- Alertas por desviaciones operativas y fallos tecnicos.

## Eventos

Formato minimo esperado:

```json
{
  "event_id": "uuid",
  "event_type": "SchedulePlanned",
  "occurred_at": "2026-06-24T00:00:00Z",
  "source": "scheduling-service",
  "correlation_id": "uuid",
  "actor_id": "uuid",
  "data": {}
}
```

## Datos personales

- Capturar solo datos necesarios.
- Evitar datos reales en documentacion, pruebas o ejemplos.
- Definir retencion documental antes de almacenar evidencias o actas reales.
- Validar politica SENA de proteccion de datos personales y normativa colombiana aplicable.
