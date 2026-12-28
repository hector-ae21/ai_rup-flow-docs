---
title: Render and check diagrams
description: Start the PlantUML server, render the diagrams and read the check output.
---

# Render and check diagrams

## Start the server

Diagrams are PlantUML sources. A local Docker container draws them:

```console
node scripts/rup.mjs server up --root .
node scripts/rup.mjs health --root .
```

`health` renders a test diagram and prints `OK` when the server is usable. Stop
the server with `server down`.

Since 1.4.1, `server health` does the same as `health`.

The container publishes its port on `127.0.0.1` only and runs with the `SANDBOX`
security profile, which blocks file and URL access from diagrams.

## Render

```console
node scripts/rup.mjs render --root .
```

Each `name.puml` becomes `name.svg` next to it. Up-to-date diagrams are skipped;
use `--force` to redraw everything, or `--path <dir>` to render one folder. A
file with several `@start…/@end…` blocks produces `name-01.svg`, `name-02.svg`.

Since 1.5.0 every font of an SVG ends in a generic family, with installed fonts as wide as the ones
PlantUML measured, so the text keeps its shape when the diagram is shown as an image. A font the
PlantUML server does not have is left out, and `render` says so:

```text
warnings: 1
  - the PlantUML server does not have the font "Inter": diagrams are measured with its default one and shown with Verdana or DejaVu Sans
```

## Check

```console
node scripts/rup.mjs check --root .
```

| Message | Meaning | Fix |
| --- | --- | --- |
| `broken link` | A Markdown link points to a file that does not exist | Fix the link or create the file |
| `unbalanced @start/@end` | A diagram source is cut off | Complete the source |
| `no rendered SVG` | A source has no image yet | Run `render` |
| `use-case index is stale` | A card changed since the index was generated | Run `index` |
| `missing, ... has it`, `differ from` | The trees of two [languages](languages-and-lines.md#what-check-compares) do not match | Bring the other tree up to date |
| `inherited from the base, cites` | An [inherited document](languages-and-lines.md#lines) cites a file this line lacks; advice | Write that document in the line |
| `unresolved template placeholder` | A `{{name}}` is still in a document | Fill it in |
| `diagram not rendered yet` | A document links the image of a source that has none | Run `render` |
| `not a recognised Mermaid diagram type` <span class="rup-pro-tag">Pro</span> | A `.mmd` source does not start with a diagram type | Fix the first line |
| `missing README.md` | A use-case folder has no card | Create the card |
| `requirements README has no id in front matter` | A use-case card lacks its identifier | Add `id` |
| `front matter is not valid YAML` | The front matter of a document cannot be read as YAML; an error. Since 1.6.0 | Put the value in [double quotes](../reference/front-matter.md#valid-yaml) |
| `drawn without a name` | A diagram draws an element with an empty name, such as `state " " as Waiting`. Since 1.6.0 | Write the name a reader would call it |
| `are the same as in` | A tree of another [language](languages-and-lines.md#what-check-compares) keeps labels of the primary one. Since 1.6.0 | Write them in the language of the tree |
| `rendered file without a diagram source` | A drawing is left of a source that is gone. Since 1.6.0 | Delete it or restore the source |
| `no analysis realization`, `no design realization` <span class="rup-pro-tag">Pro</span> | A use case is not realized yet | Write the card |
| `not in traceability.csv` <span class="rup-pro-tag">Pro</span> | A use case has no traceability row | Add the row |
| `empty "code"`, `empty "test"` <span class="rup-pro-tag">Pro</span> | A traceability row has a gap | Fill in the cell |
| `traceability.csv not found` <span class="rup-pro-tag">Pro</span> | The traceability table is missing | Run `init` |
| `transition ... has no use case` <span class="rup-pro-tag">Pro</span> | A context transition names no use case | Name it, or add the missing use case |
| `in no context diagram` <span class="rup-pro-tag">Pro</span> | No actor reaches the use case | Add its transition |
| `neither use case nor reason` <span class="rup-pro-tag">Pro</span> | A row of the operations table is unanswered | Name the use case, the reason or the open question |
| `no use case covers it` <span class="rup-pro-tag">Pro</span> | An entry point of the code is unclaimed | Add `entryPoints` to a card or a row to `entry-points.csv` |
| `not found in the code` <span class="rup-pro-tag">Pro</span> | A claimed entry point does not exist | Correct the name or remove the claim |
| `is not camelCase, verb first` <span class="rup-pro-tag">Pro</span> | A collaboration message to a control, entity or repository is not an operation | Write it as `verbObject(parameters)` |
| `is not PascalCase` <span class="rup-pro-tag">Pro</span> | A life-cycle state, or an entity, is not in PascalCase | Rename it |
| `should be named ...View`, `no control named ...Controller` <span class="rup-pro-tag">Pro</span> | A collaboration does not follow the [naming scheme](../pro/naming.md) | Rename in a separate step |
| `does not exist` <span class="rup-pro-tag">Pro</span> | A reference to a use case, rule or requirement leads nowhere; an error | Define it or correct the reference |
| `the use-case index comes from an earlier version` <span class="rup-pro-tag">Pro</span> | The index was written by an earlier Pro | Run `index` |
| `advice` <span class="rup-pro-tag">Pro</span> | A rendered diagram is hard to read; it never fails the check | See [Drawing review](../pro/drawing-review.md) |
| `flow`, `branch`, `field` <span class="rup-pro-tag">Pro</span> | An alternative flow or a wireframe input gets lost on the way | See [Branches and fields](../pro/flow-tracing.md) |
| `the status panel is out of date` <span class="rup-pro-tag">Pro</span> | The documentation changed since `status` wrote the panel | Run `status` |
| `cites ...` <span class="rup-pro-tag">Pro</span> | A `path:line` citation names a file or a line that is not there | Correct the citation |
| `is not in the rendered SVG`, `run into each other`, `is crossed by` <span class="rup-pro-tag">Pro</span> | The drawing [loses something](../pro/drawing-review.md#what-a-drawing-loses) its source says | Change the source and render again |
| `run over each other` <span class="rup-pro-tag">Pro</span> | Two relation lines of a drawing cannot be told apart. Since Pro 2.2.1 | Change the direction of one of the relations and render again |
| `no entry point recognized` <span class="rup-pro-tag">Pro</span> | The project has code and [no entry point was found](../pro/use-case-discovery.md#entry-point-coverage) | Add rows to `entry-points.csv` or correct `codeRoot` |

Since Pro 2.0 a project with a [profile](../pro/profiles.md) is also checked for its
[project documents](../pro/project-documents.md).

`check --strict` turns warnings into a failing exit code, which suits CI.

## What the documents say { #what-the-documents-say }

<span class="rup-pro-tag">Pro</span> Since Pro 1.6, `check` also reads the text.

- **Totals.** A total written by hand that differs from the content, such as "5 use cases" when
  there are four, is a warning. Write `<!-- count:use-cases -->4<!-- /count -->` and `index` keeps
  it; `actors`, `requirements`, `rules` and `entities` work the same way.
- **Personal data and secrets.** E-mail addresses, private hosts, IP addresses, home folders and
  tokens or keys in the documentation are warnings, with the value masked. Reserved example
  addresses are accepted. List the values that may stay in `privacy.ignore`.
- **Language.** Requirements and analysis say what, not how. Protocols, data stores, frameworks and
  file names in them are advice; list the words that belong to your domain in `language.ignore`.
- **Citations.** Since Pro 2.0.1, each `path:line` or `path:line-line` citation is looked up from
  the code root, the project and the repository of the code. A missing file or line is advice, and
  an error with `--strict`. Nothing is verified when the code root is not there.
- **Version.** `init` and `index` record the edition and version in `writtenBy`. Documentation
  written by an older version gets the advice to run `index`.
- **Diagrams.** A context state with more than two transitions back to itself, and a collaboration
  that draws the starting actor at the bottom, get advice.
- **Specifications.** Since Pro 2.0, a specification that still is the template is advice, and
  so are specifications that have the same structure once their names are removed: each use case
  has its own situations and branches. The second compares statecharts with three transitions or
  more.

Warnings fail the command with `--strict`; advice never does.

```json title="rup.config.json"
{ "language": { "ignore": ["SQL"] }, "privacy": { "ignore": ["support@shop.io"] } }
```

## What `check` does not do

It validates structure and links. It does not prove that UML is semantically
correct or that lines do not cross. Look at the rendered images.
