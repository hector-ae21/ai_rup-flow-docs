---
title: Drawing review
description: The advice check gives about rendered diagrams that are hard to read, and how to split a diagram into views.
edition: pro
since: "1.5"
---

# Drawing review

`check` measures each rendered SVG and says which diagrams are hard to read, and what to
do about each one. It reads what `render` drew, so render first.

```console
RUP render
RUP check
```

The findings are listed under `advice`, one line each:

```text
advice: 2
  - docs/rup/00-domain-model/domain-model-simple.svg: 24 elements and 23 relations: split it into views, one per package, actor or part, each with its "Not drawn: ..." note
  - docs/rup/03-design/class-diagram.svg: 108 x 2506 px is too tall for its width: use "left to right direction" or split it by package
```

Advice never fails a check, not even with `--strict`. There is no limit that stops a
diagram from being drawn.

## What it looks at

| Finding | When | Suggestion |
| --- | --- | --- |
| Too many elements or relations | More than 20 elements (25 states in a statechart) or 30 relations | Split into views |
| Too many participants or messages | A sequence with more than 8 participants or 35 messages | Split by scenario, or move a part to its own diagram with `ref` |
| Too wide for its height | Wider than 1200 px and more than 3.2 times its height | `top to bottom direction`, or split by package |
| Too tall for its width | Taller than 1500 px and more than 3.5 times its width | `left to right direction`, or split by package |
| Too large | Wider than 1900 px or taller than 2600 px | Split it, or the text shrinks until it cannot be read |
| Text cut off | A text reaches outside the image | Shorten it or break the line |
| Label over a title | A relation label is drawn over the title of a package or container | Add an empty line under the title, or change the direction |
| Texts overlapping | Two texts are drawn on top of each other | Shorten a label, change its direction or add spacing |
| Label left out | A relation label of the source is not in the image; since Pro 2.0.1 | Render again or, if it stays out, change the direction of its relation |

Sequences are not checked for proportion. Text is measured only in PlantUML output, and
wireframes are not reviewed.

Since Pro 1.6, a diagram that `index` or `status` generates gets advice only when the cards can
solve it: a package too large for its view, to be split with `package`, or an overview whose use
cases all share one package. An overview without relations that says what it leaves out is not
counted by its elements.

## What a drawing loses { #what-a-drawing-loses }

Since Pro 2.1.0, `check` and `render` also warn when the picture will not show what the source
says. These are warnings, not advice, so `check --strict` fails on them.

| Warning | Meaning |
| --- | --- |
| A label or a name is not in the SVG | A relation label, or the quoted name of an element, was not drawn as written |
| Labels run into each other or are crossed by a box | They cannot be read apart |
| One name for a package and a class | PlantUML mixes them up; rename one or give the package an alias with `as` |
| `\t` or `\n` in a namespace | It is read as a tab or a line break |
| Wireframe grid | Braces that do not match, rows of a grid with different numbers of columns, or a line read as the title |

## Views

Draw a general diagram and one view per package, actor or part, such as
`domain-model-<package>.puml`, each readable on its own. A view that leaves something out
says so:

```text
legend
  Not drawn: Address, Invoice
end legend
```

The use-case diagrams per actor that `index` generates carry this note.

The measures are no substitute for looking at the images: they do not find crossed lines
or a layout that reads badly.

## Related

[Render and check diagrams](../guides/render-and-check.md) · [Themes](themes.md) ·
[Domain model diagrams](diagrams-domain.md)
