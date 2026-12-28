---
title: Idiomas y líneas de producto
description: Mantén la documentación de un proyecto en varios idiomas, o documenta solo lo que una línea de producto cambia respecto a otra.
---

# Idiomas y líneas de producto

Desde la 1.5.0 un proyecto puede tener un árbol de documentación por idioma, y una línea de
producto puede contener solo los documentos que difieren de otra. Ambas cosas son claves de
[`rup.config.json`](../configuration/index.md) y funcionan en las dos ediciones.

## Documentación en español { #documentation-in-spanish }

Con `"docLanguage": "es"`, o `init --lang es`, las plantillas, el índice de casos de uso y el
texto generado se escriben en español, y `check` lee los encabezados y columnas traducidos.
Los demás códigos reciben los ingleses. Los nombres de fichero, los identificadores, las claves
del front matter y los identificadores de PlantUML se mantienen en inglés.

<span class="rup-pro-tag">Pro</span> Desde Pro 2.1.0 ocurre lo mismo con todos los comandos,
diagramas, paneles de estado y comprobaciones de Pro.

## Un árbol por idioma { #languages }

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

El árbol principal es el de `docLanguage`, o la primera entrada de `languages` cuando no hay
ninguno para él. Pon en `outDir` la carpeta del árbol principal. Los árboles comparten nombres
de fichero, identificadores e identificadores de diagramas; los títulos, los nombres visibles,
las etiquetas de relación, las notas y la prosa se escriben en el idioma de cada árbol.

### Comandos { #commands }

`init`, `new`, `index`, `render` y `check` cubren todos los árboles.
<span class="rup-pro-tag">Pro</span> También `explore`, `status`, `context` y `migrate`.

| Opción | Efecto |
| --- | --- |
| `--lang es` | Solo el árbol de ese idioma. Un código sin árbol se rechaza |
| `--out <dir>` | Solo esa carpeta; `languages` se ignora |

```console
RUP init
RUP new use-case createOrder --title "Create order" --actor Customer
RUP render
RUP check
RUP index --lang es
```

La CLI crea los ficheros de cada árbol a partir de sus plantillas. No traduce lo que escribes:
el agente escribe todos los árboles. Un valor pasado en la línea de comandos, como `--title`,
se escribe tal cual en todos.

### Qué compara `check` { #what-check-compares }

`check` se ejecuta sobre cada árbol, y marca con su idioma, como `[es]`, lo que solo tiene un
árbol secundario. Después compara cada árbol secundario con el principal:

| Se compara | Se informa cuando |
| --- | --- |
| Documentos (`.md`, `.puml`, `.mmd`, `.csv`) | Un árbol tiene un fichero que al otro le falta |
| Identificadores, como `UC-001` o `RF-001` | Un documento nombra otros distintos |
| Diagramas | El número de relaciones difiere, en un fichero fuente o en un diagrama dentro de un documento |
| Tablas | Una tabla de un documento tiene un número de filas distinto |
| Etiquetas de dos o más palabras | Un diagrama o una tabla de un documento deja una como la escribe el árbol principal, sin contar el código. Desde 1.6.0 |

Las palabras son traducciones, así que no se espera que los textos de dos árboles coincidan. Un fichero `.csv` se compara por su número de
líneas; `entry-points.csv` <span class="rup-pro-tag">Pro</span> solo se pide al árbol principal.

Un requisito añadido solo al catálogo en inglés:

```text
== check ==
errors: 0
warnings: 2
  - docs/es/01-requirements/requirements.md: ids differ from docs/en: RF-001
  - docs/es/01-requirements/requirements.md: rows of tables differ from docs/en: 1, 1, there 2, 1
```

Los números son las filas de cada tabla del documento, en orden: primero las del árbol que
nombra el principio de la línea y después de `there`, las del principal. Son avisos, así que
`check --strict` falla.

Una etiqueta de un diagrama que se ha quedado en inglés en el árbol en español:

```text
  - docs/es/00-domain-model/y.puml: 2 label(s) of two or more words are the same as in docs/en, such as "Open order list", "open the list": write them in the language of the tree
```

## Líneas de producto { #lines }

Una línea que es casi igual a otra, como una variante que vive en su propia rama, documenta
solo las diferencias. `base` indica de dónde sale el resto:

| Valor de `base` | Los documentos se leen de |
| --- | --- |
| Una referencia de git, como `origin/main` | La misma carpeta de documentación tal como la tiene ese commit |
| Una carpeta, como `../shop` | La documentación del proyecto que hay en esa carpeta |

```json title="rup.config.json"
{
  "project": "shop",
  "outDir": "docs",
  "base": "../shop"
}
```

La carpeta de la línea contiene `rup.config.json` y los documentos que cambia o añade, en las
mismas rutas que en la base. Un fichero de la línea gana al de la base; todos los demás se
heredan.

- `check` trabaja sobre el conjunto: los identificadores, los enlaces y los documentos
  obligatorios se cumplen entre la línea y lo que hereda.
- Un comando que escribe documentos, como `new` o `index`, escribe en la línea solo lo que crea
  o cambia. Los ficheros heredados que no toca no se copian.
- `render` dibuja los diagramas propios de la línea.
- La carpeta de documentación debe estar dentro del proyecto. Un `base` que no es ni una
  carpeta ni una referencia de git, o que no tiene documentación en esa ruta, detiene el comando.
- Una referencia de git debe estar disponible en local: tráela antes, también en CI.

`check` dice cuántos documentos ha heredado y, como consejo, nombra los heredados que citan
ficheros que esta línea no tiene:

```text
== check ==
errors: 0
warnings: 0
advice: 1
  - docs/01-requirements/actors.md: inherited from the base, cites src/orders/create.ts, which this line does not have (it probably differs)
inherited: 10 documents from ../shop
```

`base` y `languages` funcionan juntos: cada árbol hereda del mismo árbol de la base.

## Relacionado { #related }

[Configuración](../configuration/index.md) · [Estructura de carpetas](../reference/folder-structure.md) ·
[Dibujar y revisar diagramas](render-and-check.md)
