# iam-service

## Responsabilidad

Gestiona identidad, autenticacion, autorizacion, roles, permisos, sesiones, MFA y auditoria de acceso.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `iam-api` | API | Login, tokens, roles, permisos, sesiones y validacion de acceso. |

## Datos propios

- usuario
- credencial
- rol
- permiso
- rol_permiso
- usuario_rol
- sesion
- refresh_token
- mfa_configuracion
- auditoria_seguridad

## No responsabilidades

- No administra perfiles academicos completos.
- No decide reglas de horarios, evidencias o avance.
- No almacena informacion curricular.

## Eventos

- `UserAuthenticated`
- `AuthenticationFailed`
- `RolePermissionChanged`
- `SessionRevoked`
