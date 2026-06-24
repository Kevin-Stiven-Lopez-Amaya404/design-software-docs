# Reglas de documentacion

> Estado: En progreso | Ultima actualizacion: 2026-06-24

## Proposito

Aqui dejo las reglas que sigo para que la documentacion sea clara, facil de navegar y sin informacion repetida. Mi objetivo es que una persona pueda abrir el repositorio y entender rapido donde esta cada cosa.

## Reglas generales

- Cada carpeta debe tener un `README.md` que explique que contiene y para que sirve.
- Cada documento debe tener un titulo principal claro.
- Uso nombres de archivo en minusculas, con guiones y extension `.md`.
- No dejo documentos vacios solo para rellenar carpetas.
- Si una fuente tiene mucha informacion, no la copio completa sin criterio: la resumo, la organizo y dejo trazabilidad del origen.
- No guardo datos personales reales, credenciales, llaves, tokens ni configuraciones sensibles.
- Si una decision cambia la arquitectura, los datos o los servicios, la registro en ADR, backlog, riesgos o preguntas abiertas.

## Donde ubico cada tema

| Si necesito documentar... | Lo ubico en... |
|---|---|
| Reglas de trabajo, Git, seguridad documental y criterios de cierre | `00-governance/` |
| Contexto, alcance, no alcance y glosario | `01-context/` |
| Entidades, reglas de negocio y eventos del dominio | `02-domain/` |
| Vision, roadmap y backlog de producto | `03-product/` |
| Requerimientos funcionales y no funcionales | `04-requirements/` |
| Arquitectura, decisiones y despliegue | `05-architecture/` |
| Datos globales, diccionario, SQL y DBML de referencia | `06-data/` |
| APIs, autenticacion y contratos | `07-api/` |
| Diagramas e imagenes de apoyo | `08-uml/` |
| Servicios, componentes, eventos, ownership y dependencias | `09-microservices/` |
| Entornos, CI/CD y preparacion tecnica | `10-devops/` |
| Pruebas, revision y criterios de calidad | `11-quality/` |
| Pantallas, navegacion y reglas visuales | `12-ux-ui/` |
| Operacion, incidentes, observabilidad y backups | `13-operations/` |
| Manuales y onboarding | `14-training/` |
| Backlog tecnico, riesgos, dependencias y preguntas abiertas | `15-project-control/` |

## Estados que uso

| Estado | Como lo entiendo |
|---|---|
| Pendiente | El archivo existe, pero todavia no tiene contenido suficiente. |
| Base inicial | Ya tiene informacion util, pero falta revisarla o ampliarla. |
| En progreso | Lo estoy trabajando activamente. |
| Consolidado inicial | Ya organice la informacion disponible y tiene una version coherente. |
| Estable | Ya fue revisado y puede tomarse como referencia principal. |
| Deprecado | Lo conservo solo como historia o referencia antigua. |

## Enlaces

- Uso enlaces relativos para conectar documentos del repositorio.
- Si muevo o renombro un archivo, reviso los enlaces que lo apuntan.
- Si creo un documento y no lo enlazo desde ningun README, queda incompleto.

## Como explico este documento

Este documento responde a la pregunta: "Como organizo la informacion para que no quede regada, repetida o dificil de entender?".
