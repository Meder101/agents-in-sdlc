---
slug: es-es/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crea, verifica y entrega dos cambios en Tailspin Toys mientras aprendes los modos, las personalizaciones, las herramientas MCP y la automatización de solicitudes de incorporación de cambios de Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** incorpora GitHub Copilot a tu terminal como asistente de programación con agentes. Explora bases de código, genera código, ejecuta comandos y se conecta a herramientas externas, todo desde la línea de comandos, para que puedas mantener el flujo sin cambiar a un editor gráfico.

El taller sigue un único flujo continuo de Tailspin Toys. Instalarás Copilot CLI, realizarás dos cambios en el proyecto, configurarás instrucciones y habilidades, validarás la funcionalidad con Playwright MCP y utilizarás agentes personalizados y solicitudes de incorporación de cambios. El recorrido termina con herramientas avanzadas de CLI y un repaso de las personalizaciones reutilizables.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea el repositorio y el codespace |
| [1. Instalar Copilot CLI][ex1] | Instalación | Instala y autentica Copilot CLI |
| [2. Añadir valoraciones por estrellas][ex2] | Primer cambio | Muestra las valoraciones existentes y combina la primera PR |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica, desarrolla y revisa una funcionalidad |
| [4. Instrucciones personalizadas][ex4] | Contexto | Añade directrices y aplícalas al filtrado |
| [5. Habilidades de agente][ex5] | Comprobaciones repetibles | Personaliza y ejecuta `quality-checks` |
| [6. MCP de Playwright][ex6] | Herramientas externas | Prueba la funcionalidad en un navegador |
| [7. Agente de control de calidad][ex7] | Requisitos y cobertura | Crea un agente especializado y reúne pruebas |
| [8. Crear y combinar la PR][ex8] | Revisión y combinación | Revisa el cambio y utiliza Agent Merge |
| [9. Herramientas avanzadas de CLI][ex9] | Funciones de CLI | Explora contexto, modelos, uso compartido y delegación |
| [10. Repaso y próximos pasos][ex10] | Resumen | Repasa el flujo y los recursos siguientes |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo de **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Conocimientos básicos de operaciones de terminal/línea de comandos
- [ ] Git instalado y configurado

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que utiliza este taller, así que puedes completar con él todos los recorridos.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, asegúrate de que tu administrador haya habilitado Copilot CLI.

## Primeros pasos

**[Empieza con el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[foundry]: 8-foundry-agent/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
