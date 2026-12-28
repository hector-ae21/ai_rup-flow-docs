---
title: Front matter and identifiers
description: The front-matter keys of every document and the stable identifiers rup-flow assigns.
---

# Front matter and identifiers

## Front matter

The card of a use case starts with a block like this:

```yaml
---
id: UC-001
name: createOrder
title: Create order
actor: Customer
package: Ordering
status: draft
origin: requirements
sourceOfTruth: model
requirement: RF-001
includes: validateStock
extends:
---
```

| Key | Values | Meaning |
| --- | --- | --- |
| `id` | `UC-001` and so on | Stable identifier |
| `name` | camelCase | Use-case folder name |
| `title` | text | Human title |
| `actor` | names, comma separated | Primary actors |
| `package` | text | Group of related use cases |
| `status` | `draft`, `reviewed`, `approved` | Review state; never promoted by the agent |
| `origin` | `requirements`, `code`, `diagram` | Where the content came from; `new use-case --origin` writes it. Since 1.4.1 |
| `sourceOfTruth` | `model`, `code` | `model`: the model leads and code, if any, must follow it. `code`: the model describes the code |
| `requirement` | `RF-001` | Requirement the use case serves; empty until one is given |
| `includes`, `extends` | use-case names | Relations drawn in use-case diagrams |
| `entryPoints` | entry points, comma separated | <span class="rup-pro-tag">Pro</span> Entry points of the code that the use case covers. Since Pro 1.4 |
| `layout` | `single` | <span class="rup-pro-tag">Pro</span> The card holds every discipline of the use case. Since Pro 2.0 |
| `interface` | `screens`, `api`, `commands` | <span class="rup-pro-tag">Pro</span> How the use case is reached; overrides the configuration. Since Pro 1.6 |

The use-case index and `check` read `id`, `title`, `actor`, `package`, `status`,
`requirement`, `includes` and `extends`.

### Actor names { #actor-names }

`actor` holds identifiers. Since 1.6.0 the `Actor` row of the information table of a card can give
each one a readable name, in every language and in the same order, which the use-case index and the
diagrams then show. Run `index` after upgrading a project that already does.

```markdown
| Field | Value |
| --- | --- |
| Actor | File manager |
```

Here the front matter keeps `actor: FileManager`.

### Valid YAML { #valid-yaml }

Since 1.6.0 `check` fails on front matter that is not valid YAML, with its file and line:

```text
errors: 1
  - docs/rup/01-requirements/use-cases/openFile/README.md:4: front matter is not valid YAML, an unquoted value holds ": ": put the value in double quotes
```

Put in double quotes a value that holds a colon followed by a space or starts with `{` or `[`, and one
that holds a space before `#`, which a YAML reader takes as the start of a comment. `new use-case` writes such values quoted.

```yaml
title: "Order: confirm"
```

## Other documents

| Documents | Front matter |
| --- | --- |
| Domain, requirements and analysis READMEs, actors, requirements catalogue | `id`, `status`, `origin`, `sourceOfTruth` |
| Design README, project configuration, implementation README, code map, project profile <span class="rup-pro-tag">Pro</span> | `id`, `status`, `origin`, `sourceOfTruth` |
| Analysis, design and implementation cards of a use case <span class="rup-pro-tag">Pro</span> | `id`, `name`, `title`, `status`, `origin`, `sourceOfTruth` |
| Decision records <span class="rup-pro-tag">Pro</span> | `id`, `status` |
| Root README, open questions, quality README, audit report | none |

## Identifiers

| Prefix | Meaning |
| --- | --- |
| `RF-001` | Functional requirement |
| `RNF-001` | Non-functional requirement |
| `UC-001` | Use case |
| `RN-001` | Business rule |
| `Q-001` | Open question |
| `DEC-001` | Decision record <span class="rup-pro-tag">Pro</span> |
| `TC-001` | Test case <span class="rup-pro-tag">Pro</span> |

Never reuse or renumber an identifier. Mark a withdrawn one `retired`. The
prefixes come from `ids` in the [configuration](../configuration/index.md).
