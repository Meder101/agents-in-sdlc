---
title: "Lección 2 - Añadir valoraciones por estrellas: una victoria rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es momento de realizar el primer cambio en el proyecto. Mantendrás el cambio pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página de inicio todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación específica de Copilot en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño en el proyecto;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para confirmar el cambio en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas, que ya aparece en la página de detalles. Las tarjetas de la página de inicio solo muestran el título, la categoría, el editor y la descripción. Como ejercicio inicial, harás que el agente muestre la valoración existente en cada tarjeta.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. Una conversación normal utiliza el repositorio y la rama de Git que están activos en tu terminal. Las conversaciones guardadas permiten volver a la misma discusión, mientras que los archivos y la rama siguen siendo el estado normal de Git del disco.

Dentro de una conversación verás tus indicaciones y las respuestas del agente, la actividad de las herramientas a medida que explora y edita archivos, y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

1. Vuelve a tu Codespace.
2. Abre el terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot mediante:

   ```bash
   copilot --yolo
   ```

4. Inicia una conversación nueva con `/new`.
5. Usa esta indicación:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revisa las diferencias

Todos los cambios generados por IA merecen una revisión antes de combinarse. Utiliza `/diff` para inspeccionar los archivos modificados y comprobar si el cambio coincide con los requisitos.
