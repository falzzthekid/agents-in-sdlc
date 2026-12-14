---
title: "Lección 12 - Implementa el sitio con GitHub Pages"
description: "Usa la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de incorporación de cambios y verificar el cuestionario publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Da al Cuestionario Espacial un lugar público mediante su implementación con GitHub Pages. Copilot puede preparar el flujo de trabajo y guiar la implementación, pero tú sigues siendo responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección:

- pedirás a Copilot que configure una implementación de GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de incorporación de cambios antes de combinarla;
- supervisarás la implementación y verificarás el sitio publicado.

## Escenario

El Cuestionario Espacial ya está en un repositorio de GitHub, pero todavía necesita una forma sencilla de que las personas lo prueben. Publicar el sitio de archivo único con GitHub Pages lo hace disponible desde una URL pública sin añadir un servidor ni una dependencia de ejecución.

## Pide a Copilot que prepare la implementación

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar e enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta instrucción. Con **Approve all**, no esperes un mensaje de confirmación independiente.

En la sesión de la aplicación Copilot para `space-quiz`, envía esta instrucción:

```plaintext
Prepara una implementación de GitHub Pages para este repositorio. Crea un flujo de trabajo de GitHub Actions que compile el sitio web si es necesario y lo implemente en GitHub Pages después de que los cambios lleguen a la rama predeterminada. Añade un README que describa la aplicación y explique cómo ejecutarla localmente si aún no existe. Crea una solicitud de incorporación de cambios con estos cambios e informa de su enlace y de cualquier configuración o permiso de Pages necesario. No combines, no habilites la combinación automática, no cambies la configuración de Pages ni implementes. Detente y espera a que revise.
```

## Revisa el flujo de trabajo y la solicitud de incorporación de cambios

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de incorporación de cambios, incluidos los pasos de compilación e implementación del flujo de trabajo, sus activadores y sus permisos.
3. Confirma que el flujo de trabajo se implementa desde la rama predeterminada, no desde una solicitud de incorporación de cambios sin combinar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones necesarias de la solicitud de incorporación de cambios antes de autorizar la combinación.

## Autoriza la combinación y la implementación

> [!WARNING]
> La siguiente instrucción autoriza al agente a combinar la solicitud de incorporación de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de terminar la revisión y confirmar el repositorio y la solicitud de incorporación de cambios. La configuración de aprobaciones puede permitir estas acciones sin otro aviso de confirmación.

Reemplaza `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios revisada y envía esta instrucción independiente:

```plaintext
He revisado la solicitud de incorporación de cambios <PR_NUMBER> de este repositorio y autorizo su combinación e implementación. Habilita GitHub Pages mediante GitHub Actions, combina esa solicitud de incorporación de cambios solo después de que superen las comprobaciones necesarias y supervisa la implementación hasta que tenga éxito. Informa de la URL final del sitio web publicado. Si no tienes permiso para habilitar Pages o combinar, indica exactamente qué debo aprobar o hacer; no informes de un éxito hasta que el sitio esté activo.
```

![Diagrama de tres etapas: una solicitud de incorporación de cambios combinada de space-quiz; una ejecución correcta de GitHub Actions de Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el Cuestionario Espacial publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verifica la implementación

1. Sigue la ejecución de implementación de GitHub Actions hasta que tenga éxito.
2. Abre la URL informada y confirma que el Cuestionario Espacial se carga.

Si el agente no puede habilitar Pages ni combinar la solicitud de incorporación de cambios, sigue las instrucciones específicas que te proporcione. No des por terminada la tarea hasta que la implementación tenga éxito y el sitio activo se cargue.

## Resumen y siguientes pasos

Tu Cuestionario Espacial ya está disponible como sitio activo y has verificado la implementación en lugar de confiar en el informe del agente. Continúa con [Lección 13: Revisión y siguientes pasos][next-lesson].

[next-lesson]: ../13-review/
