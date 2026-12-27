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
| Título | La misma frase en el idioma de los documentos | `Create order` |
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

En un proyecto existente, los nombres que ya se usan se quedan. `check` los señala como
avisos, y renombrar es un paso aparte y explícito.

## Relacionado { #related }

[Descubrimiento de casos de uso](use-case-discovery.md) ·
[Fichas de casos de uso](use-case-cards.md)
