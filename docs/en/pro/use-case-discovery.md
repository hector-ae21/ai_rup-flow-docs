---
title: Use-case discovery
description: How rup-flow Pro finds every use case before writing cards, with context diagrams, an operations table and entry-point coverage.
edition: pro
since: "1.4"
---

# Use-case discovery

A use-case set written from memory has gaps. Before it writes any card, rup-flow Pro
looks for use cases from several directions and keeps the result in files that
`RUP check` can verify.

## The steps

1. **Actors and goals.** Who or what starts an interaction and what each wants, in
   `actors.md`. External systems and the clock are actors too.
2. **One context diagram per actor.**
3. **Entity lifecycles.** Every transition of an entity is caused by a use case or a
   named automatic process. A state that nothing leads to, or that cannot be left and is
   not final, points to a missing use case.
4. **Operations table.**
5. **Events, schedules and integrations.** Events that trigger work, scheduled processes,
   webhooks, messages consumed and published, imports and exports.
6. **Contrast with the code**, when there is code.

## Context diagrams

`RUP context <Actor>` creates `01-requirements/context-<actor>.puml` and never
overwrites it. It is a statechart whose **states are the situations the system can be in
for that actor** and whose **transitions are use cases**:

```text
[*] --> ORDERS_OPEN
ORDERS_OPEN --> ORDER_DRAFT : createOrder
ORDER_DRAFT --> ORDERS_OPEN : deleteOrder
ORDERS_OPEN --> [*]
```

In each state, ask what else the actor can do, how it gets out and what happens if it
gives up. Only the entry from and the exit to `[*]` may have no use case. An included or
extending use case needs no transition. The use-case index links each actor to its
context diagram.

This is the one of the Customer in the example shop:

<div class="site-diagram" role="region" aria-label="Scrollable diagram: Context diagram of the Customer actor of the online shop: with the basket open, createOrder() leads to a placed order, and cancelOrder() to a cancelled one" tabindex="0" markdown>

![Context diagram of the Customer actor of the online shop: with the basket open, createOrder() leads to a placed order, and cancelOrder() to a cancelled one](../../assets/gallery/light/context-customer.svg#only-light){ loading=lazy }
![Context diagram of the Customer actor of the online shop: with the basket open, createOrder() leads to a placed order, and cancelOrder() to a cancelled one](../../assets/gallery/dark/context-customer.svg#only-dark){ loading=lazy }

</div>

## Operations table

`01-requirements/operations.csv` has the columns `entity,operation,use_case,reason`. Each
entity has a row for `list`, `open`, `create`, `edit` and `delete`, plus `relate` and
`unrelate` for each association. Every row names a use case or the reason for leaving the
operation out. These operations are separate use cases by default.

```csv
entity,operation,use_case,reason
Order,create,createOrder,
Order,delete,,Q-004
```

The agent does not invent a reason: it adds an open question and writes its identifier.

## Entry-point coverage

When code exists, `RUP scan --write` lists its entry points in `code-inventory.json`:
routes, commands, jobs, consumers, events, pages, standalone programs (`main.*.ts`,
`bin/*` and files that `package.json` scripts run with `node`) and typed tables that map
a job or process type to its handler.

!!! warning "The list is a heuristic"

    It is built with regular expressions. The agent completes it by reading, above all
    for dispatch built at run time and route prefixes set elsewhere. The `tools/`,
    `scripts/` and benchmark folders are left out; `--include-tooling`, or
    `"includeTooling": true` in the configuration, adds them.

### Libraries { #libraries }

Since Pro 2.0. A library has no routes or commands. When a project has no other entry point,
`scan` and `coverage` take the functions and classes that a JavaScript or TypeScript library
exports, from the modules named in `exports`, `main`, `module` or `types` of its
`package.json`; a built file is traced back to its source. A package marked `private` is not a
library, and exported types are left out.

Since Pro 2.0.1 an export of a subpath of the package is an entry point of its own, named
`subpath/name`; an export of the root keeps its bare name. Exported objects and computed
constants count too, literal strings and numbers do not. A claim by the bare name still works
when only one export has it, and `*/name` claims the export `name` of every module:

```yaml
entryPoints: "*/errorHandler"
```

Quote a value that starts with `*`. When several exports share a bare name, `check` asks for one
of them or for `*/name`.

Link each entry point to its use case in one of two places:

- the `entryPoints` key in the front matter of the requirements card, for example
  `entryPoints: POST /orders, DELETE /orders/:id`;
- a row of `05-quality/entry-points.csv`, with the columns
  `entry_point,kind,location,use_case,reason`. An entry point left out, such as a health
  check, has a reason and no use case.

```console
RUP coverage
RUP coverage --write
RUP coverage --json
```

`coverage` shows the covered, excluded and uncovered entry points. `--write` adds a row
for each uncovered one. An uncovered entry point is a missing use case, a variant of one,
or an exclusion that needs a reason.

Since Pro 2.1.0:

- A row of `entry-points.csv` whose `location` is an existing `file:line` counts as an entry point added
  by hand, for one the scan missed.
- `kind` accepts synonyms of the kinds, and a kind that is not one of them is reported.
- When a project has code and no entry point is recognized, `coverage` and `check` say that nothing is
  compared:

```text
warning: no entry point recognized in the code of src, which has 1 source file(s): nothing is compared; add a row with its file:line to entry-points.csv for each, or correct "codeRoot"
```

## What check reports

`RUP check` reports context transitions without a use case, use cases in no context
diagram, operations without a use case or a reason, uncovered entry points and names
outside the [naming scheme](naming.md). These are warnings; with `--strict` they are
errors. A reference to a use case, rule or requirement that does not exist is always an
error. A kind of finding with more than ten cases is printed once, with its count and
some examples; `--all` lists every one.

Discovery is done when `RUP check --strict` reports nothing about contexts, operations,
entry points or names, or each remaining finding is an open question.

## Related

[Names](naming.md) · [Use-case cards](use-case-cards.md) · [Code to RUP](code-to-rup.md) ·
[Command line](../reference/cli.md)
