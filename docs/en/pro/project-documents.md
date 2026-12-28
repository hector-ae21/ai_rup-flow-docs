---
title: Project documents
description: The glossary, vision, risks, iteration plan and decision log of rup-flow Pro, what each one holds and what check asks of it.
edition: pro
since: "2.0"
---

# Project documents

Besides the models and the use cases, a [profile](profiles.md) asks for a few documents about
the project as a whole. `init` writes them empty; you or the agent fill them in.

| Document | File | `essential` | `complete`, `large` |
| --- | --- | :---: | :---: |
| Vision | `01-requirements/vision.md` | Yes | Yes |
| Glossary | `00-domain-model/glossary.md` | Yes | Yes |
| Risks | `05-quality/risks.md` | | Yes |
| Iteration plan | `05-quality/iterations.md` | | Yes |
| Decision log | `05-quality/decision-log.md` | | Yes |

What is not known yet is an open question (`Q-xxx`) written where the answer belongs, not a
cell filled in to satisfy `check`. What `check` reports here is a warning, and fails with
`--strict`.

## Vision

One page at most, with four sections: `Problem`, `Users`, `Goals` and `Out of scope`. Keep
these headings.

`check` asks that no section is empty and that the page stays within 500 words.

## Glossary

| Column | Holds |
| --- | --- |
| Term | The word the project uses |
| Meaning | What it means, in one sentence |
| Avoid | Other words for the same thing, separated by commas |

`check` asks that:

- there is at least one term, and every term has a meaning;
- a term has one meaning, also compared with the dictionary of the domain model;
- the use-case cards and the domain model diagrams do not use a word listed in `Avoid`.

## Non-functional requirements

They stay in the requirements catalogue, `01-requirements/requirements.md`, with the columns
`ID`, `Quality attribute`, `Requirement`, `Measure` and `Priority`. Every profile asks, for each
`RNF-xxx` row, for a figure and for how it is measured. A row that cites an open question is
accepted.

## Risks

| Column | Holds |
| --- | --- |
| ID, Risk | An identifier such as `R-001` and what can go wrong |
| Exposure | `high`, `medium` or `low` |
| Architecture | `yes` when the risk can change the structure of the system |
| Mitigation | What is done about it |
| Use cases | The use cases it affects, by name, separated by commas |

`check` asks for at least one risk, one of the three exposures, a mitigation and use cases
that exist.

## Iteration plan

| Column | Holds |
| --- | --- |
| Iteration | Its number or name, in order of execution |
| Use cases | By name, separated by commas |
| Risks | The risk identifiers it settles |
| Done when | The condition that closes it |

The iterations that settle the highest architecture risks come first. `check` asks that:

- there is at least one iteration;
- every use case is in some iteration, and the use cases and risks named exist;
- every `high` architecture risk is in some iteration;
- an iteration does not settle a higher architecture risk than an earlier one; iterations that
  settle no architecture risk are left out of this comparison.

Since Pro 2.1.0 the `Use cases` column of both tables accepts use-case identifiers, such as `UC-001`, as
well as names.

## Decision log

`decision-log.md` has two tables. `Decisions` holds `ID`, `Date`, `Decision` and `Why`.
`Discarded` holds the ideas that were turned down, with the reason, so that they are not
proposed again. A decision that needs more than a line also gets its own file in
`05-quality/decisions/`:

```console
RUP template templates/quality/decision.md --out docs/rup/05-quality/decisions/DEC-001-storage.md
```

`check` asks for at least one decision, a reason in every row of both tables and a row for
every `DEC-xxx` file.

## Related

[Profiles](profiles.md) · [The complete documentation set](documentation-set.md) ·
[Render and check diagrams](../guides/render-and-check.md)
