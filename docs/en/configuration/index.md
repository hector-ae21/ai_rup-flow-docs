---
title: Configuration
description: The rup.config.json keys, free and Pro, and how flags override them.
---

# Configuration

`rup.config.json` sits in the project root. `init` creates it; every key is
optional because the defaults below apply.

```json title="rup.config.json"
{
  "project": "my-project",
  "outDir": "docs/rup",
  "docLanguage": "en",
  "codeRoot": ".",
  "paths": {
    "domain": "00-domain-model",
    "requirements": "01-requirements",
    "analysis": "02-analysis",
    "design": "03-design",
    "implementation": "04-implementation",
    "quality": "05-quality"
  },
  "useCaseDir": "use-cases",
  "plantuml": { "url": "http://127.0.0.1:8085", "timeoutMs": 30000 },
  "diagrams": { "language": "plantuml", "outputs": ["svg"] },
  "ids": { "requirement": "RF", "nonFunctional": "RNF", "useCase": "UC", "rule": "RN", "decision": "DEC", "test": "TC" },
  "targetStack": { "language": "", "framework": "", "persistence": "", "testing": "" }
}
```

## Keys

| Key | Default | Edition | Meaning |
| --- | --- | --- | --- |
| `project` | folder name | <span class="rup-free-tag">Free</span> | Name used in titles |
| `outDir` | `docs/rup` | <span class="rup-free-tag">Free</span> | Root of the documentation, relative to the project root |
| `docLanguage` | `en` | <span class="rup-free-tag">Free</span> | Language of the documents: `en`, or `es` since 1.5.0; other codes get the English headings and generated text. File names, IDs, front-matter keys and PlantUML identifiers stay in English |
| `languages` | none | <span class="rup-free-tag">Free</span> | One documentation tree per language, such as `{ "en": "docs/en", "es": "docs/es" }`. See [Languages and product lines](../guides/languages-and-lines.md#languages). Since 1.5.0 |
| `base` | none | <span class="rup-free-tag">Free</span> | A git ref or a folder that the documents this product line does not change are read from. See [Product lines](../guides/languages-and-lines.md#lines). Since 1.5.0 |
| `notes` | `true` | <span class="rup-free-tag">Free</span> | `false` leaves the notes about other editions out of new documents; `index` removes those already written. Since 1.5.0 |
| `origin` | `requirements` | <span class="rup-free-tag">Free</span> | Origin of the new use cases: `requirements`, `code` or `diagram`. <span class="rup-pro-tag">Pro</span>: `init` sets `code` when it finds source files. Since 1.4.1 |
| `codeRoot` | `.`; `init` writes `src` when it exists | <span class="rup-pro-tag">Pro</span> | Where the code lives; read by `scan` and by code generation |
| `includeTooling` | `false` | <span class="rup-pro-tag">Pro</span> | Also scan the `tools/`, `scripts/` and benchmark folders for entry points. Since Pro 1.4 |
| `profile` | none; `init` sets it on a new project | <span class="rup-pro-tag">Pro</span> | `essential`, `complete` or `large`: what is written and what `check` asks for. Change it with `migrate --profile`, which also adapts the files. See [Profiles](../pro/profiles.md). Since Pro 2.0 |
| `interface` | `screens` | <span class="rup-pro-tag">Pro</span> | How the system is reached: `screens`, `api`, `commands`, comma separated. A card overrides it. Since Pro 1.6 |
| `language.ignore` | `[]` | <span class="rup-pro-tag">Pro</span> | Technical words that belong to the domain, so `check` does not advise on them. Since Pro 1.6 |
| `privacy.ignore` | `[]` | <span class="rup-pro-tag">Pro</span> | Values that `check` accepts in the documentation. Since Pro 1.6 |
| `writtenBy` | set by the CLI | <span class="rup-pro-tag">Pro</span> | Edition and version that last wrote the documentation; `init` and `index` set it. Since Pro 1.6 |
| `naming.existing` | none | <span class="rup-pro-tag">Pro</span> | Names the project already had. Their findings never fail and, since Pro 2.2.0, are counted apart from the warnings. See [Names](../pro/naming.md#existing). Since Pro 2.1.0 |
| `paths.*` | numbered folders | <span class="rup-free-tag">Free</span> | Folder name of each discipline under `outDir` |
| `useCaseDir` | `use-cases` | <span class="rup-free-tag">Free</span> | Subfolder that holds one folder per use case |
| `plantuml.url` | `http://127.0.0.1:8085` | <span class="rup-free-tag">Free</span> | Address of the PlantUML server |
| `plantuml.timeoutMs` | `30000` | <span class="rup-free-tag">Free</span> | Time allowed for one render request |
| `diagrams.language` | `plantuml` | <span class="rup-free-tag">Free</span> | `plantuml`. <span class="rup-pro-tag">Pro</span>: also `mermaid` |
| `diagrams.outputs` | `["svg"]` | <span class="rup-free-tag">Free</span> | `svg`. <span class="rup-pro-tag">Pro</span>: also `png` and `html` |
| `ids.*` | `RF`, `RNF`, `UC`, `RN`, `DEC`, `TC` | <span class="rup-free-tag">Free</span> | Prefixes of the stable identifiers |
| `targetStack` | empty | <span class="rup-pro-tag">Pro</span> | Language, framework, persistence and testing of the code to generate |
| `traceTag` | `@rup` | <span class="rup-pro-tag">Pro</span> | Doc-comment tag that links code to a model element |
| `theme.preset` | `default` | <span class="rup-pro-tag">Pro</span> | Palette name |
| `theme.colors.*` | none | <span class="rup-pro-tag">Pro</span> | Color overrides; `levels` takes exactly four colors |
| `theme.font` | `Verdana, Arial, sans-serif` | <span class="rup-pro-tag">Pro</span> | Font family of the diagrams |
| `theme.fontSize` | `14` | <span class="rup-pro-tag">Pro</span> | Font size in points |
| `theme.roundCorner` | `6` | <span class="rup-pro-tag">Pro</span> | Corner radius of boxes |
| `mermaid.image` | pinned image | <span class="rup-pro-tag">Pro</span> | Container image that draws Mermaid |
| `mermaid.timeoutMs` | `180000` | <span class="rup-pro-tag">Pro</span> | Time allowed for a Mermaid batch |

The project is the nearest directory with `rup.config.json`, from the current one upwards.

## Precedence

Flags override the file, and the file overrides the defaults:

```text
flags  >  rup.config.json  >  defaults
```

`config` prints the resolved result.

## Changing paths on an existing project

Changing `paths` or `outDir` after documents exist means moving the folders and
fixing the links. Do it as one explicit step and run `check` afterwards.

## Pro settings in the free edition

The free edition does not ignore a Pro setting silently. A Mermaid language or a
non-`svg` output in the file, or any `--theme`, `--font`, `--font-size`,
`--color-*` or `--preview-png` flag, stops the command with a message that names Pro. `theme` and
`mermaid` keys are only read by Pro.
