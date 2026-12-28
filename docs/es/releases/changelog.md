---
title: Registro de cambios
description: Cambios de la skill gratuita rup-flow, versión a versión. El registro de cambios de Pro está en la sección Pro.
---

# Registro de cambios

Cambios de la skill gratuita. El formato sigue [Keep a Changelog](https://keepachangelog.com/) y el proyecto usa [Semantic Versioning](https://semver.org/). Las versiones de Pro están en el [registro de cambios de Pro](../pro/versions.md).

## Sin publicar { #unreleased }

## 1.4.1

### Añadido

- `new use-case` admite `--origin requirements|code|diagram`, o `origin` de la configuración; un caso de uso que sale del código lo tiene como fuente de verdad.

### Corregido

- `server health` arrancaba el servidor: `server up`, `down` y `health` hacen lo que dicen y cualquier otra acción se rechaza. `health` sigue funcionando.
- `init` escribe un `--code-root` absoluto como una ruta relativa al proyecto, y avisa cuando no puede.
- `render` escribe una vista PNG que falta aunque el SVG esté al día.

## 1.4.0

### Añadido

- Para los módulos de extensión, un punto `init` que puede cambiar los ficheros que escribe `init` y los ajustes que guarda, y un punto `embedded` para los diagramas escritos dentro de documentos, que `render` dibuja junto al documento y `check` espera.

### Corregido

- Un diagrama con un elemento llamado `Error` ya no se notifica como error de sintaxis: el error se lee de lo que responde el servidor PlantUML, y se muestran su mensaje y su línea.

### Cambiado

- `new use-case` deja vacías las celdas de análisis y diseño de la trazabilidad cuando el caso de uso no tiene ficha de esa disciplina.

## 1.3.0

### Añadido

- Un punto de extensión `written` para los módulos de extensión, que se llama después de que `init` o el índice escriban la documentación.
- Para los módulos de extensión, un punto `useCaseFiles` sobre las plantillas de `new use-case`, comandos de la forma `new <kind>` y `newUseCase` en el contexto de un comando.

### Cambiado

- El proyecto es el directorio más cercano con `rup.config.json`, desde el actual hacia arriba. `new`, `index`, `render`, `check` y los comandos de una extensión fallan cuando no hay ninguno.
- `init` fija `codeRoot` en `src` cuando esa carpeta existe y no se indica `--code-root`.
- El consejo sobre Pro solo lo imprime `init`.
- Un caso de uso nuevo no tiene requisito salvo que se indique `--requirement`, y `check` informa del que esté vacío en la trazabilidad.
- Las tablas de las plantillas se distribuyen sin filas de ejemplo.

### Corregido

- La plantilla de especificación mantiene el inicio y la decisión en una columna, leída de arriba abajo.
- El diagrama de clases del ejemplo de la tienda usa `CreateOrderView` y `OrderController`.

## 1.2.0

### Añadido

- Una lista `advice` en `check` para los módulos de extensión: se imprime y nunca hace fallar, ni siquiera con `--strict`.
- Referencias sobre las multiplicidades del modelo de dominio simplificado, sobre las decisiones y los caminos de una especificación y sobre include frente a extend.

### Cambiado

- La plantilla de especificación usa un `<<choice>>` por cada decisión y marca los caminos principal, de fallo y de cancelación con el estilo de línea y la etiqueta.
- La plantilla del modelo de dominio simplificado da multiplicidades e indica la dirección de cada relación.
- El ejemplo de la tienda está redibujado.

## 1.1.0

### Añadido

- Puntos de extensión: un módulo en `scripts/pro/index.mjs` puede registrar comandos con su línea de uso, comprobaciones, un transformador del índice de casos de uso, ficheros para `init` y variables de plantilla. Sin ese módulo, la línea de comandos se comporta como antes.

## 1.0.2

### Añadido

- Un plugin y un marketplace de Claude Code, para que `/plugin install rup-flow@rup-flow` instale la skill.
- `template` es un comando de rup-flow Pro: la edición gratuita se detiene con la dirección de Pro.

### Corregido

- La documentación se ha trasladado a <https://hector-ae21.github.io/ai_rup-flow-docs/>: los enlaces de la skill, los mensajes y los documentos generados apuntan allí.
- Las preguntas sobre privacidad van a las incidencias del [repositorio de la skill](https://github.com/hector-ae21/ai_rup-flow).

## 1.0.1

### Corregido { #fixed }

- `init` crea la raíz del proyecto cuando no existe, en lugar de fallar con una traza de pila.

## 1.0.0

Primera versión de la edición gratuita a partir de un historial limpio. Convierte requisitos en un conjunto básico de documentación RUP con diagramas PlantUML para cualquier agente de programación.

### Añadido { #added }

- El modelo de dominio simplificado, los actores, los requisitos, la ficha de requisitos del caso de uso con su diagrama de estados de especificación, las clases de análisis y la lista de preguntas abiertas.
- La CLI: `init`, `new use-case`, `index`, `render`, `check`, `instructions`, `server`, `health`, `config`, `editions` y `version`.
- `editions.json`: un catálogo de cada diagrama, documento, flujo de trabajo y herramienta, marcado como Free o Pro. La CLI carga `scripts/pro/index.mjs` cuando existe a su lado y, para todo lo que queda fuera de la edición, se detiene con un mensaje que menciona Pro.
- Destinos de instrucciones para quince tipos de agente: AGENTS.md, Claude, Gemini, Copilot, Cursor, Windsurf, Cline, Roo Code, Kilo Code, Continue, JetBrains Junie, Amazon Q Developer, Zed, Aider y un fichero portátil para cualquier agente con shell.
- `install.mjs --dir <folder>` instala la skill en la carpeta de skills de cualquier cliente.
- Paquetes de publicación versionados: `rup-flow-free-<version>.zip`.
