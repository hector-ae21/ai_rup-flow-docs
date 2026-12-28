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
| Title | A verb phrase in the document language that says what the actor does. Since Pro 2.1.0 it need not repeat the verb of the identifier | `Change dashboard` |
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

A use case named with `manage` says nothing: since Pro 2.1.0 the finding says to split it, one use
case for each thing the actor does, such as `createOrder`, `editOrder` and `deleteOrder`.

## Names the project already had { #existing }

Since Pro 2.1.0, the names listed in `naming.existing` of `rup.config.json` are accepted: their
findings are still printed among the warnings, and never fail, not even with `--strict`. Renaming
stays a separate, explicit step.

```json title="rup.config.json"
{ "naming": { "existing": ["manageOrders"] } }
```

For a project that has no list yet and was not written by Pro 2.1.0 or later, [`migrate`](migration.md)
lists the names outside the scheme and, with `--keep-names`, records them:

```console
RUP migrate
RUP migrate --keep-names --write
```

The lines of the dry run that concern names:

```text
names outside the naming scheme, not recorded: rename them, or add --keep-names to accept them as they are: 1
  - manageOrders
```

!!! warning "Before `index`"

    `init` and `index` record the version that wrote the documentation. Once Pro 2.1.0 has done so,
    `migrate` no longer offers the names: run `migrate --keep-names --write` first, or write
    `naming.existing` by hand.

`check` then says how many findings it accepts:

```text
advice: 2
  - naming.existing in rup.config.json: 2 finding(s) accepted because of its 1 name(s); they never fail, so remove a name once it is renamed or to see it fail again
```

Remove a name once it is renamed.

## Related

[Use-case discovery](use-case-discovery.md) · [Use-case cards](use-case-cards.md)
