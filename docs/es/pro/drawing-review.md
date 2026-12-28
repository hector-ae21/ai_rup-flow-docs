---
title: Revisión del dibujo
description: Los consejos que check da sobre los diagramas dibujados que cuesta leer, y cómo dividir un diagrama en vistas.
edition: pro
since: "1.5"
---

# Revisión del dibujo

`check` mide cada SVG dibujado y dice qué diagramas cuesta leer y qué hacer con cada uno.
Lee lo que ha dibujado `render`, así que dibuja antes.

```console
RUP render
RUP check
```

Los hallazgos aparecen bajo `advice`, uno por línea:

```text
advice: 2
  - docs/rup/00-domain-model/domain-model-simple.svg: 24 elements and 23 relations: split it into views, one per package, actor or part, each with its "Not drawn: ..." note
  - docs/rup/03-design/class-diagram.svg: 108 x 2506 px is too tall for its width: use "left to right direction" or split it by package
```

Los consejos nunca hacen fallar la comprobación, ni siquiera con `--strict`. Ningún límite
impide dibujar un diagrama.

## Qué mira { #what-it-looks-at }

| Hallazgo | Cuándo | Sugerencia |
| --- | --- | --- |
| Demasiados elementos o relaciones | Más de 20 elementos (25 estados en un diagrama de estados) o 30 relaciones | Dividir en vistas |
| Demasiados participantes o mensajes | Una secuencia con más de 8 participantes o 35 mensajes | Dividir por escenario, o llevar una parte a su propio diagrama con `ref` |
| Demasiado ancho para su alto | Más de 1200 px de ancho y más de 3,2 veces su alto | `top to bottom direction`, o dividir por paquete |
| Demasiado alto para su ancho | Más de 1500 px de alto y más de 3,5 veces su ancho | `left to right direction`, o dividir por paquete |
| Demasiado grande | Más de 1900 px de ancho o de 2600 px de alto | Dividirlo, o el texto se reduce hasta que no se puede leer |
| Texto cortado | Un texto se sale de la imagen | Acortarlo o partir la línea |
| Etiqueta sobre un título | La etiqueta de una relación se dibuja sobre el título de un paquete o contenedor | Añadir una línea vacía bajo el título, o cambiar la dirección |
| Textos superpuestos | Dos textos se dibujan uno encima del otro | Acortar una etiqueta, cambiar su dirección o añadir espacio |
| Etiqueta ausente | La etiqueta de una relación de la fuente no está en la imagen; desde Pro 2.0.1 | Volver a renderizar o, si sigue sin salir, cambiar la dirección de su relación |

En las secuencias no se mira la proporción. El texto solo se mide en la salida de PlantUML,
y los wireframes no se revisan.

Desde Pro 1.6, un diagrama que generan `index` o `status` solo recibe consejo cuando las fichas
pueden resolverlo: un paquete demasiado grande para su vista, que se divide con `package`, o una
vista general cuyos casos de uso comparten un único paquete. Una vista general sin relaciones que
dice lo que deja fuera no se cuenta por sus elementos.

## Lo que pierde un dibujo { #what-a-drawing-loses }

Desde Pro 2.1.0, `check` y `render` avisan además cuando la imagen no va a mostrar lo que dice la
fuente. Son avisos, no consejos, así que `check --strict` falla con ellos.

| Aviso | Significado |
| --- | --- |
| Una etiqueta o un nombre no está en el SVG | La etiqueta de una relación, o el nombre entre comillas de un elemento, no se ha dibujado como está escrito |
| Etiquetas que se juntan o que cruza una caja | No se pueden leer por separado |
| Un mismo nombre para un paquete y una clase | PlantUML los confunde; renombra uno o da un alias al paquete con `as` |
| `\t` o `\n` en un espacio de nombres | Se lee como un tabulador o un salto de línea |
| Rejilla de un wireframe | Llaves que no cuadran, filas de una rejilla con distinto número de columnas o una línea leída como título |

## Vistas { #views }

Dibuja un diagrama general y una vista por paquete, actor o parte, como
`domain-model-<package>.puml`, cada una legible por sí sola. La vista que deja algo fuera
lo dice:

```text
legend
  Not drawn: Address, Invoice
end legend
```

Los diagramas de casos de uso por actor que genera `index` llevan esta nota.

Las medidas no sustituyen a mirar las imágenes: no encuentran líneas cruzadas ni una
disposición que se lea mal.

## Relacionado { #related }

[Dibujar y revisar diagramas](../guides/render-and-check.md) · [Temas](themes.md) ·
[Diagramas del modelo de dominio](diagrams-domain.md)
