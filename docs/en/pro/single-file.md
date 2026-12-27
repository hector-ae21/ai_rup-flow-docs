---
title: Single-file use cases
description: One card per use case with its flows, diagrams, analysis, design, code and tests, the way the essential profile of rup-flow Pro keeps them.
edition: pro
since: "2.0"
---

# Single-file use cases

With the [`essential` profile](profiles.md), a use case is one file,
`01-requirements/use-cases/<name>/README.md`, marked with `layout: single` in its front
matter. There is no analysis, design or implementation folder: the card has a section for
each.

| Section of the card | Holds |
| --- | --- |
| Preconditions, postconditions, flows | What the actor and the system do, and every alternative flow with its id |
| Specification | The statechart of the conversation, and the wireframes when the use case has screens |
| `## Analysis` | The classes that take part, the flows each handles |
| `## Design` | The elements, their code targets, the flows each handles |
| `## Implementation` | Where each element is in the code |
| `## Tests` | The tests, what each covers and its result |

## Diagrams inside the card

A diagram is written in a fenced block named after it: `plantuml specification`, `wireframes`,
`collaboration` or `sequence`. `render` draws each block as `<name>.svg` beside the card, and
`check` reports a block that has no drawing. To change a diagram, edit the block and run
`render`. These cards use PlantUML, so a project set to Mermaid is not proposed `essential`.

The [explorer](explorer.md) lists these diagrams with the others, and the
[alternative flows](flow-tracing.md) are followed through the sections of the card: write the
flow ids (`A1`) in their tables. The use-case index links its analysis, design and
implementation columns to those sections.

## An example

A small invented library that lends seed packets to the members of a club. It has no screens,
so `init` sets `interface` to `api`. Then:

```console
RUP new use-case lendPacket --title "Lend a packet" --actor Member --package Lending --goal "Take seeds home and be recorded as their borrower"
```

```text
== new use-case ==
id: UC-001
created: 1
  - docs/rup/01-requirements/use-cases/lendPacket/README.md
skipped: 0
index: 1 use case(s), 1 diagram source(s)
```

The card as the command writes it, ready to be filled in:

??? example "01-requirements/use-cases/lendPacket/README.md"

    ````markdown
    ---
    id: UC-001
    name: lendPacket
    title: Lend a packet
    actor: Member
    package: Lending
    status: draft
    origin: requirements
    sourceOfTruth: model
    requirement:
    layout: single
    includes:
    extends:
    entryPoints:
    interface:
    ---

    # UC-001 Lend a packet

    Goal: Take seeds home and be recorded as their borrower

    ## Preconditions

    -

    ## Postconditions

    - Success:
    - Failure:

    ## Main flow

    | Step | Actor | System |
    | --- | --- | --- |
    | 1 | | |

    ## Alternative flows

    | ID | Starts at step | Condition | Behaviour | Ends |
    | --- | --- | --- | --- | --- |
    | A1 | | | | |

    ## Specification

    ![Specification](./specification.svg)

    ```plantuml specification
    @startuml
    !theme plain
    skinparam linetype polyline
    hide empty description
    top to bottom direction

    state "lendPacket" as lendPacket {
      state "MemberTurn" as ActorTurn
      state check <<choice>>
      state "Result" as Result

      [*] -down[bold]-> ActorTurn : open
      ActorTurn -down[bold]-> check : submit
      check -down[bold]-> Result : [valid]
      check -up[dashed]-> ActorTurn : error: [invalid] A1
      Result -down[bold]-> [*]
    }

    @enduml
    ```

    ## Analysis

    | Class | Stereotype | Handles | Flows |
    | --- | --- | --- | --- |
    | | | | |

    ## Design

    | Element | Kind | Code target | Flows |
    | --- | --- | --- | --- |
    | | | | |

    ## Implementation

    | Element | Location | Verified |
    | --- | --- | --- |
    | | | |

    ## Tests

    | Test | Covers | Location | Result |
    | --- | --- | --- | --- |
    | | | | |
    ````

The statechart in it is a starting point. While it still is the template, `check` says so as
advice, and it also says when several specifications have
[the same structure](../guides/render-and-check.md#what-the-documents-say).

## Related

[Profiles](profiles.md) · [Use-case cards](use-case-cards.md) ·
[Branches and fields](flow-tracing.md)
