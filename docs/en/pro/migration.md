---
title: Move from 1.x to 2.0
description: What changes in rup-flow Pro 2.0, how migrate shows and applies it to a project documented with 1.x, and what is left for you to do.
edition: pro
since: "2.0"
---

# Move from 1.x to 2.0

A project documented with 1.x keeps working with 2.0 as it is. It has no `profile`, so `check`
asks for none of the new documents. `init` does not set one, and `init --profile` refuses.
Migrate when you want the profiles.

## What breaks

| Change | What to do |
| --- | --- |
| On a new project `init` proposes a [profile](profiles.md) from its size, and a small one gets the `essential` skeleton: one file per use case and no analysis, design or implementation folder. | Pass `--profile complete` for the four cards per use case, or, on a project already set up, `migrate --profile <name> --write`; `init` refuses another profile than the configured one. |
| Some references of the skill are merged and renamed: `methodology`, `domain-model` and `analysis-design` into `requirements-to-docs`; `code-to-rup` to `code-to-docs`; `rup-to-code` and `modular-design` into `docs-to-code`. | Update your own instructions that name them. Copy the subagents of `agents/` again. |
| With a profile, `check` asks for its documents; with `--strict` their findings fail. | Fill them in, or cite an open question where the answer is not known. |

## See what would change

Commit your work first, so that you can read the change as a diff. Then run `migrate`, which
writes nothing by itself:

```console
RUP migrate
```

The report of a project with two use cases made with 1.6.1:

```text
== migrate (dry run, nothing written; add --write) ==
profile: essential (2 use cases, 0 entry points, 3 exported functions and classes and 3 source files found)
config keys set: 2
  - profile: essential
  - interface: api
documents added, to be written: 2
  - docs/rup/00-domain-model/glossary.md
  - docs/rup/01-requirements/vision.md
use cases put in one file: 2
  - addPacket: 7 files into docs/rup/01-requirements/use-cases/addPacket/README.md
  - lendPacket: 7 files into docs/rup/01-requirements/use-cases/lendPacket/README.md
example rows emptied: 0
links and paths rewritten: 2
  - docs/rup/01-requirements/README.md
  - docs/rup/05-quality/traceability.csv
left for you: 1
  - no context diagram for Member: draw it with "context <Actor>" from the use cases of each
identifiers: 2, all kept
next: review this list, then run it with --write
```

The profile is the one of `rup.config.json`, or else the one that fits the size of the project.
`--profile complete` or `--profile large` chooses another; read the list again before writing.

## Apply it

```console
RUP migrate --write
RUP render
RUP check
```

`migrate --write`:

- sets `profile`, and `interface` when it was not set: `api` for a library;
- adds the documents the profile asks for, and the traceability table and open questions if
  they were missing;
- empties the example rows that the old templates shipped;
- with `essential`, puts each use case in [one file](single-file.md): the cards of the four
  disciplines and their diagrams, with links and traceability paths rewritten;
- with `complete` or `large`, leaves the cards where they are and, coming from `essential` or
  from a project without design, adds the missing skeleton; see
  [Change the profile](profiles.md#change-the-profile).

## What is kept

- Your text. Cards are moved into sections. One change is made to the text: with `essential`,
  mentions of the diagram files that are removed, such as `specification.puml`, are rewritten to
  name the diagram and link its section. Read the diff.
- Every identifier. If one would be lost, the command stops and writes nothing.
- Files that rup-flow did not write, which stay in their folder and are listed.
- Mermaid diagrams, which stay in their own file.

Since Pro 2.1.0, names outside the [naming scheme](naming.md) are listed and not changed.
`--keep-names` records them in `naming.existing`, so that they never fail `check`. Since
Pro 2.2.0 they can be recorded at any time; see [Names the project already had](naming.md#existing).

## What is left for you

The report lists it under `left for you`:

- files that are not documents of rup-flow;
- use cases whose card has no identifier;
- actors without a context diagram, to draw with `context <Actor>`;
- going to a larger profile, the `README.md` files you changed, which are kept;
- with `essential` in a Mermaid project, a reminder that the card diagrams are PlantUML;
- with `complete` or `large`, use cases already kept in one file, which are not split.

After that, fill in the new documents: `check` lists what is empty. See
[Project documents](project-documents.md). Look at the diagrams again after `render`.

## Related

[Profiles](profiles.md) · [Update rup-flow](../releases/updating.md) ·
[Pro changelog](versions.md)
