---
title: Línea de comandos
description: Todos los comandos y opciones de la CLI de rup-flow, en Free y Pro.
---

# Línea de comandos

Ejecuta la CLI desde la raíz del proyecto. En lo que sigue, `RUP` equivale a
`node <skill-dir>/scripts/rup.mjs`, donde `<skill-dir>` es la carpeta que contiene
`SKILL.md`.

```console
RUP <command> [arguments] [flags]
```

Los comandos y opciones marcados con <span class="rup-pro-tag">Pro</span> solo existen
en la edición Pro. En la edición gratuita se detienen con un mensaje que menciona Pro y
terminan con el código `1`.

## Comandos { #commands }

| Comando | Edición | Efecto |
| --- | --- | --- |
| `init` | <span class="rup-free-tag">Free</span> | Crea `rup.config.json` y el esqueleto de la documentación. Nunca sobrescribe un fichero. <span class="rup-pro-tag">Pro</span>: a la medida de un [perfil](../pro/profiles.md). |
| `new use-case <camelName>` | <span class="rup-free-tag">Free</span> | Genera las fichas de un caso de uso y actualiza el índice. Free: ficha de requisitos y especificación. <span class="rup-pro-tag">Pro</span>: además, fichas de análisis, diseño e implementación, wireframes, colaboración y secuencia, o una [ficha de un solo fichero](../pro/single-file.md) con el perfil `essential`. |
| `index` | <span class="rup-free-tag">Free</span> | Regenera el índice de casos de uso a partir de las fichas. <span class="rup-pro-tag">Pro</span>: también los diagramas de casos de uso. |
| `render` | <span class="rup-free-tag">Free</span> | Dibuja cada fuente `.puml` en un `.svg` mediante el servidor PlantUML. <span class="rup-pro-tag">Pro</span>: con tema, además de Mermaid y PNG. |
| `check` | <span class="rup-free-tag">Free</span> | Verifica la estructura, los enlaces y los diagramas. <span class="rup-pro-tag">Pro</span>: además, comprobaciones de trazabilidad y de realización. |
| `editions` | <span class="rup-free-tag">Free</span> | Muestra el catálogo y lo que incluye la instalación. |
| `version` | <span class="rup-free-tag">Free</span> | Muestra la edición y la versión; con `--json`, para máquinas. |
| `instructions --target <t>` | <span class="rup-free-tag">Free</span> | Añade o actualiza el bloque de rup-flow en un fichero de instrucciones de agente. |
| `server up` / `server down` / `server health` | <span class="rup-free-tag">Free</span> | Arranca o detiene el contenedor de PlantUML, o verifica que renderiza. |
| `health` | <span class="rup-free-tag">Free</span> | Verifica que el servidor PlantUML renderiza. |
| `config` | <span class="rup-free-tag">Free</span> | Muestra la configuración resuelta. |
| `explore` | <span class="rup-pro-tag">Pro</span> | Genera `explorer.html`, el visor interactivo de todos los diagramas. |
| `themes` | <span class="rup-pro-tag">Pro</span> | Lista las paletas; con `--json`, para máquinas. |
| `scan` | <span class="rup-pro-tag">Pro</span> | Inventario de la base de código, la entrada de De código a RUP. |
| `template <path>` | <span class="rup-pro-tag">Pro</span> | Muestra o escribe una plantilla, o las lista. Desde Pro 1.3. |
| `context <Actor>` | <span class="rup-pro-tag">Pro</span> | Genera el diagrama de contexto de un actor. Desde Pro 1.4. |
| `coverage` | <span class="rup-pro-tag">Pro</span> | Puntos de entrada cubiertos por un caso de uso, excluidos y sin cubrir. Desde Pro 1.4. |
| `new use-cases --from <csv>` | <span class="rup-pro-tag">Pro</span> | Crea los casos de uso de una tabla. Desde Pro 1.6. |
| `status` | <span class="rup-pro-tag">Pro</span> | Escribe el panel de estado: hasta dónde ha llegado cada caso de uso. Desde Pro 1.6. |
| `migrate` | <span class="rup-pro-tag">Pro</span> | Lleva un proyecto de 1.x a 2.0, o cambia su perfil; sin `--write`, solo simula. Desde Pro 2.0. |

`new`, `index`, `render`, `check` y los comandos de Pro que trabajan sobre un proyecto se detienen si no
hay `rup.config.json`: ejecuta antes `init` en la raíz del proyecto o indica `--root`.

Sin un comando, la CLI muestra su modo de uso.
Desde 1.5.0, `<command> --help` muestra el modo de uso y no ejecuta nada.

## Opciones comunes { #common-flags }

| Opción | Significado |
| --- | --- |
| `--root <dir>` | Raíz del proyecto. Por defecto, el directorio más cercano con `rup.config.json`, desde el actual hacia arriba. |
| `--out <dir>` | Directorio de la documentación, relativo a la raíz (sobrescribe `outDir`). Con `languages`, solo esa carpeta. |
| `--lang <code>` | Idioma de los documentos (sobrescribe `docLanguage`). Con [`languages`](../guides/languages-and-lines.md#languages), solo el árbol de ese idioma. |
| `--project <name>` | Nombre del proyecto que aparece en los títulos. |
| `--code-root <dir>` | Dónde está el código (sobrescribe `codeRoot`). |
| `--plantuml-url <url>` | Dirección del servidor PlantUML. |
| `--force` | Vuelve a dibujar los diagramas que ya están al día. |

## Opciones de Pro <span class="rup-pro-tag">Pro</span> { #pro-flags-pro data-toc-label="Opciones de Pro" }

| Opción | Significado |
| --- | --- |
| `--theme <preset>` | Paleta: `default`, `ocean`, `forest`, `sunset`, `grape`, `mono`, `dark` o `high-contrast`. |
| `--color-<name> "#RRGGBB"` | Sobrescribe un color: `background`, `text`, `line`, `border`, `primary`, `secondary`, `accent`, `note`, `success`, `failure` o `cancel`. |
| `--font <name>`, `--font-size <n>` | Familia y tamaño de la fuente de los diagramas. |
| `--diagram-language plantuml\|mermaid` | Lenguaje de las fuentes de los diagramas. |
| `--outputs svg,png,html` | Lo que produce `render`: SVG, vistas PNG, el explorador. |
| `--preview-png` | Añade vistas PNG a las salidas. |
| `--profile essential\|complete\|large` | Tamaño de la documentación, en `init` y `migrate`. Desde Pro 2.0. |
| `--include-tooling` | Analiza también las carpetas `tools/`, `scripts/` y de benchmarks, en `scan`, `coverage` y `check`. Desde Pro 1.4. |
| `--keep-names` | Registra en `naming.existing` los nombres fuera del esquema de nombres, en `migrate`. Desde Pro 2.1.0. |

## `init`

```console
RUP init --out docs/rup --lang es --project shop
```

Sin `--code-root`, `codeRoot` es `src` cuando esa carpeta existe.

Un `--code-root` absoluto se escribe como una ruta relativa al proyecto, para que la
configuración se pueda compartir. Cuando no es posible, porque el código está en otra
unidad, `init` avisa. Desde 1.4.1.

Crea la configuración y el esqueleto. Los ficheros que ya existen se omiten. El informe
enumera lo que se ha creado; en la edición gratuita indica además cuántos artefactos hay
disponibles en Pro.

<span class="rup-pro-tag">Pro</span> Desde Pro 2.0 escribe el esqueleto de un [perfil](../pro/profiles.md): el de
`--profile`, el de la configuración o, en un proyecto nuevo, el propuesto según su tamaño, con
el motivo. Un proyecto creado sin perfil sigue sin él. Cuando `rup.config.json` ya existe,
`--profile` con un perfil distinto del suyo, o cuando no tiene ninguno, no escribe nada, sale
con el código `1` y remite a `migrate --profile`. Una biblioteca nueva recibe
`interface: api`.

<span class="rup-pro-tag">Pro</span> Desde Pro 2.0.1, en un proyecto nuevo en el que encuentra ficheros de código, `init`
fija `origin: code` salvo que se indique otro origen. Usa `--origin requirements` cuando
los requisitos van primero.

## `new use-case`

```console
RUP new use-case createOrder --title "Create order" --actor Customer --package Ordering --goal "Place an order"
```

| Opción | Significado |
| --- | --- |
| `--title <text>` | Título de la ficha. Por defecto, el nombre. |
| `--actor <names>` | Actores, separados por comas. Por defecto, `Actor`. |
| `--package <name>` | Paquete. Por defecto, `General`. |
| `--goal <text>` | El objetivo en una frase. |
| `--requirement <id>` | Identificador del requisito. Sin él, el caso de uso no tiene ninguno. |
| `--interface <kinds>` <span class="rup-pro-tag">Pro</span> | Cómo se accede al caso de uso: `screens`, `api`, `commands`. Desde Pro 1.6. |
| `--includes <names>`, `--extends <names>` | Nombres de casos de uso relacionados. |
| `--id <UC-xxx>` | Fuerza el identificador en lugar del siguiente libre. |
| `--origin <origin>` | `requirements`, `code` o `diagram`. Por defecto, el `origin` de la configuración o `requirements`. Con `code`, el código es la fuente de verdad. Desde 1.4.1. |
| `--discipline <list>` <span class="rup-pro-tag">Pro</span> | Qué fichas crear: `requirements,analysis,design,implementation`. |

El nombre debe estar en camelCase y formado por letras y dígitos. En caso contrario, el
comando falla. <span class="rup-pro-tag">Pro</span> añade además la fila del caso de uso
a la tabla de trazabilidad.

## `new use-cases` <span class="rup-pro-tag">Pro</span> { #new-use-cases }

Desde Pro 1.6.

```console
RUP new use-cases --from docs/rup/01-requirements/operations.csv
```

Crea los casos de uso de una tabla CSV y deja como están los que ya tienen ficha. Consulta
[Muchos casos de uso a la vez](../pro/use-case-cards.md#many-use-cases-at-once).

## `render`

```console
RUP render --path docs/rup/00-domain-model --force
```

| Opción | Significado |
| --- | --- |
| `--path <dir>` | Renderiza solo este directorio. |
| `--force` | Vuelve a dibujar todo. |

Un cambio de paleta vuelve a dibujar todo automáticamente. El código de salida es `1`
cuando falla algún diagrama.

<span class="rup-pro-tag">Pro</span> Desde Pro 2.0.1, una vista PNG que falta se escribe aunque su SVG esté al día.

## `check`

`--strict` hace que las advertencias provoquen el fallo del comando. Sin esa opción, solo
lo provocan los errores. Lo que informa se enumera en
[Dibujar y revisar diagramas](../guides/render-and-check.md).

Desde 1.5.0, con [`languages`](../guides/languages-and-lines.md#what-check-compares) comprueba todos los árboles y los
compara, y con [`base`](../guides/languages-and-lines.md#lines) comprueba la línea junto con lo que hereda.

Desde 1.6.0 falla ante un [front matter que no es YAML válido](front-matter.md#valid-yaml) y avisa de
los elementos dibujados sin nombre, de los ficheros dibujados cuya fuente de diagrama ya no está y,
con `languages`, de las etiquetas que un árbol deja como las escribe el principal.

<span class="rup-pro-tag">Pro</span> Un tipo de hallazgo con más de diez casos se imprime una vez, con su número y
algunos ejemplos; `--all` los enumera todos. Desde Pro 1.4.

<span class="rup-pro-tag">Pro</span> También se revisan los diagramas dibujados, y lo que
cuesta leer se imprime como `advice`, que nunca hace fallar el comando, ni siquiera con
`--strict`. Consulta [Revisión del dibujo](../pro/drawing-review.md). Desde Pro 1.5.

<span class="rup-pro-tag">Pro</span> Desde Pro 1.6 sigue además los
[flujos alternativos y los campos de los wireframes](../pro/flow-tracing.md) y comprueba
[lo que dicen los documentos](../guides/render-and-check.md#what-the-documents-say). Un proyecto
que pasaba `check --strict` puede fallar después de actualizar.

<span class="rup-pro-tag">Pro</span> Desde Pro 2.0.1 verifica además las
[citas `path:line`](../guides/render-and-check.md#what-the-documents-say) de los documentos
e informa de las etiquetas de relación que un [dibujo](../pro/drawing-review.md) ha perdido.

<span class="rup-pro-tag">Pro</span> Desde Pro 2.1.0, `check` y `render` avisan de
[lo que pierde un dibujo](../pro/drawing-review.md#what-a-drawing-loses).

<span class="rup-pro-tag">Pro</span> Desde Pro 2.2.0 los hallazgos que acepta [`naming.existing`](../pro/naming.md#existing)
no son avisos: `check` imprime `accepted: n`, y `--all` los lista.

## `status` <span class="rup-pro-tag">Pro</span> { #status }

Desde Pro 1.6.

```console
RUP status
RUP render
```

Escribe el [panel de estado](../pro/status.md) en la carpeta de calidad.

## `migrate` <span class="rup-pro-tag">Pro</span> { #migrate }

Desde Pro 2.0.

```console
RUP migrate
RUP migrate --write
```

Lista lo que cambiaría en un proyecto documentado con 1.x, o al cambiar de perfil, y con
`--write` lo hace. Fija el perfil y añade los documentos que pide; al pasar a un perfil mayor
añade el esqueleto que falta, y con `essential` pone cada caso de uso en un fichero. Los
identificadores no cambian. `--profile` elige el perfil. Consulta
[Cambiar de perfil](../pro/profiles.md#change-the-profile) y
[Pasar de 1.x a 2.0](../pro/migration.md).

Desde Pro 2.1.0, `migrate` lista además los nombres fuera del esquema de nombres, y `--keep-names` los
registra. Desde Pro 2.2.0 lo hace sea cual sea la versión que escribió la documentación. Consulta
[Nombres que el proyecto ya tenía](../pro/naming.md#existing).

## `explore` <span class="rup-pro-tag">Pro</span>

Escribe `explorer.html` en el directorio de la documentación: un solo fichero, sin
servidor y sin red. Usa `--outputs svg,html` para generarlo después de cada `render`. Sus
funciones están en [El explorador interactivo](../pro/explorer.md).

## `scan` <span class="rup-pro-tag">Pro</span>

```console
RUP scan --code-root src --write
```

Muestra, o con `--write` guarda como `04-implementation/code-inventory.json`
(`05-quality/code-inventory.json` con el perfil `essential`, desde Pro 2.0.1), las
extensiones, los manifiestos y las entidades, puntos de entrada, servicios, persistencia,
tests y contratos candidatos del código. `--limit <n>` limita cada muestra (60 por
defecto). Desde Pro 2.0 dice además en `proposedProfile` qué [perfil](../pro/profiles.md)
encaja, y lista las [exportaciones de una biblioteca](../pro/use-case-discovery.md#libraries). Desde Pro 1.6 reconoce los modelos de Prisma y de ORM y los servicios con nombre de
fichero, y mira también los esquemas, contratos y pruebas de las carpetas junto a la raíz del código,
como `prisma`, `migrations`, `contracts` o `test`. Desde Pro 1.4 enumera además los
[puntos de entrada](../pro/use-case-discovery.md#entry-point-coverage). El agente lo lee para empezar [De código a RUP](../pro/code-to-rup.md).

## `context` <span class="rup-pro-tag">Pro</span> { #context }

Desde Pro 1.4.

```console
RUP context Customer
```

Crea `01-requirements/context-customer.puml`, sin sobrescribirlo nunca, y actualiza el
índice. Consulta [Descubrimiento de casos de uso](../pro/use-case-discovery.md#context-diagrams).

## `coverage` <span class="rup-pro-tag">Pro</span> { #coverage }

Desde Pro 1.4.

```console
RUP coverage
RUP coverage --write
RUP coverage --json
```

Compara los puntos de entrada del código con los casos de uso. `--write` añade una fila a
`05-quality/entry-points.csv` por cada uno sin cubrir. Consulta
[Cobertura de puntos de entrada](../pro/use-case-discovery.md#entry-point-coverage).

Desde Pro 2.0.1, `*/name` reclama la exportación `name` de todos los módulos de una
[biblioteca](../pro/use-case-discovery.md#libraries).

## `template` <span class="rup-pro-tag">Pro</span> { #template }

Desde Pro 1.3.

```console
RUP template packs/nestjs/module.ts
RUP template domains/booking/domain-model.puml --out docs/rup/00-domain-model/domain-model.puml
RUP template --list orms/prisma
```

Las plantillas de cada [paquete de framework o guía de ORM](../pro/packs.md),
[biblioteca de dominio](../pro/domain-libraries.md) y carpeta del esqueleto se distribuyen
juntas en un `TEMPLATES.md`. Este comando devuelve exactamente una.

| Argumento u opción | Significado |
| --- | --- |
| `<path>` | Muestra esa plantilla en la salida, byte a byte. |
| `--out <file>` | En su lugar, la escribe en un fichero, relativo a la raíz. Nunca sobrescribe uno existente: el comando se detiene con el código `1`. |
| `--list [prefix]` | Lista las rutas, todas o las que empiezan por el prefijo. |

Desde Pro 2.1.0, una ruta puede omitir la carpeta `templates/`.

## `instructions`

```console
RUP instructions --target agents,claude,gemini
```

Sin `--target`, lista los destinos. `--skill-path <dir>` fija dónde dice el bloque que
está la skill. Todos los destinos están en
[Agentes compatibles](../getting-started/compatible-agents.md).

## `version` y `editions` { #version-and-editions }

```console
RUP version
RUP editions --json
```

`version` muestra `rup-flow free 1.6.1` o, en Pro, `rup-flow Pro 2.2.1 (built on
rup-flow free 1.6.1)`. Con `--json`, muestra la edición y las versiones en formato JSON.
`editions` muestra el catálogo como una lista de comprobación de lo que incluye la
instalación.

## `server`

Necesita Docker con Compose. El puerto sale de `plantuml.url`.

```console
RUP server up
RUP server health
RUP server down
```

`server health` es la misma comprobación que `health`, y cualquier otra acción se rechaza. Desde 1.4.1.

## Códigos de salida { #exit-codes }

| Código | Significado |
| --- | --- |
| `0` | Hecho. |
| `1` | Ha fallado una comprobación o un renderizado, o el comando se ha detenido (entrada no válida, falta el servidor, una capacidad que pertenece a Pro). |
