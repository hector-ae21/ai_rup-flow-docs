---
title: Changelog
description: Changes of the free rup-flow skill, release by release. The Pro changelog is in the Pro section.
---

# Changelog

Changes of the free skill. The format follows [Keep a Changelog](https://keepachangelog.com/) and the project uses [Semantic Versioning](https://semver.org/). Pro releases are in the [Pro changelog](../pro/versions.md).

## Unreleased

## 1.6.1

### Fixed { #fixed-1-6-1 }

- With `languages`, `check` asked to translate a list of values separated by `/`, such as `code / name / id(uuid)`.
- For extension modules, `check` reported as not rendered a diagram written inside a document with several `@start` blocks, whose pictures are numbered.

## 1.6.0

### Added

- `check` warns about the elements a diagram draws without a name, such as `state " " as Waiting`.
- With `languages`, `check` lists for each file the [labels of two or more words](../guides/languages-and-lines.md#what-check-compares) that a tree keeps as the primary one writes them, code left out.
- `check` fails on front matter that is not valid YAML, with its file and line. See [Front matter](../reference/front-matter.md#valid-yaml).
- `check` warns about rendered files whose diagram source is gone.

### Changed

- The information table of a card can give an actor [a readable name](../reference/front-matter.md#actor-names) in every language, English included, which the index and the diagrams then show; run `index` after upgrading a project that already does.
- For extension modules, `accepted` findings are no longer printed among the warnings: `check` prints their number, and lists them with `--all`. Each entry counts as one.

### Fixed

- `index` left behind the pictures of the use-case views it removed.
- `new use-case` wrote front matter that is not valid YAML for values such as a title with a colon and a space, a leading `{` or a space before `#`; they are now written in double quotes and read back as typed.
- The reference of the use cases named index markers that are no longer written, and that of languages said `outDir` chooses the primary tree, which `docLanguage` does.

## 1.5.0

### Added

- Spanish: with `docLanguage` `es`, templates, the index and generated text are written in Spanish, and translated headings and columns are read. See [Languages and product lines](../guides/languages-and-lines.md).
- `languages` keeps [one documentation tree per language](../guides/languages-and-lines.md#languages) in one project; plain commands cover all of them and `check` compares documents, ids, diagrams and rows of tables.
- `base`, a git ref or a folder, lets a [product line](../guides/languages-and-lines.md#lines) hold only the documents that differ from another.
- For extension modules, `check` results take an `accepted` list: findings that are reported and do not fail `--strict`.
- `"notes": false` leaves the notes about other editions out of the documents.
- For extension modules, a `rendered` hook with warnings about the diagrams `render` drew.

### Changed

- Generated documents no longer name the tool: the index markers are `use-cases:start` and `use-cases:end`, and the root page no longer says what generated it. The old ones are read and replaced by `index`.
- Rendered SVG files end every font in a generic family and use installed fonts as wide as the ones PlantUML measured, so letters are no longer spread apart when the diagram is shown as an image. A font the PlantUML server does not have is left out, and `render` says so.

### Fixed

- `<command> --help` ran the command.
- A failed diagram made the next `render` draw every diagram again.
- The line of a diagram error now counts in the file you wrote, not in the themed source.

## 1.4.1

### Added

- `new use-case` takes `--origin requirements|code|diagram`, or `origin` from the config; a use case that comes from code has it as its source of truth.

### Fixed

- `server health` started the server: `server up`, `down` and `health` do what they say and anything else is rejected. `health` still works.
- `init` writes an absolute `--code-root` as a path relative to the project, and warns when it cannot.
- `render` writes a PNG preview that is missing although the SVG is up to date.

## 1.4.0

### Added

- For extension modules, an `init` hook that can change the files `init` writes and the settings it stores, and an `embedded` hook for diagrams written inside documents, which `render` draws next to the document and `check` expects.

### Fixed

- A diagram with an element labeled `Error` is no longer reported as a syntax error: the error is read from what the PlantUML server answers, and its message and line are shown.

### Changed

- `new use-case` leaves the analysis and design cells of the traceability empty when the use case has no card of that discipline.

## 1.3.0

### Added

- A `written` hook for extension modules, called after `init` or the index has written the documentation.
- For extension modules, a `useCaseFiles` hook over the templates of `new use-case`, commands of the form `new <kind>`, and `newUseCase` in the context of a command.

### Changed

- The project is the nearest directory with `rup.config.json`, from the current one upwards. `new`, `index`, `render`, `check` and the commands of an extension fail when there is none.
- `init` sets `codeRoot` to `src` when that folder exists and `--code-root` is not given.
- The Pro tip is printed by `init` only.
- A new use case has no requirement unless `--requirement` is given, and `check` reports an empty one in the traceability.
- The tables of the templates are shipped without example rows.

### Fixed

- The specification template keeps the start and the decision in one column, read from top to bottom.
- The class diagram of the shop example uses `CreateOrderView` and `OrderController`.

## 1.2.0

### Added

- An `advice` list in `check` for extension modules: it is printed and never fails, not even with `--strict`.
- References on multiplicities in the simplified domain model, on decisions and paths in a specification, and on include against extend.

### Changed

- The specification template uses a `<<choice>>` for each decision and marks the main, failure and cancel paths with the line style and the label.
- The simplified domain model template gives multiplicities and states the direction of each relation.
- The shop example is redrawn.

## 1.1.0

### Added

- Extension hooks: a module in `scripts/pro/index.mjs` can register commands with their usage line, checks, a transformer of the use-case index, files for `init` and template variables. Without one the command line behaves as before.

## 1.0.2

### Added

- A Claude Code plugin and marketplace, so that `/plugin install rup-flow@rup-flow` installs the skill.
- `template` is a rup-flow Pro command: the free edition stops with the Pro address.

### Fixed

- The documentation moved to <https://hector-ae21.github.io/ai_rup-flow-docs/>: the links in the skill, the messages and the generated documents point there.
- Questions about privacy go to the issues of the [skill repository](https://github.com/hector-ae21/ai_rup-flow).

## 1.0.1

### Fixed

- `init` creates the project root when it does not exist instead of failing with a stack trace.

## 1.0.0

First release of the free edition from a clean history. It turns requirements into a basic RUP documentation set with PlantUML diagrams for any coding agent.

### Added

- The simplified domain model, actors, requirements, the use-case requirements card with its specification statechart, the analysis classes and the open-questions list.
- The CLI: `init`, `new use-case`, `index`, `render`, `check`, `instructions`, `server`, `health`, `config`, `editions` and `version`.
- `editions.json`: a catalogue of every diagram, document, workflow and tool, marked free or Pro. The CLI loads `scripts/pro/index.mjs` when it exists next to it and stops with a message that names Pro for anything outside the edition.
- Instruction targets for fifteen kinds of agent: AGENTS.md, Claude, Gemini, Copilot, Cursor, Windsurf, Cline, Roo Code, Kilo Code, Continue, JetBrains Junie, Amazon Q Developer, Zed, Aider and a portable file for any agent with a shell.
- `install.mjs --dir <folder>` installs the skill into the skills folder of any client.
- Versioned release packages: `rup-flow-free-<version>.zip`.
