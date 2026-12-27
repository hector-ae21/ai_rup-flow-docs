---
title: Use-case specification
description: The statechart that holds the behaviour of a use case, how to draw it and how to read it.
---

# Use-case specification

The specification is the behaviour source of truth of a use case: a statechart
of the conversation between the actor and the system. The card describes the
same paths in words; if they diverge, the specification wins and the card is
corrected.

<div class="site-diagram" role="region" aria-label="Scrollable UML statechart of the createOrder() use case" tabindex="0" markdown>

![Statechart of the createOrder() use case: CustomerTurn, OrderSummary, a decision and OrderPlaced, with the main path and two error paths back to the start](../../assets/gallery/free/specification.svg)

</div>

## Source

```text
@startuml
!theme plain
skinparam linetype polyline
hide empty description
top to bottom direction

state "createOrder" as createOrder {
  state "CustomerTurn" as CustomerTurn
  state "OrderSummary" as OrderSummary
  state check <<choice>>
  state "OrderPlaced" as OrderPlaced

  [*] -down[bold]-> CustomerTurn
  CustomerTurn -[bold]-> OrderSummary : check out
  OrderSummary -[bold]-> check : confirm address
  check -[bold]-> OrderPlaced : [lines and address valid]
  check -up[dashed]-> CustomerTurn : error: [stock exceeded]
  check -up[dashed]-> CustomerTurn : error: [address incomplete]
  OrderPlaced -[bold]-> [*]

  note right of OrderSummary
    System: shows lines, totals
    and the address form
  end note
  note right of OrderPlaced
    System: creates the order,
    reserves stock, shows its number
  end note
}

@enduml
```

## Conventions

- A composite state named after the use case; inner states say whose turn it is or what is shown.
- Transitions are the events of the conversation, with a `<<choice>>` for each decision and the condition on every branch.
- The line style and the label mark the path: `-[bold]->` main, `-[dashed]->` failure (label `error: ...`), `-[dotted]->` cancel (label `cancel`).
- Conditions and system answers go in notes of one or two lines.
- `skinparam linetype polyline`.

## Checklist

- The main flow reaches the goal and every step has a system response.
- Every input and every precondition has a failure path.
- The paths match the flows in the card.

!!! pro "In Pro"

    Pro adds the wireframes of the screens of the flow, the analysis
    collaboration and the design sequence for the same use case, each linked from
    the card. See the [catalogue](index.md).
