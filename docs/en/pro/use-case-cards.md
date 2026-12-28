---
title: Use-case cards
description: The cards of a use case in rup-flow Pro, four or a single file, and how they link to each other.
edition: pro
since: "1.0"
---

# Use-case cards

In the free edition a use case has one card, the requirements card. In Pro it has one
card per discipline, so the story of a use case can be followed from the requirement to
the test.

| Card | Folder | Holds |
| --- | --- | --- |
| Requirements | `01-requirements/use-cases/<name>` | Actor, goal, flows, rules, specification, wireframes |
| Analysis | `02-analysis/use-cases/<name>` | Participating classes with one responsibility each, collaboration |
| Design | `03-design/use-cases/<name>` | The elements that realize it, sequence, failure path |
| Implementation | `04-implementation/use-cases/<name>` | Code locations, tests table |

Since Pro 2.0 this is the layout of the `complete` and `large` [profiles](profiles.md); with
`essential`, a use case is [one file](single-file.md).

`RUP new use-case <name>` creates all four, assigns the next identifier, adds the row to
the traceability table and refreshes the index.

## Many use cases at once { #many-use-cases-at-once }

Since Pro 1.6.

```console
RUP new use-cases --from docs/rup/01-requirements/operations.csv
```

`operations.csv` works as it is: each use case in its `use_case` column gets its cards, and the
entity becomes the package. A table of your own needs a `use_case` or `name` column and may add
`title`, `actor`, `package`, `goal`, `requirement`, `includes`, `extends` and `interface`, with
several names in a cell separated by `;`.

```csv
name,title,actor,package
createOrder,Create order,Customer,Ordering
shipOrder,Ship order,Warehouse,Fulfilment
```

A use case that already has a card is left as it is.

## Interface { #interface }

Since Pro 1.6, `interface` says how the system is reached: `screens` (the default), `api` or
`commands`, several separated by commas. It is set in the
[configuration](../configuration/index.md), and a card, or `--interface` when creating it,
overrides it. Without `screens` there are no wireframes, and the boundary of a human actor is the
API or command, such as `OrderingApi` or `CreateOrderCommand`.

## One navigation table

Every card of a use case starts with the same table, so you move between disciplines
without hunting for files:

```text
| Overview | Requirements | Analysis | Design | Implementation | Tests |
```

The current discipline is bold, the others are links, Overview opens the general
use-case diagram and Tests opens the tests table of the implementation card. The table
is generated; do not retype it.

## The index

The requirements README holds, between `use-cases:start` / `use-cases:end` markers, a generated table
with the identifier, use case, actors, package, requirement, links to the three
realization cards and the status. Below it are the use-case diagrams: one general
diagram, and one per actor when there are several. Since Pro 1.4 it also links each actor
to its [context diagram](use-case-discovery.md#context-diagrams), states how many use
cases and actors it holds, and a card claims its [entry points](use-case-discovery.md#entry-point-coverage)
with the `entryPoints` key. `RUP index` regenerates all of it
after a card's front matter changes, and `check` warns when it is stale.

## Front matter that drives the diagrams

| Key | Effect |
| --- | --- |
| `actor` | Comma separated; each actor is drawn outside the system boundary |
| `package` | Groups related use cases inside the boundary |
| `includes`, `extends` | Drawn as `<<include>>` and `<<extend>>` relations |

An actor is not linked to a use case it reaches through another of its own: one that another
includes, or one that extends another. Every actor keeps at least one link. Since Pro 2.0.1.

## Checklist before marking `reviewed`

- The main flow reaches the goal and each step has a system response.
- Failure and alternative paths exist for each input and precondition.
- Entities, attributes and rules referenced exist in the domain model.
- With screens, the wireframes cover the fields of the flow.
- The row exists in the traceability table.
