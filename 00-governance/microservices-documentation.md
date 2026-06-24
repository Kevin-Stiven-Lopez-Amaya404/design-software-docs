# Documentacion de microservicios

> Estado: En progreso | Ultima actualizacion: 2026-06-24

Aqui dejo la forma correcta de documentar los microservicios del proyecto. La idea es no crear servicios por crear, sino mantener una estructura clara, justificada y facil de explicar.

## Regla principal

La arquitectura oficial del proyecto queda organizada en 9 servicios principales y 17 componentes desplegables.

No debo crear servicios adicionales solo porque aparezcan en un CSV, en una idea inicial o en una propuesta futura. Si aparece una nueva necesidad, primero debo justificarla.

## Si necesito agregar un servicio nuevo

Un servicio fuera de la lista oficial solo se puede agregar si existe una de estas justificaciones:

- una ADR en `05-architecture/decisions/records/`;
- una decision resuelta en `15-project-control/open-questions.md`;
- una actualizacion clara de `09-microservices/service-catalog.md`.

Sin esa justificacion, no creo la carpeta del servicio.

## Ubicacion

Documento cada servicio oficial en esta ruta:

```text
09-microservices/services/<orden>-<nombre-servicio>/
```

Ejemplo:

```text
09-microservices/services/05-scheduling-service/
```

## Que debe tener cada servicio

| Elemento | Que explico ahi |
|---|---|
| `README.md` | Responsabilidad, componentes, datos propios, limites y eventos. |
| `data-model.md` | Modelo de datos interno cuando ya este definido. |
| `events.md` | Eventos que publica y eventos que consume. |
| `runbook.md` | Operacion, despliegue, variables y recuperacion cuando exista implementacion. |
| `decisions.md` | Decisiones propias del servicio que no necesiten ADR global. |
| `components/<componente>/contract.md` | Contrato del componente desplegable. |

## Reglas de frontera

- No documento acceso directo a tablas de otros servicios.
- No duplico ownership de datos.
- No convierto workers en servicios de negocio.
- No muevo reglas de dominio a infraestructura.
- No uso datos personales reales en ejemplos.

## Flujo cuando cambio un servicio

1. Reviso `09-microservices/service-catalog.md`.
2. Confirmo si el cambio afecta datos, eventos, API o dependencias.
3. Actualizo el `README.md` del servicio.
4. Si aplica, actualizo:
   - `data-ownership-matrix.md`;
   - `event-catalog.md`;
   - `dependency-map.md`;
   - `service-boundary-rules.md`.
5. Si queda una duda o riesgo, lo registro en `15-project-control/`.

## Criterio de cierre

Un servicio queda documentalmente listo cuando cumple el checklist de [service-readiness-checklist.md](../09-microservices/service-readiness-checklist.md).

## Como explico este documento

Este documento responde a la pregunta: "Como documento microservicios sin inventar servicios innecesarios ni mezclar responsabilidades?".
