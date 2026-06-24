# Riesgos

| ID | Riesgo | Impacto | Mitigacion |
|---|---|---|---|
| R-001 | Convertir la solucion en reemplazo de SOFIA Plus. | Alto | Mantener ADR-0002 y tratar fuentes maestras como integraciones autorizadas. |
| R-002 | Implementar una base compartida para todos los servicios. | Alto | Dividir ownership y prohibir acceso directo entre bases. |
| R-003 | Inventar reglas internas SENA no confirmadas. | Alto | Registrar preguntas abiertas y decisiones explicitas. |
| R-004 | Exponer datos personales en documentacion o pruebas. | Alto | Usar datos sinteticos y reglas de seguridad documental. |
| R-005 | Fragmentar demasiado los microservicios desde el MVP. | Medio | Mantener 9 servicios oficiales y diferir candidatos agénticos. |
| R-006 | No versionar plantillas/documentos PDF. | Medio | Gestionar plantillas y documentos desde `document-service`. |
| R-007 | Falta de trazabilidad entre requisitos y servicios. | Medio | Mantener `04-requirements/traceability-matrix.md`. |
