---
title: Profiles
description: The three sizes rup-flow Pro documents a project at, essential, complete and large, what each one writes and checks, and how to choose and change it.
edition: pro
since: "2.0"
---

# Profiles

A profile says how much documentation a project gets. It is the `profile` key of
`rup.config.json`: `essential`, `complete` or `large`. It decides what `init` writes, what
`new use-case` writes and which documents `check` asks for.

## Which one to choose

| Profile | Choose it when | What you give up or take on |
| --- | --- | --- |
| `essential` | One person or a small team keeps a small tool or library, and the point is to have its behavior written and checked | One file per use case. No project-wide analysis, design or deployment models, no risks, plan or decision log |
| `complete` | A product that several people change, where analysis and design are discussed before the code | Four cards per use case, plus risks, an iteration plan and a decision log to keep up to date |
| `large` | A system with several subsystems, where the question is which part owns each use case | Everything in `complete`, and a context diagram per actor, a package per use case and every package in the component diagram |

The size is only a first guide. A small system with real risks, or one whose decisions have to
be explained to others, is better documented as `complete`.

## The limits `init` uses

On a new project `init` proposes a profile from three figures: the use-case cards, the entry
points of the code and the source files under `codeRoot`.

| Proposal | Use cases | Entry points | Source files |
| --- | --- | --- | --- |
| `large`, when any figure reaches it | 30 or more | 50 or more | 400 or more |
| `essential`, when all figures stay within it | 8 or fewer | 8 or fewer | from 1 to 100 |
| `complete` | every other case | | |

- A project with no code and few cards gives no sign of being small, so the proposal is
  `complete`.
- Tests, documentation, examples, dependencies and build folders are not counted.
- The exported functions of a [library](use-case-discovery.md#libraries) do not count as entry
  points here. A library with many exports and few files is proposed as `essential`; choose
  `complete` yourself if that is too little.

The report says why:

```console
RUP init
```

```text
== init ==
profile: essential (0 use cases, 0 entry points and 3 source files found); change "profile" in rup.config.json to choose another
```

`RUP scan` gives the same proposal in `proposedProfile`, without writing anything. To choose
yourself, pass the profile:

```console
RUP init --profile complete
```

## What each profile writes

Files written by `init`, under `outDir`:

| Folder | `essential` | `complete` and `large` |
| --- | --- | --- |
| Root | `README.md` | `README.md` |
| `00-domain-model` | `README.md`, `domain-model.puml`, `glossary.md` | The same, plus `domain-model-simple.puml` and `entity-states/` |
| `01-requirements` | `README.md`, `actors.md`, `requirements.md`, `vision.md` | The same, plus `operations.csv` |
| `02-analysis` | none | `README.md`, `class-diagram.puml` |
| `03-design` | none | `README.md`, class, data-model, component and deployment diagrams, `project-configuration.md` |
| `04-implementation` | none | `README.md`, `code-map.md` |
| `05-quality` | `traceability.csv`, `open-questions.md` | The same, plus `README.md`, `project-profile.md`, `audit.md`, `risks.md`, `iterations.md`, `decision-log.md` |

Files written by `new use-case`:

| `essential` | `complete` and `large` |
| --- | --- |
| One [single-file card](single-file.md) | Requirements card with specification and wireframes, and the analysis, design and implementation cards with their diagrams |

`complete` and `large` write the same files. They differ in what `check` asks for.

With `essential`, the command creates these eleven files:

```text
created: 11
  - rup.config.json
  - docs/rup/README.md
  - docs/rup/00-domain-model/README.md
  - docs/rup/00-domain-model/domain-model.puml
  - docs/rup/01-requirements/README.md
  - docs/rup/01-requirements/actors.md
  - docs/rup/01-requirements/requirements.md
  - docs/rup/05-quality/traceability.csv
  - docs/rup/05-quality/open-questions.md
  - docs/rup/00-domain-model/glossary.md
  - docs/rup/01-requirements/vision.md
```

That is the output for a small invented library that lends seed packets, with three source
files.

## What `check` asks for

| Check | `essential` | `complete` | `large` |
| --- | :---: | :---: | :---: |
| Vision and glossary | Yes | Yes | Yes |
| A figure and a measure for each non-functional requirement | Yes | Yes | Yes |
| Risks, iteration plan and decision log | | Yes | Yes |
| A context diagram for every actor | | | Yes |
| A package for every use case, other than `General` | | | Yes |
| Every package drawn in the component diagram | | | Yes |

The rules of each document are in [Project documents](project-documents.md). What `check`
reports for a profile is a warning; with `--strict` it fails the command. A missing document is
reported too. Links, diagrams, traceability and the rest of
[`check`](../guides/render-and-check.md) apply to every project.

A project without a `profile`, set up before Pro 2.0, is not asked for any of this.

## Change the profile

Edit `profile` in `rup.config.json`. From then on `check` asks for that profile and
`new use-case` writes its kind of card.

To grow from `essential`:

```console
RUP migrate --profile complete --write
RUP init
```

`migrate` sets the key and adds the documents the profile asks for. `init` then writes the
missing skeleton of analysis, design and implementation, and leaves existing files alone. The
single-file cards stay as they are: they are not split into four.

Going from `complete` to `essential` puts each use case in one file; see
[Move from 1.x to 2.0](migration.md), which uses the same command.

!!! note "`init --profile` on an existing project"

    When `rup.config.json` already exists, `init --profile` writes the files of that profile but
    does not change the key. Change the key in the file, or use `migrate --write`.

## Related

[Single-file use cases](single-file.md) · [Project documents](project-documents.md) ·
[Configuration](../configuration/index.md)
