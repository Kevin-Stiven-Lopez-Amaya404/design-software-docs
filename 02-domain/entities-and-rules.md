# Entidades y reglas de negocio

## Entidades principales

| Entidad | Regla clave |
|---|---|
| Regional | Agrupa centros de formacion. No debe duplicarse como texto libre en sedes. |
| Centro de formacion | Pertenece a una regional y agrupa sedes. |
| Sede | Ancla territorial para usuarios, ambientes, fichas y permisos. |
| Usuario | Identidad de acceso; no equivale necesariamente al perfil academico del actor. |
| Rol y permiso | Definen autorizacion; todo cambio debe auditarse. |
| Instructor | Puede tener competencias, disponibilidad y restricciones. |
| Aprendiz | Se relaciona con una o varias fichas segun reglas confirmadas. |
| Programa | Agrupa competencias, RAP y estructura curricular. |
| Ficha | Cohorte de aprendices asociada a oferta formativa. |
| Ambiente | Recurso fisico o virtual con capacidad, tipo y disponibilidad. |
| Horario | Programacion planificada que debe validarse contra conflictos. |
| Sesion ejecutada | Registro de lo realmente ocurrido frente a lo programado. |
| Evidencia | Soporte verificable asociado a aprendiz, RAP, ficha o proyecto. |
| Proyecto formativo | Agrupa hitos, entregables, evidencias y dependencias. |
| Alerta | Senal de desviacion, riesgo o incumplimiento. |
| Auditoria | Registro de accion sensible o evidencia de cumplimiento. |

## Reglas base

- Un usuario no debe acceder a informacion fuera de sus roles, permisos y sedes autorizadas.
- Un horario no debe asignar un mismo instructor o ambiente a dos sesiones incompatibles.
- Una evidencia debe conservar origen, version, fecha y relacion con el proceso formativo.
- Un reporte PDF debe generarse desde plantilla versionada y payload autorizado.
- Un proyecto formativo puede tener dependencias, hitos y entregables; estas reglas deben validarse con el product owner.
- El avance no debe calcularse desde una sola senal; debe considerar sesiones, evidencias, RAP, ficha y proyecto cuando aplique.
- Las fuentes maestras externas no se reemplazan; se referencian o sincronizan bajo contrato.
