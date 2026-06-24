# Vista general de arquitectura

## Estilo

La solucion se documenta como una arquitectura modular basada en microservicios. Cada servicio es responsable de un bounded context, expone contratos propios y conserva su modelo de datos interno.

## Servicios oficiales

La arquitectura final consolida los insumos iniciales en 9 servicios principales:

1. `iam-service`
2. `reference-data-service`
3. `academic-management-service`
4. `training-environment-service`
5. `scheduling-service`
6. `actors-service`
7. `document-service`
8. `monitoring-service`
9. `audit-service`

El detalle esta en [09-microservices/service-catalog.md](../09-microservices/service-catalog.md).

## Reglas arquitectonicas

- Cada servicio tiene base de datos propia o esquema aislado segun la implementacion elegida.
- Ningun servicio consulta tablas internas de otro servicio.
- La comunicacion entre servicios ocurre por API, evento o contrato explicito.
- Los workers no son servicios de negocio independientes si solo ejecutan tareas de un servicio padre.
- El PDF worker no contiene logica de negocio; renderiza documentos desde plantillas y payloads autorizados.
- El motor de scheduling valida conflictos, pero no se vuelve dueno de todos los datos academicos.
- La auditoria es transversal, pero el servicio de auditoria no reemplaza la responsabilidad local de emitir eventos auditables.

## Lectura de anexos

Los archivos SQL y DBML en `06-data/reference/` son una referencia de modelado tomada de los ZIP. Sirven para entender entidades y relaciones, pero deben ser separados por ownership antes de implementarse en microservicios.
