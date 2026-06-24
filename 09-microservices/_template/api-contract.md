# Contrato API

## Estado

Plantilla.

## Endpoints

| Metodo | Ruta | Proposito | Permiso |
|---|---|---|---|
| `GET` | `/api/v1/resource` | Consultar recursos. | `resource:read` |

## Errores

| Codigo | Descripcion |
|---|---|
| `400` | Solicitud invalida. |
| `401` | No autenticado. |
| `403` | Sin permiso. |
| `404` | Recurso no encontrado. |
