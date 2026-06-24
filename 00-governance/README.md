# Gobierno documental

> Estado: En progreso | Ultima actualizacion: 2026-06-24

En esta carpeta dejo las reglas que necesito para trabajar la documentacion del proyecto de forma ordenada. La idea es que cualquier persona que revise el repositorio entienda como escribo, como organizo los archivos, como uso Git y que informacion no debo subir.

Esta seccion me sirve como punto de control: antes de crear, mover o cambiar documentos, reviso estas reglas para no duplicar informacion ni dejar contenido sensible en el repositorio.

## Documentos

| Archivo | Para que lo uso |
|---|---|
| [documentation-rules.md](./documentation-rules.md) | Para saber donde va cada documento, como nombrarlo y como mantenerlo claro. |
| [git-conventions.md](./git-conventions.md) | Para manejar ramas, commits y cambios sin desordenar el repositorio. |
| [microservices-documentation.md](./microservices-documentation.md) | Para documentar servicios reales sin inventar microservicios innecesarios. |
| [security-rules.md](./security-rules.md) | Para evitar subir datos personales, credenciales o informacion sensible. |
| [definition-of-ready.md](./definition-of-ready.md) | Para saber cuando una tarea tiene suficiente contexto para empezar. |
| [definition-of-done.md](./definition-of-done.md) | Para saber cuando una tarea documental realmente queda terminada. |

## Reglas clave

- Uso este repositorio solo para documentacion del proyecto.
- No subo secretos, tokens, contrasenas, datos personales reales ni informacion sensible.
- Cada documento nuevo debe quedar enlazado desde el `README.md` de su carpeta.
- Si tomo una decision importante, la registro como ADR, riesgo, pregunta abierta o tarea del backlog.
- Uso ramas para representar ambientes; no creo carpetas llamadas `dev`, `qa`, `staging` o `main`.
- Si un contenido pertenece a otra carpeta, lo muevo a su lugar correcto en vez de duplicarlo.

## Como explico esta carpeta

Esta carpeta responde a la pregunta: "Como voy a mantener ordenada y segura la documentacion del proyecto?".
