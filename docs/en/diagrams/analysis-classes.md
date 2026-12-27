---
title: Analysis classes
description: The boundary, control and entity classes of the analysis discipline.
---

# Analysis classes

The first software structure derived from the use cases: what the user touches
(boundary), what coordinates (control) and what holds information (entity).

<div class="site-diagram" role="region" aria-label="Scrollable UML class diagram of the analysis classes" tabindex="0" markdown>

![Analysis classes of the online shop: the create-order view, a controller and entities](../../assets/gallery/light/analysis-classes.svg#only-light)
![Analysis classes of the online shop: the create-order view, a controller and entities](../../assets/gallery/dark/analysis-classes.svg#only-dark)

</div>

## Source

```text
@startuml
!theme plain
hide empty members
skinparam linetype polyline
top to bottom direction

class CreateOrderView <<boundary>>
class OrderController <<control>>
class Order <<entity>>
class OrderLine <<entity>>
class Product <<entity>>
class Customer <<entity>>

CreateOrderView --> OrderController
OrderController --> Order
OrderController --> Product
OrderController --> Customer
Order *-- OrderLine
OrderLine --> Product

@enduml
```

## Stereotypes

| Stereotype | Role |
| --- | --- |
| `<<boundary>>` | Interface between the actor and the system: a screen, an endpoint |
| `<<control>>` | Coordination of one use case |
| `<<entity>>` | Domain information, taken from the domain model |

## Conventions

- Arrows point down, from boundary to control to entity.
- A control class coordinates the use cases of one entity, or one use case of several.
- Entity names are the ones in the domain model.

!!! pro "In Pro"

    Pro adds one analysis collaboration per use case, with numbered messages,
    and the analysis card that links it to the requirements and the design.
