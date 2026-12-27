---
title: Analysis and design diagrams
description: The analysis classes, collaboration, design classes, sequence, data model, components and deployment diagrams of rup-flow Pro.
edition: pro
since: "1.0"
---

# Analysis and design diagrams

## Analysis classes

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Analysis classes of the online shop with their symbols: four views in the View box, OrderController and ValidateStockController in Control, and Order, Product and Address in Model, with a legend saying that Customer and OrderLine are not drawn" tabindex="0" markdown>

![Analysis classes of the online shop with their symbols: four views in the View box, OrderController and ValidateStockController in Control, and Order, Product and Address in Model, with a legend saying that Customer and OrderLine are not drawn](../../assets/gallery/light/analysis-classes.svg#only-light){ loading=lazy }
![Analysis classes of the online shop with their symbols: four views in the View box, OrderController and ValidateStockController in Control, and Order, Product and Address in Model, with a legend saying that Customer and OrderLine are not drawn](../../assets/gallery/dark/analysis-classes.svg#only-dark){ loading=lazy }

</div>

Pro draws the analysis classes with the same symbols and layer boxes as the collaborations. There is no limit of elements: a large model gets a general diagram and one view per package, actor or part, and a view that leaves something out says so in a "Not drawn: ..." legend.

## Analysis collaboration

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Collaboration of the createOrder() use case in the Ordering package: the Customer, CreateOrderView in the View box, OrderController and ValidateStockController in Control, and Order, Product and Address in Model, with six numbered messages" tabindex="0" markdown>

![Collaboration of the createOrder() use case in the Ordering package: the Customer, CreateOrderView in the View box, OrderController and ValidateStockController in Control, and Order, Product and Address in Model, with six numbered messages](../../assets/gallery/light/collaboration.svg#only-light){ loading=lazy }
![Collaboration of the createOrder() use case in the Ordering package: the Customer, CreateOrderView in the View box, OrderController and ValidateStockController in Control, and Order, Product and Address in Model, with six numbered messages](../../assets/gallery/dark/collaboration.svg#only-dark){ loading=lazy }

</div>

One per use case: the actor, the boundary used, the control that coordinates and the entities touched, with numbered messages. Each class is drawn with its boundary, control or entity symbol, in one colored box per layer inside the package of the use case. An external system, such as another service, a database or the clock, goes in its own box, External systems. Boundaries talk only to controls; entities never call upward.

## Design classes

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Design classes of createOrder() grouped in the api, application, domain and persistence packages, with a legend that says what is not drawn" tabindex="0" markdown>

![Design classes of createOrder() grouped in the api, application, domain and persistence packages, with a legend that says what is not drawn](../../assets/gallery/light/design-classes.svg#only-light){ loading=lazy }
![Design classes of createOrder() grouped in the api, application, domain and persistence packages, with a legend that says what is not drawn](../../assets/gallery/dark/design-classes.svg#only-dark){ loading=lazy }

</div>

Packages by layer or feature, as recorded in a decision, with the operations each class exposes. Interfaces appear where a dependency must be inverted.

## Design sequence

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Sequence of createOrder(): an incomplete address answers 422; otherwise a transaction starts, each line is locked in a loop, exceeding the stock answers 409 and enough stock saves the order and answers 201; the branches carry the ids A1 and A2 and a note says that A3 sends nothing" tabindex="0" markdown>

![Sequence of createOrder(): an incomplete address answers 422; otherwise a transaction starts, each line is locked in a loop, exceeding the stock answers 409 and enough stock saves the order and answers 201; the branches carry the ids A1 and A2 and a note says that A3 sends nothing](../../assets/gallery/light/sequence.svg#only-light){ loading=lazy }
![Sequence of createOrder(): an incomplete address answers 422; otherwise a transaction starts, each line is locked in a loop, exceeding the stock answers 409 and enough stock saves the order and answers 201; the branches carry the ids A1 and A2 and a note says that A3 sends nothing](../../assets/gallery/dark/sequence.svg#only-dark){ loading=lazy }

</div>

Messages between concrete design elements. Branches and repetitions of the specification are `alt`, `opt` and `loop` blocks, every error it names appears, and a note marks the transaction boundary. It must follow the same paths as the specification.

## Data model

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Data model with the order, order_line and product tables, their keys and foreign keys" tabindex="0" markdown>

![Data model with the order, order_line and product tables, their keys and foreign keys](../../assets/gallery/light/data-model.svg#only-light){ loading=lazy }
![Data model with the order, order_line and product tables, their keys and foreign keys](../../assets/gallery/dark/data-model.svg#only-dark){ loading=lazy }

</div>

Tables or collections with keys, relations and constraints, mapped from the entities and listed with that mapping. Lines are drawn for foreign keys only.

## Components

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Components grouped by layer with the interfaces they provide and require" tabindex="0" markdown>

![Components grouped by layer with the interfaces they provide and require](../../assets/gallery/light/components.svg#only-light){ loading=lazy }
![Components grouped by layer with the interfaces they provide and require](../../assets/gallery/dark/components.svg#only-dark){ loading=lazy }

</div>

Components grouped by layer, the interfaces they provide and require, and which component implements each interface. Dependencies point at interfaces, not at implementations.

## Deployment

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Deployment of the application node and the database" tabindex="0" markdown>

![Deployment of the application node and the database](../../assets/gallery/light/deployment.svg#only-light){ loading=lazy }
![Deployment of the application node and the database](../../assets/gallery/dark/deployment.svg#only-dark){ loading=lazy }

</div>

Nodes, containers, external systems and the protocols on the links.

## Related

[The complete documentation set](documentation-set.md) · [RUP to code](rup-to-code.md)
