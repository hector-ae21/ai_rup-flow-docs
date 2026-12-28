---
title: Update rup-flow
description: Move to a newer rup-flow release, free or Pro, without touching your documentation.
---

# Update rup-flow

Your documentation and `rup.config.json` live in your project. The skill lives in its own
folder, so updating it never rewrites your documents.

## Steps

1. Read the changelog for the versions you skipped: [free](changelog.md) and, for Pro,
   [Pro](../pro/versions.md).
2. Download the new package, `rup-flow-free-<version>.zip` or `rup-flow-pro-<version>.zip`.
3. Unzip it over the old skill folder, or replace the folder. Keep the same skills folder
   your agent already reads.
4. Run `RUP version` to confirm the version and `RUP check` on a project.
5. Run `RUP index` once; the use-case index is regenerated from the cards.

On Claude on the web, upload the new ZIP in **Customize → Skills**.

!!! warning "Moving to rup-flow 1.5 and Pro 2.1"

    The first `render` draws every diagram again, with the new fonts. Generated documents no longer
    name the tool: the old index markers are read, and `index` replaces them.

    <span class="rup-pro-tag">Pro</span> To keep the names your project already has, run
    `migrate --keep-names --write` **before** `index`; see
    [Names the project already had](../pro/naming.md#existing). `check --strict` may fail until the new
    [drawing warnings](../pro/drawing-review.md#what-a-drawing-loses) are solved.

!!! warning "Moving to Pro 2.0"

    <span class="rup-pro-tag">Pro</span> A project documented with 1.x keeps working. Some references of the
    skill change name, so copy the subagents again and update instructions of your own that name
    them. To bring the project to 2.0, see [Move from 1.x to 2.0](../pro/migration.md).

!!! warning "`check --strict` may fail after the upgrade"

    <span class="rup-pro-tag">Pro</span> Pro 1.6 adds warnings on alternative flows, wireframe fields,
    totals and personal data. A project that passed `check --strict` may now fail until they are
    solved. `index` also records the version that wrote the documentation.

## Agents that read an instruction file

Run `instructions` again for each target. It replaces only the delimited block, so the
rest of the file stays as you wrote it:

```console
RUP instructions --target cursor,windsurf
```

## From the 0.x releases

Earlier releases of rup-flow were distributed differently and included features that are
now part of rup-flow Pro: themes, Mermaid, the explorer, code scanning, design,
implementation and traceability artifacts. Version 1.0 starts a clean line with two
editions. Files you generated before stay in your project and the free `check` keeps
working on them; to keep producing those artifacts, use rup-flow Pro.
