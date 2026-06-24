# Reglas de frontera de servicios

1. Un servicio no accede directamente a la base de datos de otro servicio.
2. Un worker no se convierte en owner de datos de dominio.
3. `iam-service` controla acceso, pero no administra perfiles academicos completos.
4. `reference-data-service` administra catalogos, no procesos transaccionales.
5. `academic-management-service` administra estructura academica, no ejecucion real de sesiones.
6. `scheduling-service` administra programacion y ejecucion, no diseno curricular.
7. `document-service` administra evidencias y documentos, no calcula avance oficial por si solo.
8. `monitoring-service` calcula alertas e indicadores desde eventos, no reemplaza fuentes de verdad.
9. `audit-service` conserva evidencia de cumplimiento, no corrige datos de negocio.
10. Toda integracion con fuentes externas debe tener contrato, owner, frecuencia y politica de error.
