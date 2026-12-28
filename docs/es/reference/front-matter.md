---
title: Front matter e identificadores
description: Las claves de front matter de cada documento y los identificadores estables que asigna rup-flow.
---

# Front matter e identificadores

## Front matter

La ficha de un caso de uso empieza con un bloque como este:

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

| Clave | Valores | Significado |
| --- | --- | --- |
| `id` | `UC-001`, etc. | Identificador estable |
| `name` | camelCase | Nombre de la carpeta del caso de uso |
| `title` | texto | Título legible |
| `actor` | nombres, separados por comas | Actores principales |
| `package` | texto | Grupo de casos de uso relacionados |
| `status` | `draft`, `reviewed`, `approved` | Estado de revisión; el agente nunca lo asciende |
| `origin` | `requirements`, `code`, `diagram` | De dónde procede el contenido; lo escribe `new use-case --origin`. Desde 1.4.1 |
| `sourceOfTruth` | `model`, `code` | `model`: manda el modelo y el código, si lo hay, debe seguirlo. `code`: el modelo describe el código |
| `requirement` | `RF-001` | Requisito al que sirve el caso de uso; vacío hasta que se indique |
| `includes`, `extends` | nombres de casos de uso | Relaciones que se dibujan en los diagramas de casos de uso |
| `entryPoints` | puntos de entrada, separados por comas | <span class="rup-pro-tag">Pro</span> Puntos de entrada del código que cubre el caso de uso. Desde Pro 1.4 |
| `layout` | `single` | <span class="rup-pro-tag">Pro</span> La ficha contiene todas las disciplinas del caso de uso. Desde Pro 2.0 |
| `interface` | `screens`, `api`, `commands` | <span class="rup-pro-tag">Pro</span> Cómo se accede al caso de uso; sustituye a la configuración. Desde Pro 1.6 |

El índice de casos de uso y `check` leen `id`, `title`, `actor`, `package`, `status`,
`requirement`, `includes` y `extends`.

### Nombres de los actores { #actor-names }

`actor` contiene identificadores. Desde 1.6.0 la fila `Actor` de la tabla de información de una ficha
puede dar a cada uno un nombre legible, en cualquier idioma y en el mismo orden, que muestran entonces
el índice de casos de uso y los diagramas. Ejecuta `index` después de actualizar un proyecto que ya lo
haga.

```markdown
| Field | Value |
| --- | --- |
| Actor | File manager |
```

Aquí el front matter sigue diciendo `actor: FileManager`.

### YAML válido { #valid-yaml }

Desde 1.6.0 `check` falla ante un front matter que no es YAML válido, con su fichero y su línea:

```text
errors: 1
  - docs/rup/01-requirements/use-cases/openFile/README.md:4: front matter is not valid YAML, an unquoted value holds ": ": put the value in double quotes
```

Pon entre comillas dobles un valor que contenga dos puntos seguidos de un espacio o empiece por `{` o
`[`, y el que contenga un espacio antes de `#`, que un lector de YAML toma como el principio de un
comentario. `new use-case` escribe esos
valores entre comillas.

```yaml
title: "Order: confirm"
```

## Otros documentos { #other-documents }

| Documentos | Front matter |
| --- | --- |
| README de dominio, requisitos y análisis, actores, catálogo de requisitos | `id`, `status`, `origin`, `sourceOfTruth` |
| README de diseño, configuración del proyecto, README de implementación, mapa del código, perfil del proyecto <span class="rup-pro-tag">Pro</span> | `id`, `status`, `origin`, `sourceOfTruth` |
| Fichas de análisis, diseño e implementación de un caso de uso <span class="rup-pro-tag">Pro</span> | `id`, `name`, `title`, `status`, `origin`, `sourceOfTruth` |
| Registros de decisiones <span class="rup-pro-tag">Pro</span> | `id`, `status` |
| README raíz, preguntas abiertas, README de calidad, informe de auditoría | ninguno |

## Identificadores { #identifiers }

| Prefijo | Significado |
| --- | --- |
| `RF-001` | Requisito funcional |
| `RNF-001` | Requisito no funcional |
| `UC-001` | Caso de uso |
| `RN-001` | Regla de negocio |
| `Q-001` | Pregunta abierta |
| `DEC-001` | Registro de decisión <span class="rup-pro-tag">Pro</span> |
| `TC-001` | Caso de prueba <span class="rup-pro-tag">Pro</span> |

No reutilices ni renumeres nunca un identificador. Marca como `retired` el que se retire.
Los prefijos salen de `ids` en la [configuración](../configuration/index.md).
