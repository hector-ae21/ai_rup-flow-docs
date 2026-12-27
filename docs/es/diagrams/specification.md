---
title: Especificación de caso de uso
description: El diagrama de estados que recoge el comportamiento de un caso de uso, cómo dibujarlo y cómo leerlo.
---

# Especificación de caso de uso

La especificación es la fuente de verdad del comportamiento de un caso de uso: un diagrama
de estados de la conversación entre el actor y el sistema. La ficha describe los mismos
caminos con palabras; si divergen, gana la especificación y se corrige la ficha.

<div class="site-diagram" role="region" aria-label="Diagrama de estados UML desplazable del caso de uso createOrder()" tabindex="0" markdown>

![Diagrama de estados del caso de uso createOrder(): CustomerTurn, OrderSummary, una decisión y OrderPlaced, con el camino principal y dos caminos de error de vuelta al inicio](../../assets/gallery/free/specification.svg)

</div>

## Fuente { #source }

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

## Convenciones { #conventions }

- Un estado compuesto con el nombre del caso de uso; los estados interiores dicen de quién es el turno o qué se muestra.
- Las transiciones son los eventos de la conversación, con un `<<choice>>` por cada decisión y la condición en cada rama.
- El estilo de línea y la etiqueta marcan el camino: `-[bold]->` principal, `-[dashed]->` fallo (etiqueta `error: ...`), `-[dotted]->` cancelación (etiqueta `cancel`).
- Las condiciones y las respuestas del sistema van en notas de una o dos líneas.
- `skinparam linetype polyline`.

## Lista de comprobación { #checklist }

- El flujo principal alcanza el objetivo y cada paso tiene una respuesta del sistema.
- Cada entrada y cada precondición tienen un camino de fallo.
- Los caminos coinciden con los flujos de la ficha.

!!! pro "En Pro"

    Pro añade los wireframes de las pantallas del flujo, la colaboración de análisis y
    la secuencia de diseño del mismo caso de uso, todos enlazados desde la ficha.
    Consulta el [catálogo](index.md).
