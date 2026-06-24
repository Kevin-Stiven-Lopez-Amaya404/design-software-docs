# Estrategia de migracion de datos

## Criterio principal

El modelo SQL/DBML de referencia no debe migrarse como una sola base compartida. Primero se debe dividir por ownership de servicio y despues definir migraciones independientes.

## Fases

### Fase 1 - Inventario y clasificacion

- Identificar tablas del modelo relacional de referencia.
- Clasificar cada tabla por owner de servicio.
- Marcar tablas compartidas, catalogos, snapshots y referencias externas.
- Separar datos personales y datos sensibles.

### Fase 2 - Contratos de datos

- Definir IDs publicos que otros servicios pueden referenciar.
- Definir eventos que notifican cambios.
- Definir snapshots minimos para auditoria.
- Evitar dependencias por join o acceso directo a tablas.

### Fase 3 - Migraciones por servicio

- Crear migraciones independientes por servicio.
- Versionar scripts en el repositorio de implementacion correspondiente.
- Validar orden de despliegue por dependencias.
- Mantener rollback o estrategia de compensacion cuando aplique.

### Fase 4 - Validacion

- Validar integridad referencial local.
- Validar contratos API/evento.
- Ejecutar pruebas de migracion con datos anonimizados.
- Revisar cumplimiento de proteccion de datos.

## Reglas

- Ningun script debe incluir datos personales reales.
- Las semillas deben ser anonimas o sinteticas.
- Los cambios de schema deben tener descripcion, responsable, fecha y motivo.
- Una migracion que afecte eventos o contratos debe actualizar `09-microservices/event-catalog.md` y contratos relacionados.
- Las migraciones sensibles deben quedar auditadas en `15-project-control/technical-backlog.md` o en una decision ADR.
