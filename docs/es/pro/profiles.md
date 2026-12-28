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
- Las funciones y clases exportadas de una [biblioteca](use-case-discovery.md#libraries) se
  nombran en el motivo pero no cuentan para el tamaño. Para una biblioteca con muchas
  exportaciones y pocos ficheros se propone `essential`; elige tú `complete` si es demasiado
  poco.
- A un proyecto configurado con Mermaid no se le propone `essential`, porque los diagramas de
  una ficha de un solo fichero son PlantUML; el motivo lo dice. Pedir `essential` funciona y
  avisa.
- Una biblioteca nueva recibe `interface: api`, porque no tiene pantallas.

El informe dice por qué:

```console
RUP init
```

```text
== init ==
profile: essential (0 use cases, 0 entry points, 3 exported functions and classes and 3 source files found); "migrate --profile <name>" changes it
interface: api (a library has no screens)
```

Desde Pro 2.1.0, cuando hay código y no se ha reconocido ningún punto de entrada, `init` y `migrate`
dicen que su número no dice nada del tamaño del proyecto. Elige el perfil con `--profile` si la
propuesta no encaja.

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

Usa `migrate`, no edites la clave: fija `profile` y adapta los ficheros. Sin `--write` solo
lista lo que haría.

```console
RUP migrate --profile complete
RUP migrate --profile complete --write
```

**A un perfil mayor** (`complete` o `large`), un solo comando añade lo que falta:

- las carpetas de análisis, diseño e implementación, el resto de ficheros del esqueleto y los
  documentos del perfil;
- los tres `README.md` de la raíz, del modelo de dominio y de los requisitos, sustituidos por
  los del perfil mayor cuando siguen siendo la plantilla. El que hayas cambiado se conserva y
  aparece en `left for you` con lo que le falta.

Las fichas de un solo fichero se quedan como están: no se dividen en cuatro.

**A `essential`**, cada caso de uso pasa a un fichero, como en
[Pasar de 1.x a 2.0](migration.md). Las carpetas de análisis, diseño e implementación del
conjunto no se eliminan.

`init --profile` no cambia el perfil. En un proyecto cuyo `rup.config.json` tiene otro perfil,
o ninguno, no escribe nada, sale con el código `1` y remite a `migrate --profile`. Si todavía no
hay carpeta de documentación, indica que fijes `profile` en el fichero y ejecutes `init`.

## Relacionado { #related }

[Casos de uso en un solo fichero](single-file.md) ·
[Documentos del proyecto](project-documents.md) · [Configuración](../configuration/index.md)
