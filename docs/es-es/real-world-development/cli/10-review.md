---
title: "Lección 10 - Resumen y siguientes pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI durante un flujo de trabajo continuo con Tailspin Toys. En el taller:

- preparaste un codespace, instalaste Copilot CLI y encontraste una incidencia de filtrado;
- añadiste puntuaciones con estrellas y combinaste tu primera solicitud de incorporación de cambios;
- planificaste el filtrado, lo implementaste en Autopilot y lo revisaste en el modo Interactivo;
- añadiste instrucciones personalizadas y una habilidad de comprobación de calidad;
- configuraste Playwright MCP y exploraste la función en un navegador;
- creaste un agente de control de calidad y revisaste los requisitos, las pruebas y las evidencias;
- utilizaste Agent Merge para entregar el cambio;
- exploraste comandos de barra para contexto, modelos, exportación y delegación opcional.

## Lo que has entregado

El taller tiene dos hitos mediante solicitudes de incorporación de cambios:

1. **Puntuaciones con estrellas:** muestra las puntuaciones existentes y el estado sin valorar en las tarjetas de juegos.
2. **Filtrado y control de calidad:** implementa el filtrado, aplica las instrucciones, personaliza el informe de calidad y añade las pruebas necesarias.

## Tipos de verificación

Comprobaste el código mediante pruebas automatizadas, revisión del navegador y exploración con Playwright MCP. Las instrucciones y las habilidades hacen repetibles las comprobaciones; un agente de control de calidad puede reunir los requisitos, las pruebas y las evidencias antes de autorizar una combinación.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. Reutiliza las personalizaciones entre conversaciones y ajústalas a las necesidades del equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especialistas y MCP conecta herramientas externas.

Selecciona el modo y el modelo adecuados. Usa Plan para acordar el enfoque, el modo Interactivo para mantenerte en el bucle y Autopilot para tareas bien delimitadas.

## Más por explorar

- `/review` para solicitar una revisión del código.
- `/rubber-duck` para conversar sobre un problema.
- `/fleet` para ejecutar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea.
- `/delegate` para enviar trabajo al agente de GitHub Copilot en la nube.

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personaliza Copilot CLI][customize-cli]
- [Gestiona solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
