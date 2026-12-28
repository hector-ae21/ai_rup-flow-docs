---
title: Descubrimiento de casos de uso
description: Cómo rup-flow Pro encuentra cada caso de uso antes de escribir fichas, con diagramas de contexto, una tabla de operaciones y la cobertura de puntos de entrada.
edition: pro
since: "1.4"
---

# Descubrimiento de casos de uso

Un conjunto de casos de uso escrito de memoria tiene huecos. Antes de escribir ninguna
ficha, rup-flow Pro busca casos de uso desde varios ángulos y deja el resultado en
ficheros que `RUP check` puede verificar.

## Los pasos { #the-steps }

1. **Actores y objetivos.** Quién o qué inicia una interacción y qué quiere cada uno, en
   `actors.md`. Los sistemas externos y el reloj también son actores.
2. **Un diagrama de contexto por actor.**
3. **Ciclos de vida de las entidades.** Cada transición de una entidad la causa un caso de
   uso o un proceso automático con nombre. Un estado al que nada lleva, o del que no se
   puede salir y no es final, señala un caso de uso que falta.
4. **Tabla de operaciones.**
5. **Eventos, programaciones e integraciones.** Eventos que disparan trabajo, procesos
   programados, webhooks, mensajes consumidos y publicados, importaciones y exportaciones.
6. **Contraste con el código**, cuando hay código.

## Diagramas de contexto { #context-diagrams }

`RUP context <Actor>` crea `01-requirements/context-<actor>.puml` y nunca lo sobrescribe.
Es un diagrama de estados cuyos **estados son las situaciones en que puede estar el
sistema para ese actor** y cuyas **transiciones son casos de uso**:

```text
[*] --> ORDERS_OPEN
ORDERS_OPEN --> ORDER_DRAFT : createOrder
ORDER_DRAFT --> ORDERS_OPEN : deleteOrder
ORDERS_OPEN --> [*]
```

En cada estado, pregunta qué más puede hacer el actor, cómo sale y qué pasa si abandona.
Solo la entrada desde `[*]` y la salida hacia `[*]` pueden no tener caso de uso. Un caso de
uso incluido o que extiende a otro no necesita transición. El índice de casos de uso
enlaza cada actor con su diagrama de contexto.

Este es el del actor Customer en la tienda de ejemplo:

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Diagrama de contexto del actor Customer de la tienda en línea: con la cesta abierta, createOrder() lleva a un pedido realizado y cancelOrder() a uno cancelado" tabindex="0" markdown>

![Diagrama de contexto del actor Customer de la tienda en línea: con la cesta abierta, createOrder() lleva a un pedido realizado y cancelOrder() a uno cancelado](../../assets/gallery/light/context-customer.svg#only-light){ loading=lazy }
![Diagrama de contexto del actor Customer de la tienda en línea: con la cesta abierta, createOrder() lleva a un pedido realizado y cancelOrder() a uno cancelado](../../assets/gallery/dark/context-customer.svg#only-dark){ loading=lazy }

</div>

## Tabla de operaciones { #operations-table }

`01-requirements/operations.csv` tiene las columnas `entity,operation,use_case,reason`.
Cada entidad tiene una fila para `list`, `open`, `create`, `edit` y `delete`, más `relate`
y `unrelate` por cada asociación. Cada fila nombra un caso de uso o el motivo para dejar
fuera la operación. Por defecto, estas operaciones son casos de uso separados.

```csv
entity,operation,use_case,reason
Order,create,createOrder,
Order,delete,,Q-004
```

El agente no inventa el motivo: añade una pregunta abierta y escribe su identificador.

## Cobertura de puntos de entrada { #entry-point-coverage }

Cuando hay código, `RUP scan --write` enumera sus puntos de entrada en
`code-inventory.json`: rutas, comandos, trabajos, consumidores, eventos, páginas,
programas independientes (`main.*.ts`, `bin/*` y los ficheros que los scripts de
`package.json` ejecutan con `node`) y las tablas tipadas que asocian un tipo de trabajo o
de proceso con su manejador.

!!! warning "La lista es una heurística"

    Se construye con expresiones regulares. El agente la completa leyendo, sobre todo el
    despacho construido en ejecución y los prefijos de ruta fijados en otro sitio. Las
    carpetas `tools/`, `scripts/` y de benchmarks quedan fuera; `--include-tooling`, o
    `"includeTooling": true` en la configuración, las añade.

### Bibliotecas { #libraries }

Desde Pro 2.0. Una biblioteca no tiene rutas ni comandos. Cuando un proyecto no tiene ningún
otro punto de entrada, `scan` y `coverage` toman las funciones y clases que exporta una
biblioteca de JavaScript o TypeScript desde los módulos nombrados en `exports`, `main`,
`module` o `types` de su `package.json`; un fichero compilado se relaciona con su código. Un
paquete marcado como `private` no es una biblioteca, y los tipos exportados quedan fuera.

Desde Pro 2.0.1, una exportación de un `subpath` del paquete es un punto de entrada propio, con el
nombre `subpath/name`; una exportación de la raíz conserva su nombre solo. Los objetos y las
constantes calculadas que se exportan también cuentan; las cadenas y los números literales, no.
Una referencia por el nombre solo sigue valiendo cuando una única exportación lo tiene, y
`*/name` reclama la exportación `name` de todos los módulos:

```yaml
entryPoints: "*/errorHandler"
```

Pon entre comillas un valor que empiece por `*`. Cuando varias exportaciones comparten un nombre,
`check` pide una de ellas o `*/name`.

Enlaza cada punto de entrada con su caso de uso en uno de dos sitios:

- la clave `entryPoints` del front matter de la ficha de requisitos, por ejemplo
  `entryPoints: POST /orders, DELETE /orders/:id`;
- una fila de `05-quality/entry-points.csv`, con las columnas
  `entry_point,kind,location,use_case,reason`. Un punto de entrada excluido, como una
  comprobación de salud, tiene un motivo y ningún caso de uso.

```console
RUP coverage
RUP coverage --write
RUP coverage --json
```

`coverage` muestra los puntos de entrada cubiertos, excluidos y sin cubrir. `--write`
añade una fila por cada uno sin cubrir. Un punto de entrada sin cubrir es un caso de uso
que falta, una variante de otro o una exclusión que necesita un motivo.

Desde Pro 2.1.0:

- Una fila de `entry-points.csv` cuyo `location` es un `file:line` que existe cuenta como un punto de
  entrada añadido a mano, para uno que el análisis no vio.
- `kind` admite sinónimos de los tipos, y se informa de un tipo que no sea ninguno de ellos.
- Cuando un proyecto tiene código y no se reconoce ningún punto de entrada, `coverage` y `check` dicen
  que no se compara nada:

```text
warning: no entry point recognized in the code of src, which has 1 source file(s): nothing is compared; add a row with its file:line to entry-points.csv for each, or correct "codeRoot"
```

## Qué informa check { #what-check-reports }

`RUP check` informa de las transiciones de contexto sin caso de uso, los casos de uso que
no aparecen en ningún diagrama de contexto, las operaciones sin caso de uso ni motivo, los
puntos de entrada sin cubrir y los nombres fuera del [esquema de nombres](naming.md). Son
avisos; con `--strict` son errores. Una referencia a un caso de uso, una regla o un
requisito que no existe es siempre un error. Un tipo de hallazgo con más de diez casos se
imprime una vez, con su número y algunos ejemplos; `--all` los enumera todos.

El descubrimiento ha terminado cuando `RUP check --strict` no informa de nada sobre
contextos, operaciones, puntos de entrada ni nombres, o cuando cada hallazgo restante es
una pregunta abierta.

## Relacionado { #related }

[Nombres](naming.md) · [Fichas de casos de uso](use-case-cards.md) ·
[De código a RUP](code-to-rup.md) · [Línea de comandos](../reference/cli.md)
