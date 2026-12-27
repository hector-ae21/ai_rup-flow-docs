---
title: Branches and fields
description: How check follows every alternative flow of a use case to its test, and every wireframe input to the specification or the domain model.
edition: pro
since: "1.6"
---

# Branches and fields

An alternative flow written in a card is easy to lose on the way to the code. Since Pro 1.6,
`check` follows each one by its id, and each input of the wireframes too.

## Alternative flows

Each row of the "Alternative flows" table of a card has an id such as `A1` or `E1`. Write it
wherever the flow is handled:

| Where | How |
| --- | --- |
| Specification | At the end of the label of the branch: `error: [no stock] A1` |
| Analysis | In the use case's analysis card or diagrams |
| Design | In the sequence diagram, for example in the `alt` |
| Implementation | In a row of the tests table |

In the example shop, the three flows of `createOrder()`:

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

`check` names the use case and the flow or branch that is missing: a failure or cancel branch
without an id, an id that the card does not describe, or a flow that does not reach the
specification, the analysis, the sequence or a test. A stage whose files do not exist yet is not
reported. When a specification names none of the flows of its card, the use case is not followed
and `check` only gives advice.

## Wireframe fields

Every text field and drop list of a wireframe has to be named by the specification or be an
attribute of the domain model. Anything else goes in a table of the card that says where it goes,
or why it is not stored:

```markdown
| Field | Goes to |
| --- | --- |
| Postal code | `Address.postalCode` |
| Gift note | Printed on the parcel, not stored |
```

A target written as `Class.attribute` must exist in the domain model.

## Severity

These findings are warnings, so `check --strict` fails on them. A project that passed before may
fail after upgrading to Pro 1.6.

## Related

[Use-case cards](use-case-cards.md) · [Status panel](status.md) ·
[Render and check diagrams](../guides/render-and-check.md)
