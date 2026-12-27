---
title: Ramas y campos
description: Cómo check sigue cada flujo alternativo de un caso de uso hasta su prueba, y cada campo de un wireframe hasta la especificación o el modelo de dominio.
edition: pro
since: "1.6"
---

# Ramas y campos

Un flujo alternativo escrito en una ficha se pierde con facilidad de camino al código. Desde
Pro 1.6, `check` sigue cada uno por su identificador, y también cada campo de los wireframes.

## Flujos alternativos { #alternative-flows }

Cada fila de la tabla "Alternative flows" de una ficha tiene un identificador como `A1` o `E1`.
Escríbelo allí donde se trate el flujo:

| Dónde | Cómo |
| --- | --- |
| Especificación | Al final de la etiqueta de la rama: `error: [no stock] A1` |
| Análisis | En la ficha o los diagramas de análisis del caso de uso |
| Diseño | En el diagrama de secuencia, por ejemplo en el `alt` |
| Implementación | En una fila de la tabla de pruebas |

En la tienda de ejemplo, los tres flujos de `createOrder()`:

```markdown title="01-requirements/use-cases/createOrder/README.md"
| ID | Starts at step | Condition | Behaviour | Ends |
| --- | --- | --- | --- | --- |
| A1 | 2 | A line exceeds stock (RN-002) | Shows which lines cannot be served | Returns to step 1 |
| A2 | 2 | Address is incomplete | Highlights missing fields | Returns to step 1 |
| A3 | 2 | The customer goes back to the basket | Creates nothing | Returns to step 1 |
```

```text title="specification.puml"
stock -[dashed]-> Basket : error: [exceeds stock] RN-002 A1
address -[dashed]-> Basket : error: [incomplete] A2
Checkout -up[dotted]-> Basket : cancel A3
```

```text title="sequence.puml"
alt A1 exceeds stock (RN-002)
```

```markdown title="04-implementation/use-cases/createOrder/README.md"
| Test | Covers | Location | Result |
| --- | --- | --- | --- |
| createOrder rejects insufficient stock | alternative flow A1, RN-002 | `test/create-order.spec.ts` | not run |
```

`check` nombra el caso de uso y el flujo o la rama que falta: una rama de fallo o de cancelación
sin identificador, un identificador que la ficha no describe, o un flujo que no llega a la
especificación, al análisis, a la secuencia o a una prueba. No se informa de una etapa cuyos
ficheros aún no existen. Cuando una especificación no nombra ninguno de los flujos de su ficha, el
caso de uso no se sigue y `check` solo da un consejo.

## Campos de los wireframes { #wireframe-fields }

Cada campo de texto y lista desplegable de un wireframe tiene que estar nombrado en la
especificación o ser un atributo del modelo de dominio. Lo demás va en una tabla de la ficha que
dice adónde va, o por qué no se guarda:

```markdown
| Field | Goes to |
| --- | --- |
| Postal code | `Address.postalCode` |
| Gift note | Printed on the parcel, not stored |
```

Un destino escrito como `Class.attribute` debe existir en el modelo de dominio.

## Gravedad { #severity }

Estos hallazgos son advertencias, así que `check --strict` falla con ellos. Un proyecto que antes
pasaba puede fallar al actualizar a Pro 1.6.

## Relacionado { #related }

[Fichas de casos de uso](use-case-cards.md) · [Panel de estado](status.md) ·
[Dibujar y revisar diagramas](../guides/render-and-check.md)
