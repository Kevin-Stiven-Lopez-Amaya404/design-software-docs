# Almacenamiento y documentos

## Responsabilidad principal

`document-service` es responsable de evidencias, plantillas, documentos generados, versiones y ciclo de vida documental.

## Reglas

- Las evidencias deben tener origen, owner, version, estado, fecha y relacion con aprendiz/ficha/RAP/proyecto cuando aplique.
- Los documentos PDF se generan de forma asincrona.
- El worker de PDF solo renderiza; no decide reglas de negocio.
- Las plantillas deben estar versionadas.
- La generacion debe auditar solicitante, payload, plantilla, version y resultado.
- No se deben almacenar documentos sensibles sin politica de retencion confirmada.

## Flujo de PDF

1. Un servicio solicita `PdfGenerationRequested`.
2. `document-service` valida plantilla y payload autorizado.
3. `pdf-renderer-worker` genera el artefacto.
4. `document-service` registra metadatos y emite `PdfGenerated`.
5. `audit-service` conserva evidencia auditable.
