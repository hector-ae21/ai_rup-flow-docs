---
title: Themes
description: The eight palettes of rup-flow Pro, how to override colors and fonts, and why diagram sources never carry colors.
edition: pro
since: "1.0"
---

# Themes

Diagram sources never carry colors. Pro applies the look when it draws, so the sources
stay clean and one change restyles everything. Changing the palette redraws every
diagram on the next `render`.

## The palettes

| Preset | Character |
| --- | --- |
| `default` | Neutral blue-gray on white; safe for any document |
| `ocean` | Blues and teals |
| `forest` | Greens, calm and low contrast |
| `sunset` | Warm oranges and reds |
| `grape` | Purples |
| `mono` | Grayscale; prints well in black and white |
| `dark` | Dark background, light lines |
| `high-contrast` | Black on white and yellow, for accessibility |

<div class="rup-gallery" markdown>

<figure markdown>
![Domain model in the default palette](../../assets/gallery/themes/default.svg){ loading=lazy }
<figcaption>default</figcaption>
</figure>

<figure markdown>
![Domain model in the ocean palette](../../assets/gallery/themes/ocean.svg){ loading=lazy }
<figcaption>ocean</figcaption>
</figure>

<figure markdown>
![Domain model in the forest palette](../../assets/gallery/themes/forest.svg){ loading=lazy }
<figcaption>forest</figcaption>
</figure>

<figure markdown>
![Domain model in the sunset palette](../../assets/gallery/themes/sunset.svg){ loading=lazy }
<figcaption>sunset</figcaption>
</figure>

<figure markdown>
![Domain model in the grape palette](../../assets/gallery/themes/grape.svg){ loading=lazy }
<figcaption>grape</figcaption>
</figure>

<figure markdown>
![Domain model in the mono palette](../../assets/gallery/themes/mono.svg){ loading=lazy }
<figcaption>mono</figcaption>
</figure>

<figure markdown>
![Domain model in the dark palette](../../assets/gallery/themes/dark.svg){ loading=lazy }
<figcaption>dark</figcaption>
</figure>

<figure markdown>
![Domain model in the high-contrast palette](../../assets/gallery/themes/high-contrast.svg){ loading=lazy }
<figcaption>high-contrast</figcaption>
</figure>

</div>

## Choosing

```console
RUP themes
RUP render --theme ocean
```

Or in `rup.config.json`:

```json
{ "theme": { "preset": "ocean" } }
```

## Your own colors

Override single colors on top of a preset, in the configuration or with a flag:

| Color | What it paints |
| --- | --- |
| `background` | Page of the diagram |
| `text` | Text |
| `line` | Lines and arrows |
| `border` | Borders of boxes |
| `primary` | Boxes |
| `secondary` | Groups and packages |
| `accent` | Highlights |
| `note` | Notes |
| `success` | Main paths of a specification (`-[bold]->`) |
| `failure` | Failure paths (`-[dashed]->`) |
| `cancel` | Cancel paths (`-[dotted]->`) |
| `layers` | The View, Control, Model and External systems boxes, in that order. Three or four colors; a list of three leaves the preset color for external systems |
| `levels` | Exactly four colors, one per domain-model level |
| `stages` | Exactly five colors, one per stage of the [status panel](status.md): specified, analyzed, designed, implemented, tested. Since Pro 1.6 |

```json
{ "theme": { "preset": "ocean", "colors": { "accent": "#0A7A5A" } } }
```

```console
RUP render --theme ocean --color-accent "#0A7A5A"
```

Colors must be `#RRGGBB`; a wrong value or a wrong number of colors in a list stops the render
with a message.

## Fonts and shape

| Setting | Flag | Default |
| --- | --- | --- |
| `theme.font` | `--font` | A sans-serif stack |
| `theme.fontSize` | `--font-size` | `14` |
| `theme.roundCorner` | none | `6` |

Since 1.5.0 the SVG ends each font in a generic family, and a font the PlantUML server does not have is
left out with a warning; see [Render](../guides/render-and-check.md#render). Since Pro 2.1.0 the
transition labels of statecharts are wrapped, unless the source sets `maxMessageSize`.

## Rules for sources

- Never write colors, `skinparam` color lines, init blocks or `classDef` colors into a
  diagram to style it: that overrides the palette.
- In the domain model, each level package is tagged `<<level1>>` to `<<level4>>` in
  PlantUML (`:::level1` in Mermaid) and the renderer colors it from `levels`.
- Stereotypes such as `<<boundary>>`, `<<control>>` and `<<entity>>` are content and
  stay.
- The layer boxes are tagged `<<viewLayer>>`, `<<controlLayer>>`, `<<modelLayer>>` and
  `<<externalLayer>>`. Those stereotypes and the line styles of a specification are what
  the renderer colors, so keep them.
- Wireframes are PlantUML salt layouts and are not themed.

## Related

[Mermaid and PNG previews](mermaid.md) · [The interactive explorer](explorer.md) ·
[Configuration](../configuration/index.md)
