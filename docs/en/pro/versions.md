---
title: Pro versions and compatibility
description: The Pro changelog, which free version each Pro release contains and how pages here say since which Pro version they apply.
edition: pro
since: "1.0"
---

# Pro versions and compatibility

rup-flow Pro has its own version. Every Pro package contains a complete copy of the free
skill and states which one:

```console
RUP version
rup-flow Pro 2.2.1 (built on rup-flow free 1.6.1)
```

## Compatibility

| Pro | Contains free | Documentation line |
| --- | --- | --- |
| 2.2.1 | 1.6.1 | 1.6 |
| 2.2.0 | 1.6.0 | 1.6 |
| 2.1.0 | 1.5.0 | 1.5 |
| 2.0.1 | 1.4.1 | 1.4 |
| 2.0.0 | 1.4.0 | 1.4 |
| 1.6.1 | 1.3.0 | 1.3 |
| 1.6.0 | 1.3.0 | 1.3 |
| 1.5.0 | 1.2.0 | 1.2 |
| 1.4.0 | 1.1.0 | 1.1 |
| 1.3.0 | 1.0.2 | 1.0 |
| 1.2.0 | 1.0.1 | 1.0 |
| 1.1.0 | 1.0.1 | 1.0 |
| 1.0.1 | 1.0.1 | 1.0 |
| 1.0.0 | 1.0.0 | 1.0 |

The documentation line is the free edition's `MAJOR.MINOR`; a Pro release is documented
on the line of the free version it contains. Pages and rows marked
<span class="rup-pro-tag">Pro</span> carry a `since` version when a capability arrived
after Pro 1.0.

## Pro changelog

### 2.2.1

Built on rup-flow free 1.6.1.

#### Added { #added-2-2-1 }

- `check` and `render` warn about two relation lines that [run over each other](../guides/render-and-check.md) in a rendered diagram.

#### Fixed { #fixed-2-2-1 }

- `check` reported a collaboration message that lists values, such as `id / total(uuid)`, as not camelCase.
- `migrate` keeps the views of a split diagram, such as `collaboration-<view>.puml`, as files of their own, and no longer misses the numbered pictures of a source with several diagrams.
- The domain models of the `helpdesk` and `project-management` libraries drew two relation lines over each other.

### 2.2.0

Built on rup-flow free 1.6.0. Read [Update rup-flow](../releases/updating.md) before moving to it.

#### Added

- `check` warns about the elements a diagram draws without a name, about labels of two or more words that a [language tree](../guides/languages-and-lines.md#what-check-compares) keeps as the primary one writes them, and about rendered files without a source, and fails on front matter that is [not valid YAML](../reference/front-matter.md#valid-yaml).

#### Changed

- Findings accepted by [`naming.existing`](naming.md#existing) are no longer warnings: `check` prints `accepted: n` and lists them with `--all`.
- The information table of a card can give an actor [a readable name](../reference/front-matter.md#actor-names) in English too, shown in the index and the diagrams; run `index` in a project that already does.
- `migrate` offers `--keep-names` for any name outside the scheme that is not recorded yet, whichever version wrote the documentation.

#### Fixed

- A domain class written as `class "Order (draft)" as Order` was read by the first word of its text; the alias is its name in every check.
- Names could not be recorded once `init` or `index` had rewritten the version of an older project.
- `index` and `status` left behind the pictures of the diagrams they removed.
- The naming checks of collaborations ignored `collaboration-*.puml`, and those of components ignored `components-*.puml`.
- `new use-case`, `new use-cases` and `migrate` wrote front matter that is not valid YAML for values such as a title with a colon and a space, a leading `{` or a space before `#`; they are now written in double quotes and read back as typed.
- The reference of the use cases named index markers that are no longer written, and that of languages said `outDir` chooses the primary tree, which `docLanguage` does.

### 2.1.0

Built on rup-flow free 1.5.0. Read [Update rup-flow](../releases/updating.md) before moving to it.

#### Added

- Every command, diagram, status panel and check also works in Spanish, and one project can hold [a tree per language](../guides/languages-and-lines.md#languages).
- With `base`, a [product line](../guides/languages-and-lines.md#lines) takes from a git ref or a folder the documents it does not change. `check` lists the inherited ones that cite files the line lacks.
- A row of `entry-points.csv` with an existing `file:line` counts as [an entry point added by hand](use-case-discovery.md#entry-point-coverage).
- [`naming.existing`](naming.md#existing) keeps the names a project already had as findings that never fail; `migrate` lists them, `--keep-names` records them and `check` says how many findings it accepts.
- `check` and `render` warn about [what a drawing loses](drawing-review.md#what-a-drawing-loses): missing or crowded labels and names, a package and a class with one name, tabs or line breaks read in a namespace, and broken wireframe grids.
- `entry-points.csv` accepts synonyms of the kinds and reports the ones it does not know.
- Risks and iterations accept use-case identifiers as well as names.
- `template` accepts names without the `templates/` folder.

#### Changed

- A title must be a verb phrase; it no longer has to repeat the verb of the identifier.
- Generated diagrams and pages no longer name the tool.
- Transition labels of statecharts are wrapped, unless the source sets `maxMessageSize`.
- The finding about `manage` says how to split the use case.

#### Fixed

- `coverage` and `check` passed without a word when no entry point was recognized in a project with code.
- Options of a wireframe list, radio button or checkbox were read as input fields.
- Relation labels that carry both a direction and a style, such as `-right[dashed]->`, were not looked for in the drawing.
- Diagrams shown as images used a serif font with the letters spread apart.
- Product names in a compatibility requirement were reported as design words.
- `migrate` and `init` proposed the `complete` profile on zero entry points without saying that the scan had recognized none.

### 2.0.1

Built on rup-flow free 1.4.1.

#### Added

- `--origin` for new use cases and `origin` in the config; `init` sets it to `code` when it finds source files.
- `*/name` claims an export of every module of a [library](use-case-discovery.md#libraries).
- `check` reports the [`path:line` citations](../guides/render-and-check.md#what-the-documents-say) that name a missing file or line, as errors with `--strict`.
- `check` advises on the relation labels that PlantUML leaves out of a [diagram](drawing-review.md).

#### Changed

- An export of a library subpath is an entry point of its own, named `subpath/name`; exported objects and computed constants count. A claim by the bare name still works when only one export has it.

#### Fixed

- A library was not recognized when the code root was outside the project or below its `package.json`, and `scan` listed no manifest there.
- A library that ships a command keeps its exports.
- A command table with a type annotation or with commands of several words was missed.
- Use-case diagrams could leave an actor without any link, and linked an actor to the extending use case instead of its base.
- The drawing review missed texts that partly cover each other.
- `render --outputs svg,png` wrote no PNG when the SVG was up to date.
- With the `essential` profile, `scan --write` no longer creates `04-implementation/`, and the agent no longer asks for documents the profile lacks.
- `server health` started the server.

### 2.0.0

Built on rup-flow free 1.4.0. To bring a project of 1.x to it, see [Move from 1.x to 2.0](migration.md).

#### Breaking changes

| Change | What to do |
| --- | --- |
| `init` proposes a [profile](profiles.md) from the size of the project, and a small one gets the `essential` skeleton: one file per use case and no analysis, design or implementation folder. | Pass `--profile complete` for the four cards per use case, or, on a project already set up, `migrate --profile <name> --write`; `init` refuses another profile than the configured one. |
| Some references of the skill are merged and renamed: `methodology`, `domain-model` and `analysis-design` into `requirements-to-docs`; `code-to-rup` to `code-to-docs`; `rup-to-code` and `modular-design` into `docs-to-code`. | Update your own instructions that name them. Copy the subagents of `agents/` again. |
| With a profile, `check` asks for its documents; with `--strict` their findings fail. | Fill them in, or cite an open question where the answer is not known. A project without a profile is checked as before. |

#### Added

- [Profiles](profiles.md) `essential`, `complete` and `large`: `profile` in the config, `init --profile`; `scan` says which one fits. A library gets `interface: api`, and a Mermaid project is not proposed `essential`, whose cards are PlantUML.
- [Glossary, vision, risks, iteration plan and log of decisions](project-documents.md) and discarded ideas, each with its check; non-functional requirements need a figure and how it is measured.
- [Single-file use cases](single-file.md), with their diagrams written inside and rendered next to the card.
- [`migrate`](migration.md), with a dry run.
- The [explorer](explorer.md) lists the diagrams written inside documents, with their trace, source and document.
- `scan` and `coverage` take the exported functions and classes of a JavaScript or TypeScript [library](use-case-discovery.md#libraries) as its entry points.
- [Advice](../guides/render-and-check.md#what-the-documents-say) on a specification that still is the template, and on specifications with the same structure once their names are removed.
- In a `large` project, the packages are looked for among the elements the component diagram declares.

#### Changed

- The workflow table of the skill is ordered by task.

#### Fixed

- The [drawing review](drawing-review.md) counted no element in most state diagrams.

### 1.6.1

Built on rup-flow free 1.3.0.

- Fixed: in the [interactive explorer](explorer.md), clicking or tapping an element opens its trace again; only dragging moves the drawing.
- The [trace](explorer.md#trace-relations) follows association classes, takes in what a layer, a package or a composite state contains, and reaches the states of statecharts, which could not be selected.

### 1.6.0

Built on rup-flow free 1.3.0. A project that runs `check --strict` may fail on the new warnings.

- [Alternative flows are followed](flow-tracing.md) by their id from the card to the specification, the analysis, the design sequence and a test. Wireframe inputs that reach neither the specification nor the domain model are reported.
- [`status`](status.md): a panel with the stage of every use case on the context diagram of each actor and a table; `check` says when it is out of date. Theme color list `stages`.
- [`new use-cases --from <csv>`](use-case-cards.md#many-use-cases-at-once) creates many use cases at once.
- [`interface`](use-case-cards.md#interface) says how the system is reached. Without screens there are no wireframes.
- Above 12 use cases in several packages, the [overview](diagrams-requirements.md#large-sets) shows actors and packages and each package has its own diagram.
- `check` compares hand-written totals with the content, finds [personal data and secrets](../guides/render-and-check.md#what-the-documents-say), and advises on words of design or code, on documentation written by an older version, on crowded context states and on collaborations that draw the starting actor at the bottom.
- The project is the nearest directory with `rup.config.json`; `init` takes `src` as `codeRoot` when it exists.
- A new use case has no requirement unless `--requirement` is given.
- The tables of the templates are shipped without example rows.
- The drawing review no longer advises on generated diagrams unless the cards can solve it.
- Fixed: `scan` finds Prisma and ORM models, services named by file, and the contracts and tests beside the code root, and gives each job of a dispatch table its own line. Options such as `--id` in a label are no longer struck through. Status diagrams are titled "Status". The specification template reads from top to bottom.

### 1.5.0

Built on rup-flow free 1.2.0.

- [Drawing review](drawing-review.md): `check` measures each rendered SVG and prints advice with a suggestion. Advice never fails a check, not even with `--strict`.
- [Theme colors](themes.md) `success`, `failure`, `cancel` and `layers`. A specification marks its paths with the line style and the theme colors them.
- Views: a general diagram plus one per package, actor or part, with a "Not drawn: ..." note; the generated per-actor use-case diagrams carry it.
- Specification templates use `<<choice>>` decisions, marked paths and short notes; sequences use `alt`, `opt` and `loop`.
- Analysis templates draw boundary, control and entity symbols in one colored box per layer, inside the package of the use case, with external systems in their own box. Mermaid uses flowcharts with one subgraph per layer, without the symbols.
- Domain templates give multiplicities on every relation and show an association class; the simplified models of the domain libraries have multiplicities too.
- Templates state their direction.
- The shop example is redrawn.
- Fixed: in dark themes some nodes, symbols, clouds, sequence dividers and odd rows of a Mermaid data model were white or black on the wrong background. Composite states have their own background, and multiplicities are no longer drawn over the titles of the level packages.

### 1.4.0

Built on rup-flow free 1.1.0.

- [Use-case discovery](use-case-discovery.md) before any card: actors, one context diagram per actor, entity lifecycles, an operations table, events and integrations, and the contrast with the code.
- New commands [`context` and `coverage`](../reference/cli.md#context). `init` creates `operations.csv`.
- `scan` lists the entry points of the code. The `tools/`, `scripts/` and benchmark folders are left out unless `--include-tooling` or `"includeTooling": true` asks for them.
- `check` reports discovery gaps, names outside the [naming scheme](naming.md) and references to things that do not exist. `check --all` lists every finding.
- Create, edit, delete and the other operations on an entity are separate use cases by default.
- The use-case index links each actor to its context diagram and states how many use cases and actors it holds. On a project made with an earlier version, run `RUP index` once.
- New analysis and design skeletons name the boundary `<UseCase>View` and the control `<Entity>Controller`; `<UseCase>Controller` stays valid for a use case of several entities or one the system or time starts.
- The [naming scheme](naming.md) covers collaboration messages, entity life-cycle states, context states of lists and items, `assign` / `unassign` and use cases written `createOrder()` in prose.

### 1.3.0

Built on rup-flow free 1.0.2.

- [`template`](../reference/cli.md#template) prints or writes one template of a stack pack, ORM guide, domain library or skeleton folder at a time, and lists the available ones.
- A smaller package: 125 files instead of 336. The templates of each pack, guide, library and skeleton folder ship together in one `TEMPLATES.md`.
- The templates that Express and Fastify, and FastAPI and Django, share ship once, in the Express and FastAPI packs.
- Removed the `nestjs-prisma` pack alias: set the framework to `nestjs` and the persistence to `prisma`.

### 1.2.0

Built on rup-flow free 1.0.1.

- Additional content in the Pro package. No behaviour documented on this site changes.

### 1.1.0

Built on rup-flow free 1.0.1.

- A stack is now a framework pack plus an ORM guide, chosen from `CATALOG.md`. Ten
  framework packs in seven languages: `nestjs`, `express`, `fastify`, `axum`, `fastapi`,
  `django`, `spring-boot`, `aspnet-core`, `gin` and `laravel`. Thirteen ORM and data-access
  guides: `prisma`, `typeorm`, `sequelize`, `drizzle`, `sqlx`, `seaorm`, `diesel`,
  `sqlalchemy`, `django-orm`, `jpa-hibernate`, `ef-core`, `sqlc` and `eloquent`. Every
  template was proven by building and testing a sample against PostgreSQL. See
  [Stack packs and ORM guides](packs.md).
- [Modular design and secure coding](secure-coding.md) rules applied to every use case:
  authentication by default, ownership checks, strict contracts, one error mapping and
  end-to-end tests for 400, 401, 404, 409 and 422.
- Twelve new [domain libraries](domain-libraries.md), and a non-functional concerns section
  in every library.
- Three new [subagents](subagents.md): `rup-coder`, `rup-security-reviewer` and
  `rup-scanner`; every subagent declares its model. `rup-architect` no longer generates
  code.
- `nestjs-prisma` is kept as an alias. The `nestjs` pack targets NestJS 12 and the
  `prisma` guide targets Prisma 7. The DTO template no longer accepts the owner id in the
  request body.

### 1.0.1

Built on rup-flow free 1.0.1.

- `init` creates the project root when it does not exist instead of failing with a stack trace.

### 1.0.0

First release of rup-flow Pro, built on rup-flow free 1.0.0.

- The complete documentation set: ranked domain model, entity lifecycles, use-case
  diagrams (general and per actor), wireframes, analysis collaborations, design classes,
  sequences, data model, components, deployment, implementation cards, code map, project
  profile, traceability, audit and decision records.
- Code to RUP with `scan`, RUP to code with trace links, drift detection and the audit.
- Eight palettes, custom colors and fonts, Mermaid, PNG previews and the interactive
  explorer with its overview, relation tracing and exports.
- The `rup-architect` and `rup-reviewer` subagents.
- The stack pack `nestjs-prisma` and the domain library `lms`.
- A complete example project.
- The `version` command, which reports the Pro version and the free version it contains.

## How releases are identified

| Edition | Tag | Package |
| --- | --- | --- |
| Free | `vMAJOR.MINOR.PATCH` | `rup-flow-free-<version>.zip` |
| Pro | `pro-vMAJOR.MINOR.PATCH` | `rup-flow-pro-<version>.zip` |

The version in the file name is the version `RUP version` prints, and the one in
`SKILL.md` metadata.

## Related

[Versioning and URLs](../releases/versioning.md) · [Update rup-flow](../releases/updating.md)
