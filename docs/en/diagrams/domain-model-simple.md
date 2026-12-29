---
title: Simplified domain model
description: The free domain diagram, how to draw it and how to read it.
---

# Simplified domain model

The business concepts of the project and the relations between them. Attributes
and importance levels are left out; the entity dictionary carries the detail.

<div class="site-diagram" role="region" aria-label="Scrollable UML class diagram of the simplified domain model" tabindex="0" markdown>

![Simplified domain model of an online shop with Order, OrderLine, Customer, Product and Address](../../assets/gallery/free/domain-model-simple.svg)

</div>

[Open the PlantUML source](../../assets/gallery/free/sources/domain-model-simple.puml)

## How to draw it

- File `00-domain-model/domain-model-simple.puml`.
- Multiplicities on both ends of every relation, and `top to bottom direction`.
- Entities and relations only. Choose each relation by meaning: composition only
  when the part cannot live without the whole.
- Keep it to twelve entities or fewer; split before squeezing.
- Names are the business terms recorded in the entity dictionary.

## Companion documents

`00-domain-model/README.md` holds the entity dictionary (definition, key
attributes, source) and the business rules (`RN-xxx`).

!!! pro "In Pro"

    Pro draws the same model ranked by importance, with attributes,, and adds the lifecycle of the entities whose state changes
    behaviour. See the [catalogue](index.md).
