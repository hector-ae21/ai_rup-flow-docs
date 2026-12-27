---
title: Contribuir
description: Cómo mejorar la documentación de rup-flow e informar de problemas en la skill.
---

# Contribuir

## La documentación { #the-documentation }

Este sitio está en [ai_rup-flow-docs](https://github.com/hector-ae21/ai_rup-flow-docs). Trabaja en
una rama, ejecuta `npm run verify` y abre un pull request.

Reglas que mantienen el sitio honesto:

- Documenta el comportamiento ya publicado. Se documentan tanto la edición gratuita como rup-flow Pro; marca
  cada página, fila de tabla o paso que pertenezca a Pro con `edition: pro` en el front matter
  o con la marca Pro.
- No documentes nunca un comportamiento que no existe, ni prometas un elemento de la hoja de ruta como si ya
  estuviera publicado.
- Los ejemplos no contienen credenciales ni datos privados.
- Los diagramas son fuentes PlantUML en `docs/assets/diagrams/sources`, dibujadas con un aspecto claro y otro
  oscuro; edita la fuente, nunca el SVG.

## La skill { #the-skill }

La edición gratuita se desarrolla en [ai_rup-flow](https://github.com/hector-ae21/ai_rup-flow):
informa allí de un problema o propón un cambio. El código fuente de rup-flow Pro es privado:
informa de sus problemas en las issues del repositorio de documentación con la plantilla de
documentación. En ambos casos indica qué edición y versión (`RUP version`) usas.

## Informar de un problema { #reporting-a-problem }

Abre una issue con la plantilla de documentación. Comunica las vulnerabilidades en privado como se describe
en la política de seguridad.
