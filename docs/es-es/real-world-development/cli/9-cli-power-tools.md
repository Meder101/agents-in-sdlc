---
title: "Lección 9 - Herramientas avanzadas de GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir conversaciones y delegar opcionalmente tareas al agente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con él. Estos comandos muestran funcionalidades avanzadas, información interna y opciones de configuración adicionales. Ya has utilizado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás otros útiles.

En esta lección:

- utilizarás `/context` y `/compact` para comprender cómo Copilot gestiona el contexto de la conversación;
- utilizarás `/model` para explorar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una conversación;
- explorarás comandos opcionales para el trabajo paralelo, los worktrees y la delegación al agente en la nube.

## Escenario

Has completado el flujo principal de CLI. Ahora veremos algunas funcionalidades adicionales: gestionar el contexto, cambiar de modelo, compartir conversaciones y delegar opcionalmente trabajo al [agente en la nube de Copilot][about-cloud-agent].

## Explora el contexto de Copilot CLI

Cuando trabajes en tareas más grandes o complejas, puedes alcanzar el límite de la ventana de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando sea necesario, y puedes inspeccionarla o compactarla tú mismo con comandos de barra.

1. Vuelve a tu Codespace y inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado. Puede que no haya un cambio notable si la conversación ya era pequeña.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena la ventana. Utiliza `/compact` cuando quieras elegir el momento. Utiliza `/clear` o `/new` al cambiar a una tarea no relacionada y quieras una conversación nueva.

## Elige tu modelo

Los distintos modelos tienen diferentes puntos fuertes y preferencias. Copilot CLI te permite listar y seleccionar el modelo que quieres utilizar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una conversación

Trabajar en equipo y compartir aprendizajes ayuda a todos a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una conversación a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en tu versión.
2. Si quieres compartir esta conversación, elige el destino que se ajuste a tus necesidades, como `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicarlo. Las exportaciones pueden incluir indicaciones, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que tu equipo no tenga intención de compartir.

## Opcional: ampliar o delegar

El taller principal está completo. Copilot CLI también ofrece comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree de Git aislado para una tarea independiente.
- `/delegate` puede enviar una tarea al agente en la nube de Copilot, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales porque pueden crear worktrees o trabajo remoto adicional. Inicia una tarea nueva y bien delimitada antes de probarlos y revisa el resultado mediante tu flujo normal. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y próximos pasos

Los comandos de barra de Copilot CLI permiten configurarlo, compartir conversaciones y observar lo que ocurre internamente. En esta lección:

- utilizaste `/context` y `/compact` para explorar cómo Copilot gestiona el contexto;
- utilizaste `/model` para explorar los modelos disponibles;
- aprendiste cómo `/share` puede exportar o compartir una conversación;
- exploraste el trabajo paralelo, los worktrees y la delegación al agente en la nube.

Hay más comandos de barra disponibles y mucho más que explorar con Copilot CLI. Cierra el recorrido [revisando lo aprendido][next-lesson] y los próximos pasos.

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
