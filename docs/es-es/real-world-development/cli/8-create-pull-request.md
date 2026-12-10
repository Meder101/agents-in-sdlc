---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios"
description: "Revisa el cambio completo, crea la solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

En esta lección revisarás el cambio completo de filtrado, crearás una solicitud de incorporación de cambios y utilizarás Agent Merge solo después de que la evidencia de las comprobaciones sea satisfactoria.

En esta lección:

- revisarás las instrucciones, la habilidad, el agente de control de calidad y las pruebas;
- crearás una solicitud de incorporación de cambios con un resumen y pruebas;
- comprobarás las ejecuciones de CI y los comentarios de revisión;
- autorizarás Agent Merge únicamente después de la revisión.

## Revisar el cambio

Utiliza `/diff` y revisa los archivos modificados. Comprueba que la funcionalidad coincide con la incidencia y que no existen cambios accidentales.

## Crear la solicitud

Utiliza `/pr` o una conversación con el agente para crear la solicitud de incorporación de cambios. Incluye el propósito del cambio, las decisiones principales y las pruebas ejecutadas.

## Combinar con seguridad

No autorizues la combinación hasta que las comprobaciones requeridas estén completas y hayas revisado la evidencia. Si CI o la revisión detectan un problema, corrígelo y actualiza la solicitud antes de volver a intentarlo.
