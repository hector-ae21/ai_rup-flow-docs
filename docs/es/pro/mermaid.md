---
title: Mermaid y vistas PNG
description: Dibuja todos los diagramas de rup-flow Pro en Mermaid en lugar de PlantUML y añade vistas PNG.
edition: pro
since: "1.0"
---

# Mermaid y vistas PNG

## Mermaid

Elige Mermaid en lugar de PlantUML como lenguaje de los diagramas de un proyecto. Los
documentos, la estructura y las paletas son los mismos; solo cambia el lenguaje de las
fuentes (`.mmd` en lugar de `.puml`).

```console
RUP init --diagram-language mermaid --theme ocean
```

O en la configuración:

```json
{ "diagrams": { "language": "mermaid" } }
```

### Equivalencias { #equivalents }

| Artefacto | Tipo de Mermaid | Notas |
| --- | --- | --- |
| Modelo de dominio, clases de diseño | `classDiagram` con `direction TB` | Niveles mediante `:::level1` a `:::level4` |
| Clases de análisis | `flowchart TB` | Un `subgraph` por capa, sin los símbolos de frontera, control y entidad |
| Ciclo de vida de entidades, especificación | `stateDiagram-v2` | El estado compuesto lleva el nombre del caso de uso; `<<choice>>` por decisión; los caminos se distinguen por su etiqueta |
| Colaboración | `flowchart TB` | Un `subgraph` por capa; etiquetas numeradas en las aristas |
| Secuencia | `sequenceDiagram` | `alt`, `opt` y `loop` |
| Modelo de datos | `erDiagram` | |
| Despliegue | `flowchart TB` con `subgraph` | |
| Diagrama de casos de uso | `flowchart LR` | Mermaid no tiene diagrama de casos de uso, así que se dibuja como un diagrama de flujo con la misma agrupación |

Las etiquetas con paréntesis, dos puntos o saltos de línea van entre comillas.

### Límites { #limits }

Mermaid no puede dibujar parte de lo que hacen las fuentes PlantUML:

- Los símbolos de frontera, control y entidad: la etiqueta nombra el estereotipo.
- Las clases de asociación: la clase se enlaza con los dos extremos y una nota lo dice.
- Las transiciones con color o estilo: en una especificación, solo la etiqueta distingue
  los caminos principal, de fallo y de cancelación.

### Renderizado { #rendering }

- Mermaid lo dibuja el contenedor mermaid-cli, que se descarga la primera vez que lo usas
  (alrededor de 1 GB). Docker debe estar en ejecución.
- Los wireframes siguen siendo maquetas salt de PlantUML, así que `server up` sigue siendo
  necesario en un proyecto Mermaid.
- `render` procesa `.puml` y `.mmd` a la vez; no mezcles lenguajes para un mismo diagrama.

## Vistas PNG { #png-previews }

Una vista rasterizada junto a cada diagrama PlantUML, para las herramientas que no pueden mostrar SVG:

```console
RUP render --preview-png
```

Cada `name.svg` recibe un `name.preview.png`. Las vistas solo existen para PlantUML.

## Salidas { #outputs }

`diagrams.outputs` o `--outputs` admite cualquiera de estas:

| Salida | Produce |
| --- | --- |
| `svg` | La imagen que inserta el Markdown |
| `png` | `.preview.png` junto a cada diagrama PlantUML |
| `html` | El [explorador interactivo](explorer.md) |

## Relacionado { #related }

[Temas](themes.md) · [Línea de comandos](../reference/cli.md)
