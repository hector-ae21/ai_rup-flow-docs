---
title: Dibujar y revisar diagramas
description: Arranca el servidor PlantUML, renderiza los diagramas y lee la salida de check.
---

# Dibujar y revisar diagramas

## Arranca el servidor { #start-the-server }

Los diagramas son fuentes PlantUML. Un contenedor Docker local los dibuja:

```console
node scripts/rup.mjs server up --root .
node scripts/rup.mjs health --root .
```

`health` renderiza un diagrama de prueba y muestra `OK` cuando el servidor se puede usar. Detén
el servidor con `server down`.

Desde 1.4.1, `server health` hace lo mismo que `health`.

El contenedor publica su puerto solo en `127.0.0.1` y se ejecuta con el perfil de
seguridad `SANDBOX`, que bloquea el acceso a ficheros y URL desde los diagramas.

## Renderiza { #render }

```console
node scripts/rup.mjs render --root .
```

Cada `name.puml` se convierte en un `name.svg` a su lado. Los diagramas que ya están al día se omiten;
usa `--force` para redibujarlo todo, o `--path <dir>` para renderizar una carpeta. Un
fichero con varios bloques `@start…/@end…` genera `name-01.svg`, `name-02.svg`.

Desde 1.5.0, cada fuente de un SVG termina en una familia genérica, con fuentes instaladas tan anchas
como las que midió PlantUML, así que el texto conserva su forma cuando el diagrama se muestra como
imagen. Una fuente que el servidor PlantUML no tiene se deja fuera, y `render` lo dice:

```text
warnings: 1
  - the PlantUML server does not have the font "Inter": diagrams are measured with its default one and shown with Verdana or DejaVu Sans
```

## Comprueba { #check }

```console
node scripts/rup.mjs check --root .
```

| Mensaje | Significado | Solución |
| --- | --- | --- |
| `broken link` | Un enlace Markdown apunta a un fichero que no existe | Corrige el enlace o crea el fichero |
| `unbalanced @start/@end` | La fuente de un diagrama está cortada | Completa la fuente |
| `no rendered SVG` | Una fuente aún no tiene imagen | Ejecuta `render` |
| `use-case index is stale` | Una ficha ha cambiado desde que se generó el índice | Ejecuta `index` |
| `missing, ... has it`, `differ from` | Los árboles de dos [idiomas](languages-and-lines.md#what-check-compares) no coinciden | Pon al día el otro árbol |
| `inherited from the base, cites` | Un [documento heredado](languages-and-lines.md#lines) cita un fichero que a esta línea le falta; es un consejo | Escribe ese documento en la línea |
| `unresolved template placeholder` | Queda un `{{name}}` en un documento | Rellénalo |
| `diagram not rendered yet` | Un documento enlaza la imagen de una fuente que no la tiene | Ejecuta `render` |
| `not a recognised Mermaid diagram type` <span class="rup-pro-tag">Pro</span> | Una fuente `.mmd` no empieza por un tipo de diagrama | Corrige la primera línea |
| `missing README.md` | Una carpeta de caso de uso no tiene ficha | Crea la ficha |
| `requirements README has no id in front matter` | A una ficha de caso de uso le falta su identificador | Añade `id` |
| `front matter is not valid YAML` | El front matter de un documento no se puede leer como YAML; es un error. Desde 1.6.0 | Pon el valor entre [comillas dobles](../reference/front-matter.md#valid-yaml) |
| `drawn without a name` | Un diagrama dibuja un elemento con el nombre vacío, como `state " " as Waiting`. Desde 1.6.0 | Escribe el nombre con el que lo llamaría un lector |
| `are the same as in` | Un árbol de otro [idioma](languages-and-lines.md#what-check-compares) deja etiquetas del principal. Desde 1.6.0 | Escribe cada etiqueta en el idioma del árbol |
| `rendered file without a diagram source` | Queda el dibujo de una fuente que ya no está. Desde 1.6.0 | Elimina el fichero o recupera la fuente |
| `no analysis realization`, `no design realization` <span class="rup-pro-tag">Pro</span> | Un caso de uso aún no tiene realización | Escribe la ficha |
| `not in traceability.csv` <span class="rup-pro-tag">Pro</span> | Un caso de uso no tiene fila de trazabilidad | Añade la fila |
| `empty "code"`, `empty "test"` <span class="rup-pro-tag">Pro</span> | Una fila de trazabilidad tiene un hueco | Rellena la celda |
| `traceability.csv not found` <span class="rup-pro-tag">Pro</span> | Falta la tabla de trazabilidad | Ejecuta `init` |
| `transition ... has no use case` <span class="rup-pro-tag">Pro</span> | Una transición de contexto no nombra un caso de uso | Nómbralo o añade el caso de uso que falta |
| `in no context diagram` <span class="rup-pro-tag">Pro</span> | Ningún actor llega al caso de uso | Añade su transición |
| `neither use case nor reason` <span class="rup-pro-tag">Pro</span> | Una fila de la tabla de operaciones está sin responder | Indica el caso de uso, el motivo o la pregunta abierta |
| `no use case covers it` <span class="rup-pro-tag">Pro</span> | Un punto de entrada del código no lo reclama nadie | Añade `entryPoints` a una ficha o una fila a `entry-points.csv` |
| `not found in the code` <span class="rup-pro-tag">Pro</span> | Un punto de entrada reclamado no existe | Corrige el nombre o quita la referencia |
| `is not camelCase, verb first` <span class="rup-pro-tag">Pro</span> | Un mensaje de colaboración a un control, una entidad o un repositorio no es una operación | Escríbelo como `verbObject(parameters)` |
| `is not PascalCase` <span class="rup-pro-tag">Pro</span> | Un estado de ciclo de vida, o una entidad, no está en PascalCase | Renómbralo |
| `should be named ...View`, `no control named ...Controller` <span class="rup-pro-tag">Pro</span> | Una colaboración no sigue el [esquema de nombres](../pro/naming.md) | Renombra en un paso aparte |
| `does not exist` <span class="rup-pro-tag">Pro</span> | Una referencia a un caso de uso, una regla o un requisito no lleva a nada; es un error | Defínelo o corrige la referencia |
| `the use-case index comes from an earlier version` <span class="rup-pro-tag">Pro</span> | El índice lo escribió una versión anterior de Pro | Ejecuta `index` |
| `advice` <span class="rup-pro-tag">Pro</span> | Un diagrama dibujado cuesta de leer; nunca hace fallar la comprobación | Consulta [Revisión del dibujo](../pro/drawing-review.md) |
| `flow`, `branch`, `field` <span class="rup-pro-tag">Pro</span> | Un flujo alternativo o un campo de un wireframe se pierde por el camino | Consulta [Ramas y campos](../pro/flow-tracing.md) |
| `the status panel is out of date` <span class="rup-pro-tag">Pro</span> | La documentación ha cambiado desde que `status` escribió el panel | Ejecuta `status` |
| `cites ...` <span class="rup-pro-tag">Pro</span> | Una cita `path:line` nombra un fichero o una línea que no existe | Corrige la cita |
| `is not in the rendered SVG`, `run into each other`, `is crossed by` <span class="rup-pro-tag">Pro</span> | El dibujo [pierde algo](../pro/drawing-review.md#what-a-drawing-loses) de lo que dice su fuente | Cambia la fuente y vuelve a dibujar |
| `run over each other` <span class="rup-pro-tag">Pro</span> | Dos líneas de relación de un dibujo no se distinguen una de otra. Desde Pro 2.2.1 | Cambia la dirección de una de las relaciones y vuelve a dibujar |
| `no entry point recognized` <span class="rup-pro-tag">Pro</span> | El proyecto tiene código y [no se ha encontrado ningún punto de entrada](../pro/use-case-discovery.md#entry-point-coverage) | Añade filas a `entry-points.csv` o corrige `codeRoot` |

Desde Pro 2.0, en un proyecto con [perfil](../pro/profiles.md) se comprueban además sus
[documentos del proyecto](../pro/project-documents.md).

`check --strict` convierte las advertencias en un código de salida de error, algo adecuado para CI.

## Lo que dicen los documentos { #what-the-documents-say }

<span class="rup-pro-tag">Pro</span> Desde Pro 1.6, `check` lee además el texto.

- **Totales.** Un total escrito a mano que no coincide con el contenido, como "5 use cases" cuando
  hay cuatro, es una advertencia. Escribe `<!-- count:use-cases -->4<!-- /count -->` y `index` lo
  mantiene; `actors`, `requirements`, `rules` y `entities` funcionan igual.
- **Datos personales y secretos.** Las direcciones de correo, los hosts privados, las direcciones
  IP, las carpetas personales y los tokens o claves de la documentación son advertencias, con el
  valor enmascarado. Las direcciones reservadas para ejemplos se admiten. Pon en `privacy.ignore`
  los valores que puedan quedarse.
- **Lenguaje.** Requisitos y análisis dicen qué, no cómo. Los protocolos, almacenes de datos,
  frameworks y nombres de fichero que aparezcan en ellos son un consejo; pon en `language.ignore`
  las palabras que pertenezcan a tu dominio.
- **Citas.** Desde Pro 2.0.1, cada cita `path:line` o `path:line-line` se busca desde la raíz del
  código, el proyecto y el repositorio del código. Un fichero o una línea que faltan son un
  consejo, y un error con `--strict`. No se verifica nada cuando la raíz del código no está.
- **Versión.** `init` e `index` registran la edición y la versión en `writtenBy`. La documentación
  escrita por una versión anterior recibe el consejo de ejecutar `index`.
- **Diagramas.** Un estado de contexto con más de dos transiciones de vuelta a sí mismo, y una
  colaboración que dibuja abajo al actor que empieza, reciben un consejo.
- **Especificaciones.** Desde Pro 2.0, una especificación que sigue siendo la plantilla es un
  consejo, y también las especificaciones con la misma estructura al quitar sus nombres: cada
  caso de uso tiene sus propias situaciones y ramas. Lo segundo compara diagramas de estados con
  tres transiciones o más.

Las advertencias hacen fallar el comando con `--strict`; los consejos, nunca.

```json title="rup.config.json"
{ "language": { "ignore": ["SQL"] }, "privacy": { "ignore": ["support@shop.io"] } }
```

## Lo que `check` no hace { #what-check-does-not-do }

Valida la estructura y los enlaces. No demuestra que el UML sea semánticamente
correcto ni que las líneas no se crucen. Mira las imágenes generadas.
