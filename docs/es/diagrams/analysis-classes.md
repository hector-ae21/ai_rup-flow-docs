---
title: Clases de análisis
description: Las clases de frontera, control y entidad de la disciplina de análisis.
---

# Clases de análisis

La primera estructura del software derivada de los casos de uso: lo que toca el usuario
(frontera), lo que coordina (control) y lo que guarda información (entidad).

<div class="site-diagram" role="region" aria-label="Diagrama de clases UML desplazable de las clases de análisis" tabindex="0" markdown>

![Clases de análisis de la tienda online: la vista de creación del pedido, un controlador y entidades](../../assets/gallery/light/analysis-classes.svg#only-light)
![Clases de análisis de la tienda online: la vista de creación del pedido, un controlador y entidades](../../assets/gallery/dark/analysis-classes.svg#only-dark)

</div>

## Fuente { #source }

```text
@startuml
!theme plain
hide empty members
skinparam linetype polyline
top to bottom direction

class CreateOrderView <<boundary>>
class OrderController <<control>>
class Order <<entity>>
class OrderLine <<entity>>
class Product <<entity>>
class Customer <<entity>>

CreateOrderView --> OrderController
OrderController --> Order
OrderController --> Product
OrderController --> Customer
Order *-- OrderLine
OrderLine --> Product

@enduml
```

## Estereotipos { #stereotypes }

| Estereotipo | Función |
| --- | --- |
| `<<boundary>>` | Interfaz entre el actor y el sistema: una pantalla, un endpoint |
| `<<control>>` | Coordinación de un caso de uso |
| `<<entity>>` | Información del dominio, tomada del modelo de dominio |

## Convenciones { #conventions }

- Las flechas apuntan hacia abajo, de frontera a control y de control a entidad.
- Una clase de control coordina los casos de uso de una entidad, o un caso de uso de varias.
- Los nombres de las entidades son los del modelo de dominio.

!!! pro "En Pro"

    Pro añade una colaboración de análisis por caso de uso, con mensajes numerados, y
    la ficha de análisis que la enlaza con los requisitos y el diseño.
