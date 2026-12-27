---
title: Perfiles
description: Los tres tamaños con los que rup-flow Pro documenta un proyecto, essential, complete y large, qué escribe y comprueba cada uno, y cómo elegirlo y cambiarlo.
edition: pro
since: "2.0"
---

# Perfiles { #profiles }

Un perfil indica cuánta documentación recibe un proyecto. Es la clave `profile` de
`rup.config.json`: `essential`, `complete` o `large`. Decide qué escribe `init`, qué escribe
`new use-case` y qué documentos pide `check`.

## Cuál elegir { #which-one-to-choose }

| Perfil | Cuándo elegirlo | A qué renuncias o qué asumes |
| --- | --- | --- |
| `essential` | Una persona o un equipo pequeño mantiene una herramienta o biblioteca pequeña y lo que importa es tener su comportamiento escrito y comprobado | Un fichero por caso de uso. Sin modelos de análisis, diseño ni despliegue del conjunto, sin riesgos, plan ni registro de decisiones |
| `complete` | Un producto que cambian varias personas, en el que el análisis y el diseño se discuten antes del código | Cuatro fichas por caso de uso, además de riesgos, un plan de iteraciones y un registro de decisiones que mantener al día |
| `large` | Un sistema con varios subsistemas, donde la pregunta es qué parte es dueña de cada caso de uso | Todo lo de `complete`, y un diagrama de contexto por actor, un paquete por caso de uso y todos los paquetes en el diagrama de componentes |

El tamaño es solo una primera guía. Un sistema pequeño con riesgos reales, o cuyas decisiones
hay que explicar a otros, se documenta mejor como `complete`.

## Los límites que usa `init` { #the-limits-init-uses }

En un proyecto nuevo, `init` propone un perfil a partir de tres cifras: las fichas de casos de
uso, los puntos de entrada del código y los ficheros de código bajo `codeRoot`.

| Propuesta | Casos de uso | Puntos de entrada | Ficheros de código |
| --- | --- | --- | --- |
| `large`, cuando alguna cifra lo alcanza | 30 o más | 50 o más | 400 o más |
| `essential`, cuando todas quedan dentro | 8 o menos | 8 o menos | de 1 a 100 |
| `complete` | en los demás casos | | |

- Un proyecto sin código y con pocas fichas no da señales de ser pequeño, así que la propuesta
  es `complete`.
- No se cuentan las pruebas, la documentación, los ejemplos, las dependencias ni las carpetas
  de compilación.
- Las funciones exportadas de una [biblioteca](use-case-discovery.md#libraries) no cuentan aquí
  como puntos de entrada. Para una biblioteca con muchas exportaciones y pocos ficheros se
  propone `essential`; elige tú `complete` si es demasiado poco.

El informe dice por qué:

```console
RUP init
```

```text
== init ==
profile: essential (0 use cases, 0 entry points and 3 source files found); change "profile" in rup.config.json to choose another
```

`RUP scan` da la misma propuesta en `proposedProfile`, sin escribir nada. Para elegirlo tú,
indica el perfil:

```console
RUP init --profile complete
```

## Qué escribe cada perfil { #what-each-profile-writes }

Ficheros que escribe `init`, bajo `outDir`:

| Carpeta | `essential` | `complete` y `large` |
| --- | --- | --- |
| Raíz | `README.md` | `README.md` |
| `00-domain-model` | `README.md`, `domain-model.puml`, `glossary.md` | Lo mismo, más `domain-model-simple.puml` y `entity-states/` |
| `01-requirements` | `README.md`, `actors.md`, `requirements.md`, `vision.md` | Lo mismo, más `operations.csv` |
| `02-analysis` | nada | `README.md`, `class-diagram.puml` |
| `03-design` | nada | `README.md`, diagramas de clases, modelo de datos, componentes y despliegue, `project-configuration.md` |
| `04-implementation` | nada | `README.md`, `code-map.md` |
| `05-quality` | `traceability.csv`, `open-questions.md` | Lo mismo, más `README.md`, `project-profile.md`, `audit.md`, `risks.md`, `iterations.md`, `decision-log.md` |

Ficheros que escribe `new use-case`:

| `essential` | `complete` y `large` |
| --- | --- |
| Una [ficha de un solo fichero](single-file.md) | Ficha de requisitos con especificación y wireframes, y las fichas de análisis, diseño e implementación con sus diagramas |

`complete` y `large` escriben los mismos ficheros. Se diferencian en lo que pide `check`.

Con `essential`, el comando crea estos once ficheros:

```text
created: 11
  - rup.config.json
  - docs/rup/README.md
  - docs/rup/00-domain-model/README.md
  - docs/rup/00-domain-model/domain-model.puml
  - docs/rup/01-requirements/README.md
  - docs/rup/01-requirements/actors.md
  - docs/rup/01-requirements/requirements.md
  - docs/rup/05-quality/traceability.csv
  - docs/rup/05-quality/open-questions.md
  - docs/rup/00-domain-model/glossary.md
  - docs/rup/01-requirements/vision.md
```

Es la salida para una pequeña biblioteca inventada que presta sobres de semillas, con tres
ficheros de código.

## Qué pide `check` { #what-check-asks-for }

| Comprobación | `essential` | `complete` | `large` |
| --- | :---: | :---: | :---: |
| Visión y glosario | Sí | Sí | Sí |
| Una cifra y una medida en cada requisito no funcional | Sí | Sí | Sí |
| Riesgos, plan de iteraciones y registro de decisiones | | Sí | Sí |
| Un diagrama de contexto para cada actor | | | Sí |
| Un paquete para cada caso de uso, distinto de `General` | | | Sí |
| Todos los paquetes dibujados en el diagrama de componentes | | | Sí |

Las reglas de cada documento están en [Documentos del proyecto](project-documents.md). Lo que
`check` notifica por un perfil es una advertencia; con `--strict` hace fallar el comando.
También se notifica un documento que falta. Los enlaces, los diagramas, la trazabilidad y el
resto de [`check`](../guides/render-and-check.md) se aplican a todos los proyectos.

A un proyecto sin `profile`, creado antes de Pro 2.0, no se le pide nada de esto.

## Cambiar de perfil { #change-the-profile }

Edita `profile` en `rup.config.json`. A partir de entonces `check` pide lo de ese perfil y
`new use-case` escribe su tipo de ficha.

Para crecer desde `essential`:

```console
RUP migrate --profile complete --write
RUP init
```

`migrate` fija la clave y añade los documentos que pide el perfil. Después, `init` escribe el
esqueleto que falta de análisis, diseño e implementación, y no toca los ficheros que ya
existen. Las fichas de un solo fichero se quedan como están: no se dividen en cuatro.

Pasar de `complete` a `essential` pone cada caso de uso en un fichero; consulta
[Pasar de 1.x a 2.0](migration.md), que usa el mismo comando.

!!! note "`init --profile` en un proyecto que ya existe"

    Cuando `rup.config.json` ya existe, `init --profile` escribe los ficheros de ese perfil pero
    no cambia la clave. Cámbiala en el fichero o usa `migrate --write`.

## Relacionado { #related }

[Casos de uso en un solo fichero](single-file.md) ·
[Documentos del proyecto](project-documents.md) · [Configuración](../configuration/index.md)
