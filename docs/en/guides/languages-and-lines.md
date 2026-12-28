---
title: Languages and product lines
description: Keep the documentation of one project in several languages, or document only what a product line changes over another.
---

# Languages and product lines

Since 1.5.0 one project can hold a documentation tree per language, and a product line can
hold only the documents that differ from another. Both are keys of
[`rup.config.json`](../configuration/index.md) and work in both editions.

## Documentation in Spanish

With `"docLanguage": "es"`, or `init --lang es`, the templates, the use-case index and the
generated text are written in Spanish, and `check` reads the translated headings and columns.
Other codes get the English ones. File names, identifiers, front-matter keys and PlantUML
identifiers stay in English.

<span class="rup-pro-tag">Pro</span> Since Pro 2.1.0 the same holds for every command,
diagram, status panel and check of Pro.

## One tree per language { #languages }

```json title="rup.config.json"
{
  "project": "shop",
  "outDir": "docs/en",
  "languages": { "en": "docs/en", "es": "docs/es" }
}
```

```text
docs/
├── en/
│   ├── README.md
│   ├── 00-domain-model/
│   ├── 01-requirements/
│   ├── 02-analysis/
│   └── 05-quality/
└── es/
    └── the same files, written in Spanish
```

The primary tree is that of `docLanguage`, or the first entry of `languages` when it has none
for it. Set `outDir` to the folder of the primary tree. The trees share file names,
identifiers and diagram identifiers; titles, display names, relation labels, notes and prose
are written in the language of each tree.

### Commands

`init`, `new`, `index`, `render` and `check` cover every tree.
<span class="rup-pro-tag">Pro</span> So do `explore`, `status`, `context` and `migrate`.

| Flag | Effect |
| --- | --- |
| `--lang es` | Only the tree of that language. A code with no tree is rejected |
| `--out <dir>` | Only that folder; `languages` is ignored |

```console
RUP init
RUP new use-case createOrder --title "Create order" --actor Customer
RUP render
RUP check
RUP index --lang es
```

The CLI creates the files of each tree from its templates. It does not translate what you
write: the agent writes every tree. A value passed on the command line, such as `--title`, is
written as given in all of them.

### What `check` compares

`check` runs on every tree, and marks a finding that only a secondary tree has with its
language, such as `[es]`. Then it compares each secondary tree with the primary one:

| Compared | Reported when |
| --- | --- |
| Documents (`.md`, `.puml`, `.mmd`, `.csv`) | One tree has a file the other lacks |
| Identifiers, such as `UC-001` or `RF-001` | A document names different ones |
| Diagrams | The number of relations differs, in a source file or in a diagram inside a document |
| Tables | A table of a document has a different number of rows |
| Labels of two or more words | A diagram or a table of a document keeps one as the primary tree writes it, code left out. Since 1.6.0 |

Words are translations, so the texts of two trees are not expected to match. A `.csv` file is compared by its number of lines;
`entry-points.csv` <span class="rup-pro-tag">Pro</span> is only asked of the primary tree.

A requirement added to the English catalogue only:

```text
== check ==
errors: 0
warnings: 2
  - docs/es/01-requirements/requirements.md: ids differ from docs/en: RF-001
  - docs/es/01-requirements/requirements.md: rows of tables differ from docs/en: 1, 1, there 2, 1
```

The numbers are the rows of each table of the document, in order: first those of the tree
named at the start of the line, then, after `there`, those of the primary one. These are
warnings, so `check --strict` fails.

A label of a diagram left in English in the Spanish tree:

```text
  - docs/es/00-domain-model/y.puml: 2 label(s) of two or more words are the same as in docs/en, such as "Open order list", "open the list": write them in the language of the tree
```

## Product lines { #lines }

A line that is mostly the same as another, such as a variant kept on its own branch, documents
only the differences. `base` says where the rest comes from:

| Value of `base` | Documents are read from |
| --- | --- |
| A git ref, such as `origin/main` | The same documentation folder as that commit holds it |
| A folder, such as `../shop` | The documentation of the project in that folder |

```json title="rup.config.json"
{
  "project": "shop",
  "outDir": "docs",
  "base": "../shop"
}
```

The folder of the line holds `rup.config.json` and the documents it changes or adds, at the
same paths as in the base. A file of the line wins over the one of the base; every other file
is inherited.

- `check` works on both together: identifiers, links and required documents hold over the line
  and what it inherits.
- A command that writes documents, such as `new` or `index`, writes into the line only what it
  creates or changes. Inherited files that it leaves alone are not copied.
- `render` draws the diagrams of the line itself.
- The documentation folder must be inside the project. A `base` that is neither a folder nor a
  git ref, or that holds no documentation under that path, stops the command.
- A git ref must be available locally: fetch it first, also in CI.

`check` says how many documents it inherited and, as advice, names the inherited ones that cite
files this line does not have:

```text
== check ==
errors: 0
warnings: 0
advice: 1
  - docs/01-requirements/actors.md: inherited from the base, cites src/orders/create.ts, which this line does not have (it probably differs)
inherited: 10 documents from ../shop
```

`base` and `languages` work together: each tree inherits from the same tree of the base.

## Related

[Configuration](../configuration/index.md) · [Folder structure](../reference/folder-structure.md) ·
[Render and check diagrams](render-and-check.md)
