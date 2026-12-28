---
title: Fichas de casos de uso
description: Las fichas de un caso de uso en rup-flow Pro, cuatro o un solo fichero, y cómo se enlazan entre sí.
edition: pro
since: "1.0"
---

# Fichas de casos de uso

En la edición gratuita un caso de uso tiene una sola ficha, la de requisitos. En Pro tiene
una ficha por disciplina, así que la historia de un caso de uso se puede seguir desde el
requisito hasta el test.

| Ficha | Carpeta | Contiene |
| --- | --- | --- |
| Requisitos | `01-requirements/use-cases/<name>` | Actor, objetivo, flujos, reglas, especificación, wireframes |
| Análisis | `02-analysis/use-cases/<name>` | Clases participantes, cada una con una responsabilidad, y colaboración |
| Diseño | `03-design/use-cases/<name>` | Los elementos que lo realizan, secuencia, camino de fallo |
| Implementación | `04-implementation/use-cases/<name>` | Ubicaciones en el código, tabla de tests |

Desde Pro 2.0 esta es la disposición de los [perfiles](profiles.md) `complete` y `large`; con
`essential`, un caso de uso es [un solo fichero](single-file.md).

`RUP new use-case <name>` crea las cuatro, asigna el siguiente identificador, añade la fila
a la tabla de trazabilidad y actualiza el índice.

## Muchos casos de uso a la vez { #many-use-cases-at-once }

Desde Pro 1.6.

```console
RUP new use-cases --from docs/rup/01-requirements/operations.csv
```

`operations.csv` sirve tal cual: cada caso de uso de su columna `use_case` recibe sus fichas, y la
entidad pasa a ser el paquete. Una tabla propia necesita una columna `use_case` o `name` y puede
añadir `title`, `actor`, `package`, `goal`, `requirement`, `includes`, `extends` e `interface`, con
varios nombres en una celda separados por `;`.

```csv
name,title,actor,package
createOrder,Create order,Customer,Ordering
shipOrder,Ship order,Warehouse,Fulfilment
```

Un caso de uso que ya tiene ficha se deja como está.

## Interfaz { #interface }

Desde Pro 1.6, `interface` indica cómo se accede al sistema: `screens` (por defecto), `api` o
`commands`, varios separados por comas. Se fija en la
[configuración](../configuration/index.md), y una ficha, o `--interface` al crearla, lo
sustituye. Sin `screens` no hay wireframes, y la frontera de un actor humano es la API o el
comando, como `OrderingApi` o `CreateOrderCommand`.

## Una tabla de navegación { #one-navigation-table }

Todas las fichas de un caso de uso empiezan con la misma tabla, para que pases de una
disciplina a otra sin buscar ficheros:

```text
| Overview | Requirements | Analysis | Design | Implementation | Tests |
```

La disciplina actual aparece en negrita y las demás son enlaces; Overview abre el diagrama
general de casos de uso y Tests abre la tabla de tests de la ficha de implementación. La
tabla se genera sola; no la reescribas.

## El índice { #the-index }

El README de requisitos contiene, entre marcadores `use-cases:start` / `use-cases:end`, una tabla
generada con el identificador, el caso de uso, los actores, el paquete, el requisito, los
enlaces a las tres fichas de realización y el estado. Debajo están los diagramas de casos
de uso: uno general y, cuando hay varios actores, uno por actor. Desde Pro 1.4 enlaza
además cada actor con su [diagrama de contexto](use-case-discovery.md#context-diagrams),
indica cuántos casos de uso y actores contiene, y una ficha reclama sus
[puntos de entrada](use-case-discovery.md#entry-point-coverage) con la clave
`entryPoints`. `RUP index` lo regenera
todo cuando cambia el front matter de una ficha, y `check` avisa cuando está
desactualizado.

## Front matter que gobierna los diagramas { #front-matter-that-drives-the-diagrams }

| Clave | Efecto |
| --- | --- |
| `actor` | Separados por comas; cada actor se dibuja fuera de la frontera del sistema |
| `package` | Agrupa los casos de uso relacionados dentro de la frontera |
| `includes`, `extends` | Se dibujan como relaciones `<<include>>` y `<<extend>>` |

Un actor no se une a un caso de uso al que llega a través de otro de los suyos: uno que otro
incluye, o uno que extiende a otro. Todo actor conserva al menos un enlace. Desde Pro 2.0.1.

## Lista de comprobación antes de marcar `reviewed` { #checklist-before-marking-reviewed }

- El flujo principal alcanza el objetivo y cada paso tiene una respuesta del sistema.
- Hay caminos de fallo y alternativos para cada entrada y precondición.
- Las entidades, los atributos y las reglas referenciados existen en el modelo de dominio.
- Con pantallas, los wireframes cubren los campos del flujo.
- La fila existe en la tabla de trazabilidad.
