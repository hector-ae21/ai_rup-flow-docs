---
title: Changelog
description: Changes of the free rup-flow skill, release by release. The Pro changelog is in the Pro section.
---

# Changelog

Changes of the free skill. The format follows [Keep a Changelog](https://keepachangelog.com/) and the project uses [Semantic Versioning](https://semver.org/). Pro releases are in the [Pro changelog](../pro/versions.md).

## Unreleased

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
