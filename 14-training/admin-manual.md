# Manual de administrador

## Responsabilidades del administrador

- Gestionar usuarios, roles y permisos.
- Revisar sesiones y accesos.
- Configurar sedes y parametros permitidos.
- Coordinar con auditoria ante acciones sensibles.
- No cargar datos personales innecesarios.

## Operaciones principales

| Operacion | Servicio relacionado |
|---|---|
| Alta de usuario | `iam-service` |
| Asignacion de rol | `iam-service` |
| Gestion de sede activa | `iam-service`, `reference-data-service` |
| Consulta de auditoria | `audit-service` |

## Buenas practicas

- Aplicar minimo privilegio.
- Revisar permisos periodicamente.
- Usar MFA para cuentas criticas.
- No compartir credenciales.
