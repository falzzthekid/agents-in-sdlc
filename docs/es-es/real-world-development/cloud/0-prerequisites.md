---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios del agente de GitHub Copilot en la nube, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys y un [codespace][codespaces] para editar los archivos de instrucciones y revisar el trabajo del agente en la nube.

## Configuración del repositorio del laboratorio

Haz una copia del repositorio desde la [plantilla][template-repository]. La nueva instancia contendrá los archivos necesarios para el laboratorio.

1. En una nueva ventana del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu copia seleccionando el botón **Use this template** y luego **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. De lo contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio que creaste; la necesitarás durante el taller.

> [!NOTE]
> **El backlog ya está preparado**
>
> Al crear el repositorio desde la plantilla, se crean automáticamente incidencias de GitHub. Trabajarás a partir de ellas durante el taller.

## Creación de un codespace

Abre el repositorio creado y selecciona el botón verde **Code**. En la pestaña **Codespaces**, selecciona **+** para crear un codespace.

![Botón Code](../../../_images/ex0-code-button.png)

La creación tarda unos minutos. Mientras termina, puedes preparar Copilot para el resto del taller.

> [!CAUTION]
> Mantén abierto el codespace para utilizarlo en los ejercicios siguientes.

> [!NOTE]
> Este taller puede ejecutarse en un codespace o en un [contenedor de desarrollo][dev-containers] local. Ambos entornos incluyen los requisitos previos necesarios.

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Resumen

Has creado tu copia del repositorio del laboratorio y el codespace que utilizarás con el agente de GitHub Copilot en la nube.

## Siguiente paso

Continúa con [el ejercicio 1: Instrucciones personalizadas][next-lesson].

[next-lesson]: ../1-custom-instructions/
