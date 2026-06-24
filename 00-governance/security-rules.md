# Seguridad documental

> Estado: En progreso | Ultima actualizacion: 2026-06-24

## Regla principal

En este repositorio no debo subir secretos, credenciales, tokens, llaves privadas, datos personales reales ni informacion sensible de infraestructura.

La documentacion debe explicar el sistema, no exponer informacion que pueda comprometer a personas, cuentas, servicios o ambientes.

## No debo subir

- Contrasenas, hashes reales, tokens o llaves.
- Datos personales reales de aprendices, instructores, funcionarios o usuarios.
- URLs privadas que incluyan credenciales.
- Capturas con informacion sensible visible.
- Dumps de bases de datos reales.
- Archivos `.env` con valores reales.
- Informacion interna de infraestructura que no sea necesaria para explicar la arquitectura.

## Si puedo subir

- Datos sinteticos o anonimizados.
- Diagramas sin informacion sensible.
- Ejemplos de configuracion con valores ficticios.
- Referencias a politicas, decisiones o reglas sin exponer secretos.
- Descripciones conceptuales de seguridad, roles, permisos y auditoria.

## Datos personales

Si necesito hablar de datos personales, lo hago de forma conceptual. No escribo nombres, documentos, correos, telefonos ni datos reales.

Antes de implementar almacenamiento de evidencias, reportes o actas, debo validar politica de retencion, minimizacion y acceso.

## Si encuentro informacion sensible

1. Detengo la difusion del archivo.
2. Quito o anonimizo el contenido sensible.
3. Registro el incidente o la correccion.
4. Si habia credenciales reales, deben rotarse.
5. Si el repositorio ya estaba versionado, reviso si el dato quedo en historial.

## Como explico este documento

Este documento responde a la pregunta: "Que informacion no debo dejar expuesta en la documentacion?".
