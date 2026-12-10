---
title: "Lección 4 - Guiar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, esas directrices deben estar disponibles para Copilot. Los archivos de instrucciones describen qué código quieres y cómo debe estructurarse.

En esta lección:

- explorarás las instrucciones del repositorio y los archivos de instrucciones específicos de rutas;
- actualizarás las instrucciones para añadir estándares de programación;
- comprobarás el efecto de las instrucciones en el código de filtrado.

## Escenario

Tailspin Toys dispone de directrices y requisitos de desarrollo. Entre ellos se incluyen estándares de documentación y convenciones de código que Copilot debe seguir.

## Explorar las instrucciones

Inspecciona los archivos `.github/copilot-instructions.md` y los archivos de instrucciones específicos en `.github/instructions/`. Identifica qué directrices se aplican al repositorio y a cada ruta.

## Añadir un estándar

Añade una directriz clara y práctica para que el código nuevo incluya comentarios solo cuando aporten contexto que no se deduce del propio código. Después, pide a Copilot que aplique las instrucciones al código de filtrado y revisa el resultado con `/diff`.
