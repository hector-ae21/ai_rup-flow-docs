---
title: Names
description: The naming scheme rup-flow Pro applies to use cases, actors, states, classes and files.
edition: pro
since: "1.4"
---

# Names

One scheme covers every artifact, and `RUP check` verifies it. A use case keeps the same
folder name in every discipline.

| Element | Rule | Example |
| --- | --- | --- |
| Use case (name and folder) | camelCase English, verb in the infinitive and object | `createOrder`, `editOrder`, `assignOrderToCourier` |
| List or single item | A plural opens a list, a singular opens one item | `openOrders`, `openOrder` |
| Verbs | `open`, `create`, `edit`, `delete`, `assign` / `unassign` to link (not `remove`); a domain verb when it says more | `approveOrder`, `retryPayment` |
| Not allowed | `manage`, `handle`, `process`, `do`, or a noun alone | not `manageOrders`, not `orders` |
| Use case in prose | With parentheses; folders, files and diagram identifiers without them | `createOrder()` |
| Title | The same phrase in the document language | `Create order` |
| Actor | Singular noun in PascalCase, not the job name of a real person | `Customer`, `Warehouse` |
| Context state | UPPER_SNAKE_CASE, object and situation, never a verb; a plural noun for a list, a singular one for an item | `ORDERS_OPEN`, `ORDER_OPEN` |
| Ends of a session, when the actor signs in | Fixed names | `SESSION_CLOSED`, `SYSTEM_AVAILABLE` |
| Entity life-cycle state | PascalCase | `InReview` |
| Specification state | Who has the turn, or what is shown | `CustomerTurn`, `OrderSummary` |
| Collaboration: boundary of a human actor | `<UseCase>View` | `CreateOrderView` |
| Collaboration: boundary of a human actor, without screens | The API `<Name>Api` or the command `<UseCase>Command` it uses | `OrdersApi`, `IssueKeysCommand` |
| Collaboration: boundary towards an API, a system or the clock | The name of that system | `PaymentGateway` |
| Collaboration: control | `<Entity>Controller`, singular, shared by the use cases of the entity; `<UseCase>Controller` for a use case of several entities or one the system or time starts | `OrderController` |
| Collaboration: message | A camelCase operation, verb first, with its parameters and the returned type; a yes/no question reads as one. What a person does may be prose | `validateLines(lines) : boolean`, `isInStock(product)` |
| Entity and its repository | Singular PascalCase, the same word in every discipline; `<Entity>Repository` | `Order`, `OrderRepository` |
| Files | kebab-case, except use-case folders | `context-customer.puml` |
| Diagram titles | `<Artifact> - <subject>` | `Context - Customer` |

In an existing project, names already in use stay. `check` reports them as warnings, and
renaming is a separate, explicit step.

## Related

[Use-case discovery](use-case-discovery.md) · [Use-case cards](use-case-cards.md)
