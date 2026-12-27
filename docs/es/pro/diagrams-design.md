---
title: Diagramas de análisis y diseño
description: Los diagramas de clases de análisis, colaboración, clases de diseño, secuencia, modelo de datos, componentes y despliegue de rup-flow Pro.
edition: pro
since: "1.0"
---

# Diagramas de análisis y diseño

## Clases de análisis { #analysis-classes }

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Clases de análisis de la tienda en línea con sus símbolos: cuatro vistas en la caja View, OrderController y ValidateStockController en Control, y Order, Product y Address en Model, con una leyenda que dice que Customer y OrderLine no se dibujan" tabindex="0" markdown>

![Clases de análisis de la tienda en línea con sus símbolos: cuatro vistas en la caja View, OrderController y ValidateStockController en Control, y Order, Product y Address en Model, con una leyenda que dice que Customer y OrderLine no se dibujan](../../assets/gallery/light/analysis-classes.svg#only-light){ loading=lazy }
![Clases de análisis de la tienda en línea con sus símbolos: cuatro vistas en la caja View, OrderController y ValidateStockController en Control, y Order, Product y Address en Model, con una leyenda que dice que Customer y OrderLine no se dibujan](../../assets/gallery/dark/analysis-classes.svg#only-dark){ loading=lazy }

</div>

Pro dibuja las clases de análisis con los mismos símbolos y cajas de capa que las colaboraciones. No hay límite de elementos: un modelo grande tiene un diagrama general y una vista por paquete, actor o parte, y la vista que deja algo fuera lo dice en una leyenda "Not drawn: ...".

## Colaboración de análisis { #analysis-collaboration }

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Colaboración del caso de uso createOrder() en el paquete Ordering: el Customer, CreateOrderView en la caja View, OrderController y ValidateStockController en Control, y Order, Product y Address en Model, con seis mensajes numerados" tabindex="0" markdown>

![Colaboración del caso de uso createOrder() en el paquete Ordering: el Customer, CreateOrderView en la caja View, OrderController y ValidateStockController en Control, y Order, Product y Address en Model, con seis mensajes numerados](../../assets/gallery/light/collaboration.svg#only-light){ loading=lazy }
![Colaboración del caso de uso createOrder() en el paquete Ordering: el Customer, CreateOrderView en la caja View, OrderController y ValidateStockController en Control, y Order, Product y Address en Model, con seis mensajes numerados](../../assets/gallery/dark/collaboration.svg#only-dark){ loading=lazy }

</div>

Una por caso de uso: el actor, la frontera que usa, el control que coordina y las entidades afectadas, con mensajes numerados. Cada clase se dibuja con su símbolo de frontera, control o entidad, en una caja de color por capa dentro del paquete del caso de uso. Un sistema externo, como otro servicio, una base de datos o el reloj, va en su propia caja, External systems. Las fronteras solo hablan con controles; las entidades nunca llaman hacia arriba.

## Clases de diseño { #design-classes }

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Clases de diseño de createOrder() agrupadas en los paquetes api, application, domain y persistence, con una leyenda que dice lo que no se dibuja" tabindex="0" markdown>

![Clases de diseño de createOrder() agrupadas en los paquetes api, application, domain y persistence, con una leyenda que dice lo que no se dibuja](../../assets/gallery/light/design-classes.svg#only-light){ loading=lazy }
![Clases de diseño de createOrder() agrupadas en los paquetes api, application, domain y persistence, con una leyenda que dice lo que no se dibuja](../../assets/gallery/dark/design-classes.svg#only-dark){ loading=lazy }

</div>

Paquetes por capa o por funcionalidad, según se haya registrado en una decisión, con las operaciones que expone cada clase. Las interfaces aparecen donde hay que invertir una dependencia.

## Secuencia de diseño { #design-sequence }

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Secuencia de createOrder(): una dirección incompleta responde 422; si no, empieza una transacción, cada línea se bloquea en un bucle, superar las existencias responde 409 y con existencias suficientes se guarda el pedido y se responde 201; las ramas llevan los identificadores A1 y A2 y una nota dice que A3 no envía nada" tabindex="0" markdown>

![Secuencia de createOrder(): una dirección incompleta responde 422; si no, empieza una transacción, cada línea se bloquea en un bucle, superar las existencias responde 409 y con existencias suficientes se guarda el pedido y se responde 201; las ramas llevan los identificadores A1 y A2 y una nota dice que A3 no envía nada](../../assets/gallery/light/sequence.svg#only-light){ loading=lazy }
![Secuencia de createOrder(): una dirección incompleta responde 422; si no, empieza una transacción, cada línea se bloquea en un bucle, superar las existencias responde 409 y con existencias suficientes se guarda el pedido y se responde 201; las ramas llevan los identificadores A1 y A2 y una nota dice que A3 no envía nada](../../assets/gallery/dark/sequence.svg#only-dark){ loading=lazy }

</div>

Mensajes entre elementos de diseño concretos. Las ramas y repeticiones de la especificación son bloques `alt`, `opt` y `loop`, aparece cada error que nombra, y una nota marca el límite de la transacción. Debe seguir los mismos caminos que la especificación.

## Modelo de datos { #data-model }

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Modelo de datos con las tablas order, order_line y product, sus claves y claves foráneas" tabindex="0" markdown>

![Modelo de datos con las tablas order, order_line y product, sus claves y claves foráneas](../../assets/gallery/light/data-model.svg#only-light){ loading=lazy }
![Modelo de datos con las tablas order, order_line y product, sus claves y claves foráneas](../../assets/gallery/dark/data-model.svg#only-dark){ loading=lazy }

</div>

Tablas o colecciones con sus claves, relaciones y restricciones, obtenidas a partir de las entidades y listadas con esa correspondencia. Solo se dibujan líneas para las claves foráneas.

## Componentes { #components }

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Componentes agrupados por capa con las interfaces que ofrecen y requieren" tabindex="0" markdown>

![Componentes agrupados por capa con las interfaces que ofrecen y requieren](../../assets/gallery/light/components.svg#only-light){ loading=lazy }
![Componentes agrupados por capa con las interfaces que ofrecen y requieren](../../assets/gallery/dark/components.svg#only-dark){ loading=lazy }

</div>

Los componentes agrupados por capa, las interfaces que ofrecen y requieren, y qué componente implementa cada interfaz. Las dependencias apuntan a interfaces, no a implementaciones.

## Despliegue { #deployment }

<div class="site-diagram" role="region" aria-label="Diagrama desplazable: Despliegue del nodo de la aplicación y la base de datos" tabindex="0" markdown>

![Despliegue del nodo de la aplicación y la base de datos](../../assets/gallery/light/deployment.svg#only-light){ loading=lazy }
![Despliegue del nodo de la aplicación y la base de datos](../../assets/gallery/dark/deployment.svg#only-dark){ loading=lazy }

</div>

Nodos, contenedores, sistemas externos y los protocolos de los enlaces.

## Relacionado { #related }

[El conjunto de documentación completo](documentation-set.md) · [De RUP a código](rup-to-code.md)
