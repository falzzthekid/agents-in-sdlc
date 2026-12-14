---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente al agente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI incluye comandos de barra que permiten interactuar con funciones avanzadas y opciones de configuración.

En esta lección:

- utilizarás `/context` y `/compact` para gestionar el contexto de la conversación;
- utilizarás `/model` para seleccionar un modelo;
- aprenderás cómo `/share` puede exportar una sesión;
- explorarás opciones para trabajo paralelo, worktrees y delegación al agente en la nube.

## Explora el contexto

1. Vuelve a tu codespace y abre Copilot CLI desde la raíz del repositorio.
2. Ejecuta:

   ```plaintext
   /context
   ```

3. Revisa el modelo, el uso de tokens y la distribución del contexto.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Ejecuta `/context` de nuevo y compara el resultado.

> [!NOTE]
> Usa `/clear` o `/new` al cambiar a una tarea sin relación si necesitas una conversación nueva.

## Elige tu modelo

1. Ejecuta:

   ```plaintext
   /model
   ```

2. Selecciona otro modelo disponible o presiona <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

El comando `/share` puede exportar una sesión a Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Ejecuta `/help` y revisa las opciones de `/share`.
2. Elige un destino adecuado, como `/share file` para una exportación local.
3. Revisa el contenido exportado antes de compartirlo.

No publiques contenido del repositorio o de una conversación si tu equipo no quiere compartirlo.

## Opciones adicionales

Copilot CLI ofrece comandos opcionales para tareas mayores:

- `/fleet` divide subtareas independientes entre subagentes.
- `/worktree` crea un worktree aislado.
- `/delegate` envía una tarea al agente de GitHub Copilot en la nube.

Estos comandos pueden crear trabajo adicional o remoto. Utilízalos solo con una tarea claramente delimitada y revisa el resultado mediante el flujo normal.

## Resumen y siguientes pasos

Has utilizado comandos de barra para configurar Copilot CLI, compartir sesiones y gestionar el contexto. Continúa con [la revisión de lo aprendido][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
