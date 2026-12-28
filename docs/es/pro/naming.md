---
title: Nombres
description: El esquema de nombres que rup-flow Pro aplica a casos de uso, actores, estados, clases y ficheros.
edition: pro
since: "1.4"
---

# Nombres

Un solo esquema cubre todos los artefactos y `RUP check` lo verifica. Un caso de uso
conserva el mismo nombre de carpeta en todas las disciplinas.

| Elemento | Regla | Ejemplo |
| --- | --- | --- |
| Caso de uso (nombre y carpeta) | camelCase en inglés, verbo en infinitivo y objeto | `createOrder`, `editOrder`, `assignOrderToCourier` |
| Lista o elemento único | El plural abre una lista y el singular un elemento | `openOrders`, `openOrder` |
| Verbos | `open`, `create`, `edit`, `delete`, `assign` / `unassign` para vincular (no `remove`); un verbo del dominio cuando dice más | `approveOrder`, `retryPayment` |
| No permitido | `manage`, `handle`, `process`, `do` o un sustantivo solo | ni `manageOrders` ni `orders` |
| Caso de uso en prosa | Con paréntesis; las carpetas, los ficheros y los identificadores de diagramas, sin ellos | `createOrder()` |
| Título | Una frase verbal en el idioma de los documentos que dice qué hace el actor. Desde Pro 2.1.0 no tiene que repetir el verbo del identificador | `Change dashboard` |
| Actor | Sustantivo singular en PascalCase, no el nombre del puesto de una persona real | `Customer`, `Warehouse` |
| Estado de contexto | UPPER_SNAKE_CASE, objeto y situación, nunca un verbo; sustantivo en plural para una lista y en singular para un elemento | `ORDERS_OPEN`, `ORDER_OPEN` |
| Extremos de una sesión, cuando el actor se identifica | Nombres fijos | `SESSION_CLOSED`, `SYSTEM_AVAILABLE` |
| Estado del ciclo de vida de una entidad | PascalCase | `InReview` |
| Estado de especificación | Quién tiene el turno o qué se muestra | `CustomerTurn`, `OrderSummary` |
| Colaboración: frontera de un actor humano | `<UseCase>View` | `CreateOrderView` |
| Colaboración: frontera de un actor humano, sin pantallas | La API `<Name>Api` o el comando `<UseCase>Command` que usa | `OrdersApi`, `IssueKeysCommand` |
| Colaboración: frontera hacia una API, un sistema o el reloj | El nombre de ese sistema | `PaymentGateway` |
| Colaboración: control | `<Entity>Controller`, en singular, compartido por los casos de uso de la entidad; `<UseCase>Controller` para un caso de uso de varias entidades o que inicia el sistema o el tiempo | `OrderController` |
| Colaboración: mensaje | Una operación en camelCase, con el verbo delante, sus parámetros y el tipo devuelto; una pregunta de sí o no se lee como tal. Lo que hace una persona puede ir en prosa | `validateLines(lines) : boolean`, `isInStock(product)` |
| Entidad y su repositorio | PascalCase en singular, la misma palabra en todas las disciplinas; `<Entity>Repository` | `Order`, `OrderRepository` |
| Ficheros | kebab-case, salvo las carpetas de casos de uso | `context-customer.puml` |
| Títulos de diagramas | `<Artifact> - <subject>` | `Context - Customer` |

Un caso de uso nombrado con `manage` no dice nada: desde Pro 2.1.0 el hallazgo indica que se divida,
un caso de uso por cada cosa que hace el actor, como `createOrder`, `editOrder` y `deleteOrder`.

## Nombres que el proyecto ya tenía { #existing }

Desde Pro 2.1.0, los nombres listados en `naming.existing` de `rup.config.json` se aceptan: sus
hallazgos nunca hacen fallar, ni siquiera con `--strict`. Renombrar sigue siendo un paso aparte y
explícito.

```json title="rup.config.json"
{ "naming": { "existing": ["manageOrders"] } }
```

[`migrate`](migration.md) lista los nombres fuera del esquema que aún no están registrados y, con
`--keep-names`, los registra. Desde Pro 2.2.0 lo hace en cualquier momento, sea cual sea la versión
que escribió la documentación.

```console
RUP migrate
RUP migrate --keep-names --write
```

Las líneas de la simulación que tratan de los nombres:

```text
names outside the naming scheme, not recorded: rename them, or add --keep-names to accept them as they are: 1
  - manageOrders
```

Desde Pro 2.2.0 los hallazgos aceptados no se imprimen entre los avisos. `check` imprime cuántos son:

```text
accepted: 1
advice: 1
  - naming.existing in rup.config.json: 1 finding(s) accepted because of its 1 name(s); they never fail, so remove a name once it is renamed or to see it fail again
```

`check --all` los lista:

```text
accepted: 1
  - use case manageOrders: "manage" says nothing: split it into one use case for each thing the actor does, such as createOrder, editOrder and deleteOrder
```

Quita un nombre cuando ya esté renombrado.

## Relacionado { #related }

[Descubrimiento de casos de uso](use-case-discovery.md) ·
[Fichas de casos de uso](use-case-cards.md)
