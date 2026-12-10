---
title: "Lección 10 - Repaso y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Utilizaste GitHub Copilot CLI durante un flujo continuo de Tailspin Toys. Tú:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste el problema de filtrado preparado;
- añadiste valoraciones por estrellas, revisaste el resultado en un navegador reenviado y combinaste manualmente la primera solicitud de incorporación de cambios;
- partiste del problema de filtrado, definiste el enfoque en el modo Plan, lo desarrollaste en el modo Autopilot y lo revisaste en el modo Interactive;
- orientaste al agente con instrucciones personalizadas y personalizaste la habilidad `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadiste el servidor Model Context Protocol (MCP) de Playwright y lo utilizaste para explorar el filtrado en un navegador real;
- creaste y seleccionaste un agente personalizado de control de calidad para evaluar requisitos, cobertura, resultados de habilidades y pruebas del navegador;
- revisaste el cambio completo de filtrado y autorizaste Agent Merge para su solicitud de incorporación de cambios;
- exploraste comandos de barra para contexto, modelos, uso compartido y, opcionalmente, delegación en la nube.

## Qué has entregado

El taller tiene dos hitos de solicitudes de incorporación de cambios, cada uno en su propia rama a partir de `main` actualizado:

1. **Valoraciones por estrellas:** muestra el `starRating` existente y un estado explícito sin valoración en las tarjetas de juegos.
2. **Filtrado y flujo de calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la funcionalidad, personaliza el informe de `quality-checks`, crea un perfil de control de calidad y añade las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su solicitud de incorporación de cambios, utilizaste la misma conversación y rama. Combinamos ese trabajo en una solicitud de incorporación de cambios para agilizar el taller.

## Distintos tipos de verificación

Comprobaste el código de varias formas: pruebas automatizadas, inspección propia en el navegador y exploración del navegador de Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y presentó los resultados en tu formato. El control de calidad reunió esos resultados con una revisión de requisitos y cobertura de pruebas antes de crear la solicitud de incorporación de cambios.

Las pruebas añadidas deben cubrir carencias reales; una ejecución de control de calidad que no necesite pruebas nuevas puede ser correcta. Revisa el código y las pruebas antes de autorizar la combinación y actualiza las pruebas afectadas después de realizar cambios.

## Procedimientos recomendados

El contexto y las herramientas que proporcionas a Copilot influyen en su trabajo. En este taller actualizaste instrucciones, personalizaste una habilidad, creaste un perfil de control de calidad y configuraste un servidor MCP. Reutiliza estas personalizaciones en distintas conversaciones y ajústalas a las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especializadas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Utiliza **Plan** para razonar sobre un enfoque antes de desarrollar, **Interactive** para mantener el control de cambios concretos y **Autopilot** para tareas bien delimitadas. Elige un modelo más rápido para modificaciones rutinarias y uno más capaz para el trabajo complejo.
