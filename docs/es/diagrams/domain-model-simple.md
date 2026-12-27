---
title: Modelo de dominio simplificado
description: El diagrama de dominio gratuito, cómo dibujarlo y cómo leerlo.
---

# Modelo de dominio simplificado

Los conceptos de negocio del proyecto y las relaciones entre ellos. Se omiten los
atributos y los niveles de importancia; el detalle está en el diccionario de entidades.

<div class="site-diagram" role="region" aria-label="Diagrama de clases UML desplazable del modelo de dominio simplificado" tabindex="0" markdown>

![Modelo de dominio simplificado de una tienda online con Order, OrderLine, Customer, Product y Address](../../assets/gallery/free/domain-model-simple.svg)

</div>

## Fuente { #source }

```text
@startuml
!theme plain
hide empty members
hide circle
skinparam linetype polyline
top to bottom direction

class Order
class Customer
class OrderLine
class Product
class Address

Customer "1" -down- "0..*" Order
Order "1" *-down- "1..*" OrderLine
OrderLine "0..*" -down-> "1" Product
Order "0..*" -down-> "1" Address

@enduml
```

## Cómo dibujarlo { #how-to-draw-it }

- Fichero `00-domain-model/domain-model-simple.puml`.
- Multiplicidades en los dos extremos de cada relación y `top to bottom direction`.
- Solo entidades y relaciones. Elige cada relación por su significado: composición solo
  cuando la parte no puede existir sin el todo.
- Limítalo a doce entidades o menos; divídelo antes que apretarlo.
- Los nombres son los términos de negocio registrados en el diccionario de entidades.

## Documentos complementarios { #companion-documents }

`00-domain-model/README.md` contiene el diccionario de entidades (definición, atributos
clave, fuente) y las reglas de negocio (`RN-xxx`).

!!! pro "En Pro"

    Pro dibuja el mismo modelo ordenado por importancia, con
    atributos, y añade el ciclo de vida de las entidades cuyo estado cambia el
    comportamiento. Consulta el [catálogo](index.md).
