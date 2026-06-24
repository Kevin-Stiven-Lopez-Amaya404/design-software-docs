# Autenticacion y autorizacion

## Fuente de identidad

`iam-service` es responsable de autenticar usuarios, emitir tokens, renovar sesiones, revocar accesos y validar permisos.

## Reglas

- Todo endpoint protegido requiere token valido.
- Las acciones sensibles requieren permisos explicitos.
- Los permisos deben evaluarse considerando rol, sede activa y contexto.
- Los cambios de roles/permisos deben auditarse.
- Los tokens no deben guardarse en documentacion, ejemplos reales ni commits.
- MFA se recomienda para administradores, coordinadores, auditores y operaciones criticas.

## Claims minimos sugeridos

| Claim | Uso |
|---|---|
| `sub` | Identificador del usuario. |
| `roles` | Roles asignados. |
| `permissions` | Permisos efectivos o referencia a permisos. |
| `active_site_id` | Sede activa cuando aplique. |
| `session_id` | Sesion vigente. |
| `iat` / `exp` | Emision y expiracion. |

## Auditoria

Registrar autenticaciones, fallos, cambios de permisos, revocaciones, MFA y accesos rechazados.
