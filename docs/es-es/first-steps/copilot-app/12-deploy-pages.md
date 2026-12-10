---
title: "Lección 12 - Implementar el sitio con GitHub Pages"
description: "Utiliza la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de incorporación de cambios y verificar el cuestionario espacial publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Da al cuestionario espacial un lugar público mediante su implementación con GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar la implementación, pero tú eres responsable de revisar los cambios y confirmar que el sitio está activo.

En esta lección:

- pedirás a Copilot que configure una implementación de GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de incorporación de cambios antes de combinarla;
- seguirás la implementación y verificarás el sitio publicado.

## Escenario

El cuestionario espacial ya está en un repositorio de GitHub, pero todavía necesita una forma sencilla de probarlo. Publicar el sitio de un solo archivo con GitHub Pages lo hace disponible desde una URL pública sin añadir un servidor ni una dependencia de runtime.

## Pide a Copilot que prepare la implementación

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar y enviar código. Revisa la configuración de aprobación y el repositorio de destino antes de enviar esta indicación. Con **Approve all**, no debes esperar otro aviso de confirmación.

En la sesión de la aplicación Copilot de `space-quiz`, envía esta indicación:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la solicitud de incorporación de cambios

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de incorporación de cambios, incluidos los pasos de compilación e implementación del flujo de trabajo, los desencadenadores y los permisos.
3. Confirma que el flujo de trabajo se implementa desde la rama predeterminada, no desde una solicitud de incorporación de cambios sin combinar.
4. Solicita las correcciones necesarias y revisa las diferencias actualizadas. Espera a que pasen las comprobaciones requeridas antes de autorizar la combinación.

## Autoriza la combinación y la implementación

> [!WARNING]
> La indicación siguiente autoriza al agente a combinar la solicitud de incorporación de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de finalizar la revisión y confirmar el repositorio y la solicitud de incorporación de cambios. La configuración de aprobación puede permitir estas acciones sin otro aviso de confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios que revisaste y envía por separado esta indicación:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres fases: una solicitud de incorporación de cambios de space-quiz combinada; una ejecución de GitHub Actions Deploy website correcta con los pasos Build website, Upload artifact y Deploy to Pages; y el cuestionario espacial publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verifica la implementación

1. Sigue la ejecución de implementación de GitHub Actions hasta que finalice correctamente.
2. Abre la URL indicada y confirma que el cuestionario espacial se carga.

Si el agente no puede habilitar Pages ni combinar la solicitud de incorporación de cambios, sigue las instrucciones específicas que proporcione. No des por terminada la tarea hasta que la implementación se complete y el sitio activo se cargue.

## Resumen y pasos siguientes

Tu cuestionario espacial ya está disponible como sitio activo y has comprobado la implementación en lugar de confiar en el informe del agente. Continúa con [la lección 13: Repaso y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
