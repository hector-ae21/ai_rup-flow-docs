---
title: Pasar de 1.x a 2.0
description: Qué cambia en rup-flow Pro 2.0, cómo migrate lo muestra y lo aplica a un proyecto documentado con 1.x y qué queda por hacer a mano.
edition: pro
since: "2.0"
---

# Pasar de 1.x a 2.0 { #move-from-1x-to-20 }

Un proyecto documentado con 1.x sigue funcionando con 2.0 tal como está. No tiene `profile`,
así que `check` no le pide ninguno de los documentos nuevos. `init` no lo fija, e
`init --profile` se niega. Migra cuando quieras los perfiles.

## Qué se rompe { #what-breaks }

| Cambio | Qué hacer |
| --- | --- |
| En un proyecto nuevo, `init` propone un [perfil](profiles.md) según su tamaño, y uno pequeño recibe el esqueleto `essential`: un fichero por caso de uso y sin carpetas de análisis, diseño ni implementación. | Indica `--profile complete` para tener las cuatro fichas por caso de uso o, en un proyecto ya creado, `migrate --profile <name> --write`; `init` rechaza un perfil distinto del configurado. |
| Algunas referencias de la skill se unen y cambian de nombre: `methodology`, `domain-model` y `analysis-design` pasan a `requirements-to-docs`; `code-to-rup` a `code-to-docs`; `rup-to-code` y `modular-design` a `docs-to-code`. | Actualiza tus propias instrucciones que las nombren. Vuelve a copiar los subagentes de `agents/`. |
| Con un perfil, `check` pide sus documentos; con `--strict`, sus avisos hacen fallar el comando. | Rellénalos, o cita una pregunta abierta donde no se sepa la respuesta. |

## Ver qué cambiaría { #see-what-would-change }

Confirma antes tu trabajo en Git, para poder leer el cambio como un diff. Después ejecuta
`migrate`, que por sí solo no escribe nada:

```console
RUP migrate
```

El informe de un proyecto con dos casos de uso creado con 1.6.1:

```text
== migrate (dry run, nothing written; add --write) ==
profile: essential (2 use cases, 0 entry points, 3 exported functions and classes and 3 source files found)
config keys set: 2
  - profile: essential
  - interface: api
documents added, to be written: 2
  - docs/rup/00-domain-model/glossary.md
  - docs/rup/01-requirements/vision.md
use cases put in one file: 2
  - addPacket: 7 files into docs/rup/01-requirements/use-cases/addPacket/README.md
  - lendPacket: 7 files into docs/rup/01-requirements/use-cases/lendPacket/README.md
example rows emptied: 0
links and paths rewritten: 2
  - docs/rup/01-requirements/README.md
  - docs/rup/05-quality/traceability.csv
left for you: 1
  - no context diagram for Member: draw it with "context <Actor>" from the use cases of each
identifiers: 2, all kept
next: review this list, then run it with --write
```

El perfil es el de `rup.config.json` o, si no, el que encaja con el tamaño del proyecto.
`--profile complete` o `--profile large` elige otro; vuelve a leer la lista antes de escribir.

## Aplicarlo { #apply-it }

```console
RUP migrate --write
RUP render
RUP check
```

`migrate --write`:

- fija `profile`, e `interface` cuando no estaba: `api` en una biblioteca;
- añade los documentos que pide el perfil, y la tabla de trazabilidad y las preguntas abiertas
  si faltaban;
- vacía las filas de ejemplo que traían las plantillas antiguas;
- con `essential`, pone cada caso de uso en [un fichero](single-file.md): las fichas de las
  cuatro disciplinas y sus diagramas, reescribiendo los enlaces y las rutas de trazabilidad;
- con `complete` o `large`, deja las fichas donde están y, viniendo de `essential` o de un
  proyecto sin diseño, añade el esqueleto que falta; consulta
  [Cambiar de perfil](profiles.md#change-the-profile).

## Qué se conserva { #what-is-kept }

- Tu texto. Las fichas pasan a ser secciones. Hay un cambio en el texto: con `essential`, las
  menciones de los ficheros de diagrama que se eliminan, como `specification.puml`, se
  reescriben para nombrar el diagrama y enlazar su sección. Lee el diff.
- Todos los identificadores. Si alguno se fuera a perder, el comando se detiene y no escribe
  nada.
- Los ficheros que rup-flow no escribió, que se quedan en su carpeta y se listan.
- Los diagramas de Mermaid, que siguen en su propio fichero.

Desde Pro 2.1.0, los nombres fuera del [esquema de nombres](naming.md) se listan y no se cambian.
`--keep-names` los registra en `naming.existing`, para que nunca hagan fallar `check`. Desde
Pro 2.2.0 se pueden registrar en cualquier momento; consulta [Nombres que el proyecto ya tenía](naming.md#existing).

## Qué queda para ti { #what-is-left-for-you }

El informe lo lista en `left for you`:

- ficheros que no son documentos de rup-flow;
- casos de uso cuya ficha no tiene identificador;
- actores sin diagrama de contexto, que se dibuja con `context <Actor>`;
- al pasar a un perfil mayor, los `README.md` que hayas cambiado, que se conservan;
- con `essential` en un proyecto con Mermaid, un recordatorio de que los diagramas de las fichas
  son PlantUML;
- con `complete` o `large`, los casos de uso que ya están en un solo fichero, que no se
  dividen.

Después, rellena los documentos nuevos: `check` lista lo que está vacío. Consulta
[Documentos del proyecto](project-documents.md). Vuelve a mirar los diagramas tras `render`.

## Relacionado { #related }

[Perfiles](profiles.md) · [Actualizar rup-flow](../releases/updating.md) ·
[Registro de cambios de Pro](versions.md)
