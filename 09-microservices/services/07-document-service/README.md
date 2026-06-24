# document-service

## Responsabilidad

Gestiona evidencias, plantillas, documentos, versiones, generacion PDF y ciclo de vida documental.

## Componentes

| Componente | Tipo | Proposito |
|---|---|---|
| `document-api` | API | Registrar evidencias y consultar documentos. |
| `template-api` | API | Administrar plantillas versionadas. |
| `pdf-renderer-worker` | Worker | Renderizar PDF desde payload autorizado. |
| `document-lifecycle-worker` | Worker | Gestionar retencion, expiracion y estados documentales. |

## Datos propios

- evidencia
- documento
- plantilla_documento
- documento_generado
- version_documento
- solicitud_pdf

## No responsabilidades

- No decide reglas academicas de avance.
- No valida permisos por si solo; usa `iam-service`.
- No contiene logica de scheduling.

## Eventos

- `EvidenceSubmitted`
- `EvidenceValidated`
- `PdfGenerationRequested`
- `PdfGenerated`
