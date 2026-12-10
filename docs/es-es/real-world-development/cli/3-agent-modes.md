---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Explora los modos Plan y Autopilot para acordar un enfoque, crear el filtrado a partir de una incidencia y revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-05
---

Las modificaciones amplias requieren un proceso más sólido. GitHub Copilot CLI ofrece modos que ayudan a planificar, desarrollar y revisar una funcionalidad sin perder el control.

En esta lección:

- iniciarás una conversación desde una incidencia de GitHub;
- definirás los requisitos en el modo **Plan**;
- implementarás la funcionalidad en el modo **Autopilot**;
- revisarás el código y validarás el comportamiento.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan acotar los juegos por categoría y editor. La incidencia describe la funcionalidad, pero debes acordar detalles antes de programar. Utilizarás el modo Plan para resolver esas decisiones y, después, Autopilot para una implementación delimitada.

## Planificar el enfoque

Abre una conversación desde la incidencia y utiliza el modo **Plan** para indicar el comportamiento esperado, las restricciones y los posibles casos límite. Solicita que el plan identifique los archivos que podrían cambiar y las comprobaciones necesarias.

## Desarrollar con Autopilot

Revisa el plan y corrígelo si es necesario. Cuando el enfoque esté claro, cambia a **Autopilot** y permite que Copilot implemente el cambio dentro del alcance acordado.

## Revisar e interactuar

Cambia a **Interactive** para mantenerte implicado en cambios concretos. Inspecciona las diferencias, ejecuta las pruebas y pide correcciones cuando el comportamiento no coincida con los requisitos.
