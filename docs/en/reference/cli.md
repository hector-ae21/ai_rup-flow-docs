---
title: Command line
description: Every command and flag of the rup-flow CLI, free and Pro.
---

# Command line

Run the CLI from the project root. `RUP` below stands for
`node <skill-dir>/scripts/rup.mjs`, where `<skill-dir>` is the folder that contains
`SKILL.md`.

```console
RUP <command> [arguments] [flags]
```

Commands and flags marked <span class="rup-pro-tag">Pro</span> exist only in the Pro
edition. In the free edition they stop with a message that names Pro and exit with
code `1`.

## Commands

| Command | Edition | Effect |
| --- | --- | --- |
| `init` | <span class="rup-free-tag">Free</span> | Create `rup.config.json` and the documentation skeleton. Never overwrites a file. <span class="rup-pro-tag">Pro</span>: sized by a [profile](../pro/profiles.md). |
| `new use-case <camelName>` | <span class="rup-free-tag">Free</span> | Scaffold the cards of a use case, then refresh the index. Free: requirements card and specification. <span class="rup-pro-tag">Pro</span>: also analysis, design and implementation cards, wireframes, collaboration and sequence, or one [single-file card](../pro/single-file.md) with the `essential` profile. |
| `index` | <span class="rup-free-tag">Free</span> | Regenerate the use-case index from the cards. <span class="rup-pro-tag">Pro</span>: also the use-case diagrams. |
| `render` | <span class="rup-free-tag">Free</span> | Draw every `.puml` source into a `.svg` through the PlantUML server. <span class="rup-pro-tag">Pro</span>: themed, plus Mermaid and PNG. |
| `check` | <span class="rup-free-tag">Free</span> | Verify structure, links and diagrams. <span class="rup-pro-tag">Pro</span>: also traceability and realization checks. |
| `editions` | <span class="rup-free-tag">Free</span> | Print the catalogue and what the installation includes. |
| `version` | <span class="rup-free-tag">Free</span> | Print the edition and version, `--json` for machines. |
| `instructions --target <t>` | <span class="rup-free-tag">Free</span> | Add or refresh the rup-flow block in an agent instruction file. |
| `server up` / `server down` / `server health` | <span class="rup-free-tag">Free</span> | Start or stop the PlantUML container, or verify that it renders. |
| `health` | <span class="rup-free-tag">Free</span> | Verify that the PlantUML server renders. |
| `config` | <span class="rup-free-tag">Free</span> | Print the resolved configuration. |
| `explore` | <span class="rup-pro-tag">Pro</span> | Build `explorer.html`, the interactive viewer of every diagram. |
| `themes` | <span class="rup-pro-tag">Pro</span> | List the palettes, `--json` for machines. |
| `scan` | <span class="rup-pro-tag">Pro</span> | Inventory of the code base, the input of code to RUP. |
| `template <path>` | <span class="rup-pro-tag">Pro</span> | Print or write one template, or list them. Since Pro 1.3. |
| `context <Actor>` | <span class="rup-pro-tag">Pro</span> | Scaffold the context diagram of an actor. Since Pro 1.4. |
| `coverage` | <span class="rup-pro-tag">Pro</span> | Entry points covered by a use case, excluded and uncovered. Since Pro 1.4. |
| `new use-cases --from <csv>` | <span class="rup-pro-tag">Pro</span> | Create the use cases of a table. Since Pro 1.6. |
| `status` | <span class="rup-pro-tag">Pro</span> | Write the status panel: how far each use case has come. Since Pro 1.6. |
| `migrate` | <span class="rup-pro-tag">Pro</span> | Bring a project of 1.x to 2.0, or change its profile; a dry run without `--write`. Since Pro 2.0. |

`new`, `index`, `render`, `check` and the Pro commands that work on a project stop when there is no
`rup.config.json`: run `init` at the project root first, or pass `--root`.

Without a command the CLI prints its usage.
Since 1.5.0, `<command> --help` prints the usage and runs nothing.

## Common flags

| Flag | Meaning |
| --- | --- |
| `--root <dir>` | Project root. Defaults to the nearest directory with `rup.config.json`, from the current one upwards. |
| `--out <dir>` | Documentation directory, relative to the root (overrides `outDir`). With `languages`, only that folder. |
| `--lang <code>` | Language of the documents (overrides `docLanguage`). With [`languages`](../guides/languages-and-lines.md#languages), only the tree of that language. |
| `--project <name>` | Project name used in titles. |
| `--code-root <dir>` | Where the code lives (overrides `codeRoot`). |
| `--plantuml-url <url>` | Address of the PlantUML server. |
| `--force` | Redraw diagrams that are up to date. |

## Pro flags <span class="rup-pro-tag">Pro</span> { data-toc-label="Pro flags" }

| Flag | Meaning |
| --- | --- |
| `--theme <preset>` | Palette: `default`, `ocean`, `forest`, `sunset`, `grape`, `mono`, `dark` or `high-contrast`. |
| `--color-<name> "#RRGGBB"` | Override one color: `background`, `text`, `line`, `border`, `primary`, `secondary`, `accent`, `note`, `success`, `failure` or `cancel`. |
| `--font <name>`, `--font-size <n>` | Font family and size of the diagrams. |
| `--diagram-language plantuml\|mermaid` | Language of the diagram sources. |
| `--outputs svg,png,html` | What `render` produces: SVG, PNG previews, the explorer. |
| `--preview-png` | Add PNG previews to the outputs. |
| `--profile essential\|complete\|large` | Size of the documentation, in `init` and `migrate`. Since Pro 2.0. |
| `--include-tooling` | Also scan the `tools/`, `scripts/` and benchmark folders, in `scan`, `coverage` and `check`. Since Pro 1.4. |
| `--keep-names` | Record the names outside the naming scheme in `naming.existing`, in `migrate`. Since Pro 2.1.0. |

## `init`

```console
RUP init --out docs/rup --lang es --project shop
```

Without `--code-root`, `codeRoot` is `src` when that folder exists.

An absolute `--code-root` is written as a path relative to the project, so that the
configuration can be shared. When it cannot be, because the code is on another drive,
`init` warns. Since 1.4.1.

Creates the configuration and the skeleton. Files that exist are skipped. The report
lists what was created; in the free edition it also says how many artifacts are
available in Pro.

<span class="rup-pro-tag">Pro</span> Since Pro 2.0 it writes the skeleton of a [profile](../pro/profiles.md): the one of
`--profile`, of the configuration or, on a new project, the one proposed from its size, with the
reason. A project set up without a profile keeps none. When `rup.config.json` already exists,
`--profile` with another profile than its own, or when it has none, writes nothing, exits with
code `1` and points to `migrate --profile`. A new library gets `interface: api`.

<span class="rup-pro-tag">Pro</span> Since Pro 2.0.1, on a new project where it finds source files, `init` sets
`origin: code` unless an origin is given. Pass `--origin requirements` when the
requirements come first.

## `new use-case`

```console
RUP new use-case createOrder --title "Create order" --actor Customer --package Ordering --goal "Place an order"
```

| Flag | Meaning |
| --- | --- |
| `--title <text>` | Title of the card. Defaults to the name. |
| `--actor <names>` | Actors, comma separated. Defaults to `Actor`. |
| `--package <name>` | Package. Defaults to `General`. |
| `--goal <text>` | The goal in one sentence. |
| `--requirement <id>` | Requirement identifier. Without it the use case has none. |
| `--interface <kinds>` <span class="rup-pro-tag">Pro</span> | How the use case is reached: `screens`, `api`, `commands`. Since Pro 1.6. |
| `--includes <names>`, `--extends <names>` | Names of related use cases. |
| `--id <UC-xxx>` | Force the identifier instead of the next free one. |
| `--origin <origin>` | `requirements`, `code` or `diagram`. Defaults to `origin` of the configuration, or `requirements`. With `code`, the code is the source of truth. Since 1.4.1. |
| `--discipline <list>` <span class="rup-pro-tag">Pro</span> | Which cards to create: `requirements,analysis,design,implementation`. |

The name must be camelCase made of letters and digits. The command fails otherwise.
<span class="rup-pro-tag">Pro</span> also adds the row of the use case to the
traceability table.

## `new use-cases` <span class="rup-pro-tag">Pro</span> { #new-use-cases }

Since Pro 1.6.

```console
RUP new use-cases --from docs/rup/01-requirements/operations.csv
```

Creates the use cases of a CSV table and leaves alone those that already have a card. See
[Many use cases at once](../pro/use-case-cards.md#many-use-cases-at-once).

## `render`

```console
RUP render --path docs/rup/00-domain-model --force
```

| Flag | Meaning |
| --- | --- |
| `--path <dir>` | Render only this directory. |
| `--force` | Redraw everything. |

A change of palette redraws everything automatically. The exit code is `1` when any
diagram fails.

<span class="rup-pro-tag">Pro</span> Since Pro 2.0.1 a PNG preview that is missing is written even when its SVG is up to date.

## `check`

`--strict` makes warnings fail the command. Without it, only errors do. What it
reports is listed in [Render and check diagrams](../guides/render-and-check.md).

Since 1.5.0, with [`languages`](../guides/languages-and-lines.md#what-check-compares) it checks every tree and compares
them, and with [`base`](../guides/languages-and-lines.md#lines) it checks the line together with what it inherits.

Since 1.6.0 it fails on [front matter that is not valid YAML](front-matter.md#valid-yaml) and warns about
elements drawn without a name, about rendered files whose diagram source is gone and, with
`languages`, about labels a tree keeps as the primary one writes them.

<span class="rup-pro-tag">Pro</span> A kind of finding with more than ten cases is printed once, with its count and
some examples; `--all` lists every one. Since Pro 1.4.

<span class="rup-pro-tag">Pro</span> The rendered diagrams are also reviewed, and what is
hard to read is printed as `advice`, which never fails the command, not even with
`--strict`. See [Drawing review](../pro/drawing-review.md). Since Pro 1.5.

<span class="rup-pro-tag">Pro</span> Since Pro 1.6 it also follows
[alternative flows and wireframe fields](../pro/flow-tracing.md) and checks
[what the documents say](../guides/render-and-check.md#what-the-documents-say). A project that
passed `check --strict` may fail after the upgrade.

<span class="rup-pro-tag">Pro</span> Since Pro 2.0.1 it also verifies the
[`path:line` citations](../guides/render-and-check.md#what-the-documents-say) of the documents
and reports the relation labels that a [drawing](../pro/drawing-review.md) lost.

<span class="rup-pro-tag">Pro</span> Since Pro 2.1.0 `check` and `render` warn about
[what a drawing loses](../pro/drawing-review.md#what-a-drawing-loses).

<span class="rup-pro-tag">Pro</span> Since Pro 2.2.0 the findings that [`naming.existing`](../pro/naming.md#existing)
accepts are not warnings: `check` prints `accepted: n`, and `--all` lists them.

## `status` <span class="rup-pro-tag">Pro</span> { #status }

Since Pro 1.6.

```console
RUP status
RUP render
```

Writes the [status panel](../pro/status.md) in the quality folder.

## `migrate` <span class="rup-pro-tag">Pro</span> { #migrate }

Since Pro 2.0.

```console
RUP migrate
RUP migrate --write
```

Lists what would change in a project documented with 1.x, or on a change of profile, and with
`--write` does it. It sets the profile and adds the documents it asks for; going to a larger
profile it adds the missing skeleton, and for `essential` it puts each use case in one file.
Identifiers do not change. `--profile` chooses the profile. See
[Change the profile](../pro/profiles.md#change-the-profile) and
[Move from 1.x to 2.0](../pro/migration.md).

Since Pro 2.1.0 `migrate` also lists the names outside the naming scheme, and `--keep-names` records
them. Since Pro 2.2.0 it does so whichever version wrote the documentation. See
[Names the project already had](../pro/naming.md#existing).

## `explore` <span class="rup-pro-tag">Pro</span>

Writes `explorer.html` in the documentation directory: one file, no server, no
network. Use `--outputs svg,html` to build it after every `render`. The features are
in [The interactive explorer](../pro/explorer.md).

## `scan` <span class="rup-pro-tag">Pro</span>

```console
RUP scan --code-root src --write
```

Prints, or with `--write` saves as `04-implementation/code-inventory.json`
(`05-quality/code-inventory.json` with the `essential` profile, since Pro 2.0.1), the
extensions, manifests and the candidate entities, entry points, services,
persistence, tests and contracts of the code. `--limit <n>` caps each sample (60 by
default). Since Pro 2.0 it also says in `proposedProfile` which [profile](../pro/profiles.md)
fits, and lists the [exports of a library](../pro/use-case-discovery.md#libraries). Since Pro 1.6 it recognizes Prisma and ORM models and services named by file, and also
looks at the schemas, contracts and tests in folders beside the code root, such as `prisma`,
`migrations`, `contracts` or `test`. Since Pro 1.4 it also lists the
[entry points](../pro/use-case-discovery.md#entry-point-coverage). The agent reads it to start [code to RUP](../pro/code-to-rup.md).

## `context` <span class="rup-pro-tag">Pro</span> { #context }

Since Pro 1.4.

```console
RUP context Customer
```

Creates `01-requirements/context-customer.puml`, never overwriting it, and refreshes the
index. See [Use-case discovery](../pro/use-case-discovery.md#context-diagrams).

## `coverage` <span class="rup-pro-tag">Pro</span> { #coverage }

Since Pro 1.4.

```console
RUP coverage
RUP coverage --write
RUP coverage --json
```

Compares the entry points of the code with the use cases. `--write` adds a row to
`05-quality/entry-points.csv` for each uncovered one. See
[Entry-point coverage](../pro/use-case-discovery.md#entry-point-coverage).

Since Pro 2.0.1, `*/name` claims the export `name` of every module of a
[library](../pro/use-case-discovery.md#libraries).

## `template` <span class="rup-pro-tag">Pro</span> { #template }

Since Pro 1.3.

```console
RUP template packs/nestjs/module.ts
RUP template domains/booking/domain-model.puml --out docs/rup/00-domain-model/domain-model.puml
RUP template --list orms/prisma
```

The templates of each [stack pack or ORM guide](../pro/packs.md),
[domain library](../pro/domain-libraries.md) and skeleton folder ship together in one
`TEMPLATES.md`. This command returns exactly one of them.

| Argument or flag | Meaning |
| --- | --- |
| `<path>` | Print that template to the output, byte for byte. |
| `--out <file>` | Write it to a file, relative to the root, instead. An existing file is never overwritten: the command stops with code `1`. |
| `--list [prefix]` | List the paths, all of them or those that start with the prefix. |

Since Pro 2.1.0 a path may leave out the `templates/` folder.

## `instructions`

```console
RUP instructions --target agents,claude,gemini
```

Without `--target` it lists the targets. `--skill-path <dir>` sets where the block
says the skill lives. All targets are in [Compatible agents](../getting-started/compatible-agents.md).

## `version` and `editions`

```console
RUP version
RUP editions --json
```

`version` prints `rup-flow free 1.6.0`, or for Pro `rup-flow Pro 2.2.0 (built on
rup-flow free 1.6.0)`. With `--json` it prints the edition and versions as JSON.
`editions` prints the catalogue as a checklist of what the installation includes.

## `server`

Needs Docker with Compose. The port comes from `plantuml.url`.

```console
RUP server up
RUP server health
RUP server down
```

`server health` is the same check as `health`, and any other action is rejected. Since 1.4.1.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Done. |
| `1` | A check failed, a render failed, or the command stopped (invalid input, missing server, a capability that is part of Pro). |
