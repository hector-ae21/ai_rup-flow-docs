---
title: Versiones de Pro y compatibilidad
description: El registro de cambios de Pro, qué versión gratuita contiene cada versión de Pro y cómo indican estas páginas desde qué versión de Pro se aplican.
edition: pro
since: "1.0"
---

# Versiones de Pro y compatibilidad

rup-flow Pro tiene su propia versión. Cada paquete Pro contiene una copia completa de la
skill gratuita e indica cuál:

```console
RUP version
rup-flow Pro 2.2.1 (built on rup-flow free 1.6.1)
```

## Compatibilidad { #compatibility }

| Pro | Contiene la gratuita | Línea de documentación |
| --- | --- | --- |
| 2.2.1 | 1.6.1 | 1.6 |
| 2.2.0 | 1.6.0 | 1.6 |
| 2.1.0 | 1.5.0 | 1.5 |
| 2.0.1 | 1.4.1 | 1.4 |
| 2.0.0 | 1.4.0 | 1.4 |
| 1.6.1 | 1.3.0 | 1.3 |
| 1.6.0 | 1.3.0 | 1.3 |
| 1.5.0 | 1.2.0 | 1.2 |
| 1.4.0 | 1.1.0 | 1.1 |
| 1.3.0 | 1.0.2 | 1.0 |
| 1.2.0 | 1.0.1 | 1.0 |
| 1.1.0 | 1.0.1 | 1.0 |
| 1.0.1 | 1.0.1 | 1.0 |
| 1.0.0 | 1.0.0 | 1.0 |

La línea de documentación es el `MAJOR.MINOR` de la edición gratuita; una versión de Pro se
documenta en la línea de la versión gratuita que contiene. Las páginas y filas marcadas con
<span class="rup-pro-tag">Pro</span> llevan una versión `since` cuando una capacidad llegó
después de Pro 1.0.

## Registro de cambios de Pro { #pro-changelog }

### 2.2.1

Construida sobre rup-flow free 1.6.1.

#### Añadido { #added-2-2-1 }

- `check` y `render` avisan de dos líneas de relación que [van una sobre otra](../guides/render-and-check.md) en un diagrama dibujado.

#### Corregido { #fixed-2-2-1 }

- `check` decía que un mensaje de colaboración que enumera valores, como `id / total(uuid)`, no está en camelCase.
- `migrate` conserva como ficheros propios las vistas de un diagrama dividido, como `collaboration-<view>.puml`, y ya no pasa por alto las imágenes numeradas de una fuente con varios diagramas.
- Los modelos del dominio de las bibliotecas `helpdesk` y `project-management` dibujaban dos líneas de relación una sobre otra.

### 2.2.0

Construida sobre rup-flow free 1.6.0. Lee [Actualizar rup-flow](../releases/updating.md) antes de pasar a ella.

#### Añadido { #added }

- `check` avisa de los elementos que un diagrama dibuja sin nombre, de las etiquetas de dos o más palabras que un [árbol de idioma](../guides/languages-and-lines.md#what-check-compares) deja como las escribe el principal y de los ficheros dibujados sin fuente, y falla ante un front matter que [no es YAML válido](../reference/front-matter.md#valid-yaml).

#### Cambiado { #changed }

- Los hallazgos aceptados por [`naming.existing`](naming.md#existing) ya no son avisos: `check` imprime `accepted: n` y los lista con `--all`.
- La tabla de información de una ficha puede dar a un actor [un nombre legible](../reference/front-matter.md#actor-names) también en inglés, que se muestra en el índice y en los diagramas; ejecuta `index` en un proyecto que ya lo haga.
- `migrate` ofrece `--keep-names` para cualquier nombre fuera del esquema que aún no esté registrado, sea cual sea la versión que escribió la documentación.

#### Corregido { #fixed }

- Una clase del dominio escrita como `class "Order (draft)" as Order` se leía por la primera palabra de su texto; el alias es su nombre en todas las comprobaciones.
- Los nombres no se podían registrar una vez que `init` o `index` habían reescrito la versión de un proyecto anterior.
- `index` y `status` dejaban las imágenes de los diagramas que eliminaban.
- Las comprobaciones de nombres de las colaboraciones pasaban por alto `collaboration-*.puml`, y las de componentes, `components-*.puml`.
- `new use-case`, `new use-cases` y `migrate` escribían un front matter que no es YAML válido para valores como un título con dos puntos y un espacio, una `{` inicial o un espacio antes de `#`; ahora se escriben entre comillas dobles y se leen tal como se teclearon.
- La referencia de los casos de uso nombraba marcadores de índice que ya no se escriben, y la de idiomas decía que `outDir` elige el árbol principal, cosa que hace `docLanguage`.

### 2.1.0

Construida sobre rup-flow free 1.5.0. Lee [Actualizar rup-flow](../releases/updating.md) antes de pasar a ella.

#### Añadido { #added_1 }

- Todos los comandos, diagramas, paneles de estado y comprobaciones funcionan también en español, y un proyecto puede tener [un árbol por idioma](../guides/languages-and-lines.md#languages).
- Con `base`, una [línea de producto](../guides/languages-and-lines.md#lines) toma de una referencia de git o de una carpeta los documentos que no cambia. `check` lista los heredados que citan ficheros que la línea no tiene.
- Una fila de `entry-points.csv` con un `file:line` que existe cuenta como [un punto de entrada añadido a mano](use-case-discovery.md#entry-point-coverage).
- [`naming.existing`](naming.md#existing) mantiene los nombres que un proyecto ya tenía como hallazgos que nunca hacen fallar; `migrate` los lista, `--keep-names` los registra y `check` dice cuántos hallazgos acepta.
- `check` y `render` avisan de [lo que pierde un dibujo](drawing-review.md#what-a-drawing-loses): etiquetas y nombres ausentes o amontonados, un paquete y una clase con el mismo nombre, tabuladores o saltos de línea leídos en un espacio de nombres y rejillas de wireframe rotas.
- `entry-points.csv` admite sinónimos de los tipos e informa de los que no conoce.
- Los riesgos y las iteraciones admiten identificadores de casos de uso además de nombres.
- `template` admite nombres sin la carpeta `templates/`.

#### Cambiado { #changed_1 }

- Un título tiene que ser una frase verbal; ya no tiene que repetir el verbo del identificador.
- Los diagramas y las páginas generados ya no nombran la herramienta.
- Las etiquetas de transición de los diagramas de estados se parten en líneas, salvo que la fuente fije `maxMessageSize`.
- El hallazgo sobre `manage` dice cómo dividir el caso de uso.

#### Corregido { #fixed_1 }

- `coverage` y `check` pasaban sin decir nada cuando no se reconocía ningún punto de entrada en un proyecto con código.
- Las opciones de una lista, un botón de opción o una casilla de un wireframe se leían como campos de entrada.
- Las etiquetas de las relaciones con dirección y estilo a la vez, como `-right[dashed]->`, no se buscaban en el dibujo.
- Los diagramas mostrados como imágenes usaban una fuente con serifa y las letras separadas.
- Los nombres de producto de un requisito de compatibilidad se señalaban como palabras de diseño.
- `migrate` e `init` proponían el perfil `complete` con cero puntos de entrada sin decir que el análisis no había reconocido ninguno.

### 2.0.1

Construida sobre rup-flow free 1.4.1.

#### Añadido { #added_2 }

- `--origin` para los casos de uso nuevos y `origin` en la configuración; `init` lo fija en `code` cuando encuentra ficheros de código.
- `*/name` reclama una exportación de todos los módulos de una [biblioteca](use-case-discovery.md#libraries).
- `check` informa de las [citas `path:line`](../guides/render-and-check.md#what-the-documents-say) que nombran un fichero o una línea que faltan, como errores con `--strict`.
- `check` aconseja sobre las etiquetas de relación que PlantUML deja fuera de un [diagrama](drawing-review.md).

#### Cambiado { #changed_2 }

- Una exportación de un `subpath` de una biblioteca es un punto de entrada propio, `subpath/name`; los objetos y las constantes calculadas que se exportan cuentan. Una referencia por el nombre solo sigue valiendo cuando una única exportación lo tiene.

#### Corregido { #fixed_2 }

- Una biblioteca no se reconocía cuando la raíz del código estaba fuera del proyecto o por debajo de su `package.json`, y `scan` no listaba allí ningún manifiesto.
- Una biblioteca que incluye un comando conserva sus exportaciones.
- No se detectaba una tabla de comandos con anotación de tipo o con comandos de varias palabras.
- Los diagramas de casos de uso podían dejar a un actor sin ningún enlace, y unían a un actor con el caso de uso que extiende en lugar de con su base.
- La revisión del dibujo no veía los textos que se tapan en parte.
- `render --outputs svg,png` no escribía ningún PNG cuando el SVG estaba al día.
- Con el perfil `essential`, `scan --write` ya no crea `04-implementation/`, y el agente ya no pide documentos que el perfil no tiene.
- `server health` arrancaba el servidor.

### 2.0.0

Construida sobre rup-flow free 1.4.0. Para llevar a ella un proyecto de 1.x, consulta [Pasar de 1.x a 2.0](migration.md).

#### Cambios incompatibles { #breaking-changes }

| Cambio | Qué hacer |
| --- | --- |
| `init` propone un [perfil](profiles.md) según el tamaño del proyecto, y uno pequeño recibe el esqueleto `essential`: un fichero por caso de uso y sin carpetas de análisis, diseño ni implementación. | Indica `--profile complete` para tener las cuatro fichas por caso de uso o, en un proyecto ya creado, `migrate --profile <name> --write`; `init` rechaza un perfil distinto del configurado. |
| Algunas referencias de la skill se unen y cambian de nombre: `methodology`, `domain-model` y `analysis-design` pasan a `requirements-to-docs`; `code-to-rup` a `code-to-docs`; `rup-to-code` y `modular-design` a `docs-to-code`. | Actualiza tus propias instrucciones que las nombren. Vuelve a copiar los subagentes de `agents/`. |
| Con un perfil, `check` pide sus documentos; con `--strict`, sus avisos hacen fallar el comando. | Rellénalos, o cita una pregunta abierta donde no se sepa la respuesta. Un proyecto sin perfil se comprueba como antes. |

#### Añadido { #added_3 }

- [Perfiles](profiles.md) `essential`, `complete` y `large`: `profile` en la configuración, `init --profile`; `scan` dice cuál encaja. Una biblioteca recibe `interface: api`, y a un proyecto con Mermaid no se le propone `essential`, cuyas fichas son PlantUML.
- [Glosario, visión, riesgos, plan de iteraciones y registro de decisiones](project-documents.md) e ideas descartadas, cada uno con su comprobación; los requisitos no funcionales necesitan una cifra y cómo se mide.
- [Casos de uso en un solo fichero](single-file.md), con sus diagramas escritos dentro y dibujados junto a la ficha.
- [`migrate`](migration.md), con simulación previa.
- El [explorador](explorer.md) lista los diagramas escritos dentro de documentos, con su rastreo, su código y su documento.
- `scan` y `coverage` toman como puntos de entrada las funciones y clases que exporta una [biblioteca](use-case-discovery.md#libraries) de JavaScript o TypeScript.
- [Consejos](../guides/render-and-check.md#what-the-documents-say) sobre una especificación que sigue siendo la plantilla, y sobre especificaciones con la misma estructura al quitar sus nombres.
- En un proyecto `large`, los paquetes se buscan entre los elementos que declara el diagrama de componentes.

#### Cambiado { #changed_3 }

- La tabla de flujos de trabajo de la skill está ordenada por tarea.

#### Corregido { #fixed_3 }

- La [revisión del dibujo](drawing-review.md) no contaba ningún elemento en la mayoría de los diagramas de estados.

### 1.6.1

Construida sobre rup-flow free 1.3.0.

- Corregido: en el [explorador interactivo](explorer.md), hacer clic o tocar un elemento vuelve a abrir su rastreo; solo arrastrar mueve el dibujo.
- El [rastreo](explorer.md#trace-relations) sigue las clases de asociación, abarca lo que contiene una capa, un paquete o un estado compuesto, y llega a los estados de los diagramas de estados, que no se podían seleccionar.

### 1.6.0

Construida sobre rup-flow free 1.3.0. Un proyecto que ejecute `check --strict` puede fallar con las advertencias nuevas.

- [Los flujos alternativos se siguen](flow-tracing.md) por su identificador desde la ficha hasta la especificación, el análisis, la secuencia de diseño y una prueba. Se informa de los campos de los wireframes que no llegan ni a la especificación ni al modelo de dominio.
- [`status`](status.md): un panel con la etapa de cada caso de uso sobre el diagrama de contexto de cada actor y una tabla; `check` avisa cuando está obsoleto. Lista de colores del tema `stages`.
- [`new use-cases --from <csv>`](use-case-cards.md#many-use-cases-at-once) crea muchos casos de uso a la vez.
- [`interface`](use-case-cards.md#interface) indica cómo se accede al sistema. Sin pantallas no hay wireframes.
- Por encima de 12 casos de uso en varios paquetes, la [vista general](diagrams-requirements.md#large-sets) muestra actores y paquetes, y cada paquete tiene su propio diagrama.
- `check` compara los totales escritos a mano con el contenido, encuentra [datos personales y secretos](../guides/render-and-check.md#what-the-documents-say) y aconseja sobre palabras de diseño o de código, sobre documentación escrita por una versión anterior, sobre estados de contexto recargados y sobre colaboraciones que dibujan abajo al actor que empieza.
- El proyecto es el directorio más cercano con `rup.config.json`; `init` toma `src` como `codeRoot` cuando existe.
- Un caso de uso nuevo no tiene requisito salvo que se indique `--requirement`.
- Las tablas de las plantillas se distribuyen sin filas de ejemplo.
- La revisión del dibujo ya no aconseja sobre los diagramas generados salvo que las fichas puedan resolverlo.
- Corregido: `scan` encuentra modelos de Prisma y de ORM, servicios con nombre de fichero y los contratos y pruebas junto a la raíz del código, y da a cada trabajo de una tabla de despacho su propia línea. Las opciones como `--id` en una etiqueta ya no aparecen tachadas. Los diagramas de estado del panel se titulan "Status". La plantilla de especificación se lee de arriba abajo.

### 1.5.0

Construida sobre rup-flow free 1.2.0.

- [Revisión del dibujo](drawing-review.md): `check` mide cada SVG renderizado e imprime consejos con una sugerencia. Un consejo nunca hace fallar la comprobación, ni siquiera con `--strict`.
- [Colores del tema](themes.md) `success`, `failure`, `cancel` y `layers`. Una especificación marca sus caminos con el estilo de línea y el tema los colorea.
- Vistas: un diagrama general y uno por paquete, actor o parte, con una nota "Not drawn: ..."; los diagramas de casos de uso generados por actor la llevan.
- Las plantillas de especificación usan decisiones `<<choice>>`, caminos marcados y notas cortas; las secuencias usan `alt`, `opt` y `loop`.
- Las plantillas de análisis dibujan los símbolos de frontera, control y entidad en una caja de color por capa, dentro del paquete del caso de uso, con los sistemas externos en su propia caja. Mermaid usa diagramas de flujo con un subgrafo por capa, sin los símbolos.
- Las plantillas de dominio dan multiplicidades en todas las relaciones y muestran una clase de asociación; los modelos simplificados de las bibliotecas de dominio también tienen multiplicidades.
- Las plantillas indican su dirección.
- El ejemplo de la tienda está redibujado.
- Corregido: en los temas oscuros, algunos nodos, símbolos, nubes, separadores de secuencia y filas impares de un modelo de datos de Mermaid salían en blanco o negro sobre un fondo equivocado. Los estados compuestos tienen su propio fondo, y las multiplicidades ya no se dibujan sobre los títulos de los paquetes de nivel.

### 1.4.0

Construida sobre rup-flow free 1.1.0.

- [Descubrimiento de casos de uso](use-case-discovery.md) antes de cualquier ficha: actores, un diagrama de contexto por actor, ciclos de vida de las entidades, una tabla de operaciones, eventos e integraciones y el contraste con el código.
- Comandos nuevos [`context` y `coverage`](../reference/cli.md#context). `init` crea `operations.csv`.
- `scan` enumera los puntos de entrada del código. Las carpetas `tools/`, `scripts/` y de benchmarks quedan fuera salvo que se pidan con `--include-tooling` o `"includeTooling": true`.
- `check` informa de los huecos del descubrimiento, los nombres fuera del [esquema de nombres](naming.md) y las referencias a cosas que no existen. `check --all` enumera todos los hallazgos.
- Crear, editar, borrar y las demás operaciones sobre una entidad son casos de uso separados por defecto.
- El índice de casos de uso enlaza cada actor con su diagrama de contexto e indica cuántos casos de uso y actores contiene. En un proyecto hecho con una versión anterior, ejecuta `RUP index` una vez.
- Los esqueletos nuevos de análisis y diseño llaman `<UseCase>View` a la frontera y `<Entity>Controller` al control; `<UseCase>Controller` sigue valiendo para un caso de uso de varias entidades o que inicia el sistema o el tiempo.
- El [esquema de nombres](naming.md) cubre los mensajes de colaboración, los estados del ciclo de vida de las entidades, los estados de contexto de listas y elementos, `assign` / `unassign` y los casos de uso escritos `createOrder()` en prosa.

### 1.3.0

Construida sobre rup-flow free 1.0.2.

- [`template`](../reference/cli.md#template) muestra o escribe una plantilla cada vez, de un paquete de framework, una guía de ORM, una biblioteca de dominio o una carpeta del esqueleto, y lista las disponibles.
- Un paquete más pequeño: 125 ficheros en lugar de 336. Las plantillas de cada paquete, guía, biblioteca y carpeta del esqueleto se distribuyen juntas en un `TEMPLATES.md`.
- Las plantillas que comparten Express y Fastify, y FastAPI y Django, se distribuyen una sola vez, en los paquetes de Express y FastAPI.
- Se elimina el alias de paquete `nestjs-prisma`: indica `nestjs` como framework y `prisma` como persistencia.

### 1.2.0

Construida sobre rup-flow free 1.0.1.

- Contenido adicional en el paquete Pro. No cambia ningún comportamiento documentado en este sitio.

### 1.1.0

Construida sobre rup-flow free 1.0.1.

- Un stack es ahora un paquete de framework más una guía de ORM, elegidos en `CATALOG.md`.
  Diez paquetes de framework en siete lenguajes: `nestjs`, `express`, `fastify`, `axum`,
  `fastapi`, `django`, `spring-boot`, `aspnet-core`, `gin` y `laravel`. Trece guías de ORM
  y acceso a datos: `prisma`, `typeorm`, `sequelize`, `drizzle`, `sqlx`, `seaorm`,
  `diesel`, `sqlalchemy`, `django-orm`, `jpa-hibernate`, `ef-core`, `sqlc` y `eloquent`.
  Cada plantilla se probó construyendo y probando un ejemplo contra PostgreSQL. Consulta
  [Paquetes de framework y guías de ORM](packs.md).
- Reglas de [Diseño modular y código seguro](secure-coding.md) aplicadas a cada caso de
  uso: autenticación por defecto, comprobaciones de propiedad, contratos estrictos, una
  única traducción de errores y tests de extremo a extremo para 400, 401, 404, 409 y 422.
- Doce nuevas [bibliotecas de dominio](domain-libraries.md), y una sección de aspectos no
  funcionales en todas las bibliotecas.
- Tres nuevos [subagentes](subagents.md): `rup-coder`, `rup-security-reviewer` y
  `rup-scanner`; cada subagente declara su modelo. `rup-architect` ya no genera código.
- `nestjs-prisma` se conserva como alias. El paquete `nestjs` apunta a NestJS 12 y la guía
  `prisma` apunta a Prisma 7. La plantilla de DTO ya no acepta el identificador del
  propietario en el cuerpo de la petición.

### 1.0.1

Construida sobre rup-flow free 1.0.1.

- `init` crea la raíz del proyecto cuando no existe, en lugar de fallar con una traza de pila.

### 1.0.0

Primera versión de rup-flow Pro, construida sobre rup-flow free 1.0.0.

- El conjunto de documentación completo: modelo de dominio clasificado por importancia,
  ciclos de vida de las entidades, diagramas de casos de uso (general y por actor),
  wireframes, colaboraciones de análisis, clases de diseño, secuencias, modelo de datos,
  componentes, despliegue, fichas de implementación, mapa de código, perfil del proyecto,
  trazabilidad, auditoría y registros de decisiones.
- De código a RUP con `scan`, de RUP a código con enlaces de trazabilidad, detección de
  desviaciones y la auditoría.
- Ocho paletas, colores y fuentes personalizados, Mermaid, vistas PNG y el explorador
  interactivo con su vista general, seguimiento de relaciones y exportaciones.
- Los subagentes `rup-architect` y `rup-reviewer`.
- El paquete de framework `nestjs-prisma` y la biblioteca de dominio `lms`.
- Un proyecto de ejemplo completo.
- El comando `version`, que informa de la versión de Pro y de la versión gratuita que contiene.

## Cómo se identifican las versiones { #how-releases-are-identified }

| Edición | Etiqueta de Git | Paquete |
| --- | --- | --- |
| Free | `vMAJOR.MINOR.PATCH` | `rup-flow-free-<version>.zip` |
| Pro | `pro-vMAJOR.MINOR.PATCH` | `rup-flow-pro-<version>.zip` |

La versión del nombre del fichero es la versión que imprime `RUP version`, y la de los
metadatos de `SKILL.md`.

## Relacionado { #related }

[Versionado y URL](../releases/versioning.md) · [Actualizar rup-flow](../releases/updating.md)
