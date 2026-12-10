---
title: "Lección 6 - Validar la funcionalidad con MCP de Playwright"
description: "Configura el servidor MCP de Playwright y observa el filtrado en un navegador desde el worktree existente."
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

Crear código implica trabajar con datos y servicios externos. Los servidores Model Context Protocol (MCP) permiten a Copilot ampliar sus herramientas y servicios.

En esta lección:

- comprenderás qué es MCP y cómo lo utiliza Copilot CLI;
- añadirás el servidor MCP de Playwright;
- pedirás al agente que controle un navegador y explore la funcionalidad de filtrado.

## Escenario

Las pruebas automatizadas son importantes, pero validar una interfaz requiere interactuar con ella. Quieres que Copilot pueda utilizar el sitio como lo haría una persona para automatizar comprobaciones y aumentar la confianza en la actualización.

## Configurar MCP

Utiliza `/mcp` para revisar los servidores disponibles y sigue las instrucciones de configuración para añadir Playwright. Conserva solo los permisos necesarios para que Copilot pueda abrir el sitio, navegar por él y observar el comportamiento.

## Probar el filtrado

Pide a Copilot que abra el sitio publicado localmente y pruebe los filtros. Indica los casos que debe comprobar y solicita una breve explicación de cada resultado.
