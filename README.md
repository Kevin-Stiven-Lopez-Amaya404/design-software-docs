# Laboratorio - Documentacion Arquitectura Proyecto SENA

Repositorio unico de documentacion para una plataforma SENA orientada a la trazabilidad de ejecucion formativa.

El proyecto no reemplaza SOFIA Plus ni pretende convertirse en fuente maestra institucional. Su objetivo es organizar y documentar una solucion modular para conocer que estaba programado, que se ejecuto realmente, que evidencias se entregaron, que avance tiene cada aprendiz o ficha, que alertas existen y que soporte documental respalda la auditoria.

## Lectura recomendada

1. [00-governance](./00-governance/) - reglas de trabajo, documentacion, Git y seguridad documental.
2. [01-context](./01-context/) - contexto institucional, alcance y glosario base.
3. [03-product](./03-product/) - vision, propuesta de valor, roadmap y backlog de producto.
4. [04-requirements](./04-requirements/) - requerimientos funcionales y no funcionales.
5. [05-architecture](./05-architecture/) - decisiones, vistas y criterios arquitectonicos.
6. [06-data](./06-data/) - modelo global de datos, diccionario y estrategia de migracion.
7. [09-microservices](./09-microservices/) - catalogo oficial de servicios, fronteras, eventos y dependencias.
8. [15-project-control](./15-project-control/) - riesgos, preguntas abiertas, dependencias y backlog tecnico.

## Estructura

| Carpeta | Proposito | Estado |
|---|---|---|
| [00-governance](./00-governance/) | Reglas de documentacion, Git, seguridad y calidad documental. | En progreso |
| [01-context](./01-context/) | Problema, alcance, contexto SENA y vocabulario compartido. | Consolidado inicial |
| [02-domain](./02-domain/) | Modelo de dominio, entidades, reglas y eventos de negocio. | Consolidado inicial |
| [03-product](./03-product/) | Vision del producto, backlog y roadmap. | Consolidado inicial |
| [04-requirements](./04-requirements/) | Requisitos funcionales, no funcionales y trazabilidad. | Consolidado inicial |
| [05-architecture](./05-architecture/) | Arquitectura, decisiones, despliegue y criterios transversales. | Consolidado inicial |
| [06-data](./06-data/) | Modelo de datos global, diccionario, SQL/DBML de referencia y migraciones. | Consolidado inicial |
| [07-api](./07-api/) | Lineamientos de API, autenticacion y contratos. | Base inicial |
| [08-uml](./08-uml/) | Indice de diagramas y referencias visuales. | Base inicial |
| [09-microservices](./09-microservices/) | Catalogo oficial de 9 servicios y 17 componentes desplegables. | Consolidado inicial |
| [10-devops](./10-devops/) | Setup local, entornos y CI/CD. | Pendiente |
| [11-quality](./11-quality/) | Estrategia de pruebas, revision y calidad. | Pendiente |
| [12-ux-ui](./12-ux-ui/) | Navegacion, pantallas, permisos y sistema visual. | Base inicial |
| [13-operations](./13-operations/) | Observabilidad, incidentes, backups y operacion. | Pendiente |
| [14-training](./14-training/) | Manuales y onboarding. | Pendiente |
| [15-project-control](./15-project-control/) | Backlog tecnico, riesgos, dependencias y preguntas abiertas. | Consolidado inicial |
| [99-archive](./99-archive/) | Inventario de fuentes ZIP, versiones antiguas e insumos historicos. | Consolidado inicial |

## Decisiones base

- El repositorio es unico; los ambientes se manejan con ramas `dev`, `qa`, `staging` y `main`.
- La documentacion no debe duplicar datos entre carpetas: lo conceptual va en `02-domain`, lo persistente global en `06-data`, y lo interno de cada servicio en `09-microservices/services/<servicio>/`.
- La arquitectura oficial baja los candidatos iniciales a 9 servicios principales y 17 componentes desplegables.
- Los microservicios no comparten tablas. La integracion se hace mediante API, eventos y contratos explicitos.
- Toda regla institucional SENA debe estar trazada a fuente, documento entregado o decision explicita.

## Fuentes analizadas

La reorganizacion se realizo a partir de estos paquetes ubicados en el escritorio:

- `informacion.zip`: vision, alcance, requerimientos, catalogo candidato de microservicios, eventos, normatividad y reglas para agentes.
- `sena-explication.zip`: explicacion de gobernanza y contexto.
- `seguridad.zip`: documentacion del modulo de seguridad, modelo relacional v1/v2 y anexos visuales.
- `trabajo-nuevo.zip`: ultima version de seguridad, SQL/DBML vigente y propuesta ejecutiva.

El inventario detallado queda en [99-archive/source-inventory/zip-analysis.md](./99-archive/source-inventory/zip-analysis.md).
