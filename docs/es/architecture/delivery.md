---
title: Entrega y ramas
description: Cómo se gestionan las ramas, las versiones y los lanzamientos de rup-flow, y cómo se publica esta documentación.
---

# Entrega y ramas

## Dos repositorios { #two-repositories }

Cada edición tiene su propio repositorio. La skill gratuita es pública; rup-flow Pro es
privado e incorpora el repositorio gratuito como submódulo. Lo que Pro publica es el paquete
construido a partir de él, no el código fuente.

<div class="site-diagram" role="region" aria-label="Diagrama UML desplazable del modelo de ramas y versiones" tabindex="0" markdown>

![El repositorio público gratuito publica el paquete gratuito y el repositorio privado Pro lo incorpora como submódulo y publica el paquete Pro; el sitio público de documentación describe ambos](../../assets/diagrams/light/branch-model.svg#only-light)
![El repositorio público gratuito publica el paquete gratuito y el repositorio privado Pro lo incorpora como submódulo y publica el paquete Pro; el sitio público de documentación describe ambos](../../assets/diagrams/dark/branch-model.svg#only-dark)

</div>

[Abrir el código PlantUML](../../assets/diagrams/sources/branch-model.puml)

| Repositorio | Contiene | Etiqueta de Git | Paquete |
| --- | --- | --- | --- |
| [ai_rup-flow](https://github.com/hector-ae21/ai_rup-flow), público | La edición gratuita | `vMAJOR.MINOR.PATCH` | `rup-flow-free-<version>.zip` |
| Pro, privado | La capa, la construcción, los tests y la licencia de Pro, con la edición gratuita en `free/` | `pro-vMAJOR.MINOR.PATCH` | `rup-flow-pro-<version>.zip` |

El repositorio gratuito está completo por sí solo y no contiene nada de Pro. El submódulo de
Pro apunta a una etiqueta de publicación de la edición gratuita, así que la construcción de
Pro siempre contiene una versión gratuita conocida, y el paquete Pro la indica. La rama
`main` de cada repositorio solo admite cambios mediante pull requests con `CI complete`.

## Del cambio al paquete { #from-change-to-package }

<div class="site-diagram" role="region" aria-label="Diagrama UML desplazable del proceso de publicación" tabindex="0" markdown>

![Una pull request ejecuta la CI; cuando la CI está completa, se fusiona; una etiqueta de Git con la versión incrementada y el registro de cambios escrito inicia el workflow de publicación, que comprueba, construye y empaqueta; la release de GitHub lleva el ZIP versionado, que se sube a la ficha del marketplace](../../assets/diagrams/light/release-pipeline.svg#only-light)
![Una pull request ejecuta la CI; cuando la CI está completa, se fusiona; una etiqueta de Git con la versión incrementada y el registro de cambios escrito inicia el workflow de publicación, que comprueba, construye y empaqueta; la release de GitHub lleva el ZIP versionado, que se sube a la ficha del marketplace](../../assets/diagrams/dark/release-pipeline.svg#only-dark)

</div>

[Abrir el código PlantUML](../../assets/diagrams/sources/release-pipeline.puml)

| Job | Comprobaciones |
| --- | --- |
| Validate | Formato de la skill, enlaces, ningún nombre con aspecto de ser sensible, ninguna plantilla Pro en el árbol gratuito |
| Test | La batería de tests de la CLI en Linux y Windows con Node.js 18 y 22 |
| Render | `init`, `new use-case`, `render` y `check` contra un servidor PlantUML real |
| Pro tests | La skill Pro construida: todos los comandos, el explorador, el proyecto de ejemplo y el paquete |

Validate, Test y Render se ejecutan en el repositorio gratuito, y Pro tests en el repositorio
Pro.

El workflow de publicación comprueba que la etiqueta de Git coincide con la versión de los
ficheros (en Pro, también que el submódulo esté en una etiqueta de publicación de la edición
gratuita), ejecuta los tests, construye el paquete y lo adjunta a la release de GitHub con la
sección del registro de cambios como notas. Una versión publicada nunca se sobrescribe.

## Identidad de la versión { #version-identity }

Un paquete nombra su versión en tres sitios que deben coincidir: el nombre del fichero, los
metadatos de `SKILL.md` y la salida de `RUP version`. Pro nombra además la versión gratuita
que contiene. Consulta [Versionado y URL](../releases/versioning.md).

## Esta documentación { #this-documentation }

El sitio se construye con MkDocs Material y se publica con Mike, desde el repositorio público
`ai_rup-flow-docs`. El selector de versiones usa el `MAJOR.MINOR` de la edición gratuita, y Pro
se documenta en la línea de la versión gratuita que contiene. Cada publicación aprobada
recibe una etiqueta de Git inmutable y una release de GitHub.

## Relacionado { #related }

[Ediciones y punto de extensión](editions.md) · [Calidad y decisiones](decisions.md)
