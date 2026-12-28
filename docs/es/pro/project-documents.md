---
title: Documentos del proyecto
description: El glosario, la visión, los riesgos, el plan de iteraciones y el registro de decisiones de rup-flow Pro, qué contiene cada uno y qué le pide check.
edition: pro
since: "2.0"
---

# Documentos del proyecto { #project-documents }

Además de los modelos y los casos de uso, un [perfil](profiles.md) pide unos pocos documentos
sobre el proyecto en su conjunto. `init` los escribe vacíos; los rellenas tú o el agente.

| Documento | Fichero | `essential` | `complete`, `large` |
| --- | --- | :---: | :---: |
| Visión | `01-requirements/vision.md` | Sí | Sí |
| Glosario | `00-domain-model/glossary.md` | Sí | Sí |
| Riesgos | `05-quality/risks.md` | | Sí |
| Plan de iteraciones | `05-quality/iterations.md` | | Sí |
| Registro de decisiones | `05-quality/decision-log.md` | | Sí |

Lo que todavía no se sabe es una pregunta abierta (`Q-xxx`) escrita donde iría la respuesta, no
una celda rellenada para contentar a `check`. Lo que `check` notifica aquí es una advertencia,
y falla con `--strict`.

## Visión { #vision }

Una página como máximo, con cuatro secciones: `Problem`, `Users`, `Goals` y `Out of scope`.
Conserva estos encabezados.

`check` pide que ninguna sección esté vacía y que la página no pase de 500 palabras.

## Glosario { #glossary }

| Columna | Contiene |
| --- | --- |
| Term | La palabra que usa el proyecto |
| Meaning | Lo que significa, en una frase |
| Avoid | Otras palabras para lo mismo, separadas por comas |

`check` pide que:

- haya al menos un término y que todos tengan significado;
- un término tenga un solo significado, también comparado con el diccionario del modelo de
  dominio;
- las fichas de casos de uso y los diagramas del modelo de dominio no usen una palabra de
  `Avoid`.

## Requisitos no funcionales { #non-functional-requirements }

Siguen en el catálogo de requisitos, `01-requirements/requirements.md`, con las columnas `ID`,
`Quality attribute`, `Requirement`, `Measure` y `Priority`. Todos los perfiles piden, en cada
fila `RNF-xxx`, una cifra y cómo se mide. Se acepta una fila que cite una pregunta abierta.

## Riesgos { #risks }

| Columna | Contiene |
| --- | --- |
| ID, Risk | Un identificador como `R-001` y lo que puede salir mal |
| Exposure | `high`, `medium` o `low` |
| Architecture | `yes` cuando el riesgo puede cambiar la estructura del sistema |
| Mitigation | Qué se hace al respecto |
| Use cases | Los casos de uso a los que afecta, por nombre, separados por comas |

`check` pide al menos un riesgo, una de las tres exposiciones, una mitigación y casos de uso
que existan.

## Plan de iteraciones { #iteration-plan }

| Columna | Contiene |
| --- | --- |
| Iteration | Su número o nombre, en orden de ejecución |
| Use cases | Por nombre, separados por comas |
| Risks | Los identificadores de los riesgos que resuelve |
| Done when | La condición que la cierra |

Van primero las iteraciones que resuelven los riesgos de arquitectura más altos. `check` pide
que:

- haya al menos una iteración;
- todos los casos de uso estén en alguna, y existan los casos de uso y los riesgos nombrados;
- todo riesgo de arquitectura `high` esté en alguna iteración;
- una iteración no resuelva un riesgo de arquitectura más alto que una anterior; las que no
  resuelven ninguno de arquitectura quedan fuera de la comparación.

Desde Pro 2.1.0, la columna `Use cases` de las dos tablas admite identificadores de casos de uso, como
`UC-001`, además de nombres.

## Registro de decisiones { #decision-log }

`decision-log.md` tiene dos tablas. `Decisions` contiene `ID`, `Date`, `Decision` y `Why`.
`Discarded` contiene las ideas rechazadas, con el motivo, para que no se vuelvan a proponer.
Una decisión que necesita más de una línea tiene además su propio fichero en
`05-quality/decisions/`:

```console
RUP template templates/quality/decision.md --out docs/rup/05-quality/decisions/DEC-001-storage.md
```

`check` pide al menos una decisión, un motivo en cada fila de las dos tablas y una fila para
cada fichero `DEC-xxx`.

## Relacionado { #related }

[Perfiles](profiles.md) · [El conjunto de documentación completo](documentation-set.md) ·
[Dibujar y revisar diagramas](../guides/render-and-check.md)
