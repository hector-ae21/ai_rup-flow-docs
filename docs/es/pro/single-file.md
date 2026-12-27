---
title: Casos de uso en un solo fichero
description: Una ficha por caso de uso con sus flujos, diagramas, análisis, diseño, código y pruebas, como los guarda el perfil essential de rup-flow Pro.
edition: pro
since: "2.0"
---

# Casos de uso en un solo fichero { #single-file-use-cases }

Con el [perfil `essential`](profiles.md), un caso de uso es un fichero,
`01-requirements/use-cases/<name>/README.md`, marcado con `layout: single` en su front matter.
No hay carpetas de análisis, diseño ni implementación: la ficha tiene una sección para cada
una.

| Sección de la ficha | Contiene |
| --- | --- |
| Precondiciones, postcondiciones, flujos | Lo que hacen el actor y el sistema, y cada flujo alternativo con su identificador |
| Specification | El diagrama de estados de la conversación, y los wireframes cuando el caso de uso tiene pantallas |
| `## Analysis` | Las clases que participan y los flujos que atiende cada una |
| `## Design` | Los elementos, su destino en el código y los flujos que atiende cada uno |
| `## Implementation` | Dónde está cada elemento en el código |
| `## Tests` | Las pruebas, qué cubre cada una y su resultado |

## Diagramas dentro de la ficha { #diagrams-inside-the-card }

Cada diagrama se escribe en un bloque delimitado con su nombre: `plantuml specification`,
`wireframes`, `collaboration` o `sequence`. `render` dibuja cada bloque como `<name>.svg` junto
a la ficha, y `check` notifica un bloque sin dibujo. Para cambiar un diagrama, edita el bloque y
ejecuta `render`. Estas fichas usan PlantUML, así que a un proyecto configurado con Mermaid no se le propone
`essential`.

El [explorador](explorer.md) lista estos diagramas con los demás, y los
[flujos alternativos](flow-tracing.md) se siguen por las secciones de la ficha: escribe los
identificadores de flujo (`A1`) en sus tablas. El índice de casos de uso enlaza sus columnas de
análisis, diseño e implementación con esas secciones.

## Un ejemplo { #an-example }

Una pequeña biblioteca inventada que presta sobres de semillas a los socios de un club. No
tiene pantallas, así que `init` fija `interface` en `api`. Después:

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

La ficha tal como la escribe el comando, lista para rellenar:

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

Su diagrama de estados es un punto de partida. Mientras siga siendo la plantilla, `check` lo
dice como consejo, y también avisa cuando varias especificaciones tienen
[la misma estructura](../guides/render-and-check.md#what-the-documents-say).

## Relacionado { #related }

[Perfiles](profiles.md) · [Fichas de casos de uso](use-case-cards.md) ·
[Ramas y campos](flow-tracing.md)
