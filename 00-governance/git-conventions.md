# Convenciones de Git

> Estado: En progreso | Ultima actualizacion: 2026-06-24

## Repositorio

Trabajo con un solo repositorio documental. No necesito crear un repositorio por ambiente ni carpetas separadas para `dev`, `qa`, `staging` o `main`.

Los ambientes los manejo con ramas. Las carpetas del repositorio son para organizar informacion del proyecto, no para representar ambientes.

## Ramas principales

| Rama | Para que la uso |
|---|---|
| `dev` | Para integrar cambios que todavia estan en construccion. |
| `qa` | Para revisar contenido antes de pasarlo a una version casi final. |
| `staging` | Para validar la documentacion antes de entregarla como estable. |
| `main` | Para guardar la version estable y aprobada. |

Regla importante: no creo carpetas llamadas `dev/`, `qa/`, `staging/` ni `main/`.

## Ramas de trabajo

Cuando voy a cambiar algo, uso una rama con nombre claro. Por ejemplo:

```text
docs/contexto-producto
docs/microservices-catalog
fix/links-documentation
chore/source-inventory
```

El nombre debe ayudar a entender que estoy cambiando.

## Commits

Uso commits cortos y claros. Si puedo, sigo Conventional Commits:

```text
docs(06-data): consolidate data ownership
docs(09-microservices): add service catalog
fix(00-governance): clean markdown encoding
chore(99-archive): register zip sources
```

## Pull requests

Cuando prepare un PR, debo explicar:

- Que carpetas cambie.
- Que fuentes use.
- Si el cambio afecta arquitectura, datos, APIs o microservicios.
- Como verifique que los enlaces y la estructura siguen funcionando.

## Como explico este documento

Este documento responde a la pregunta: "Como uso Git sin duplicar ambientes ni desordenar la documentacion?".
