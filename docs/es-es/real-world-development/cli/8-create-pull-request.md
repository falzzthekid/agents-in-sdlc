---
title: "Lección 8 - Crea y combina la solicitud de incorporación de cambios de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas antes de crear una solicitud de incorporación de cambios y utilizar Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

En esta lección reunirás el trabajo realizado y lo entregarás mediante una sola solicitud de incorporación de cambios.

## Revisa el conjunto completo

Revisa el diff y confirma que incluye únicamente los cambios relacionados con el filtrado, las instrucciones, la habilidad de calidad, el perfil de control de calidad y las pruebas necesarias.

Comprueba:

- los requisitos de la incidencia;
- el comportamiento de la interfaz;
- las pruebas automatizadas;
- las modificaciones de instrucciones;
- los resultados de Playwright;
- la revisión del agente de control de calidad.

> [!WARNING]
> No combines ni autorices Agent Merge hasta haber comprobado el diff y las comprobaciones necesarias.

## Crea la solicitud de incorporación de cambios

Pide a Copilot que cree la solicitud de incorporación de cambios con un título claro y una descripción que incluya el alcance, las comprobaciones realizadas y las decisiones pendientes.

Espera a que finalicen las comprobaciones automatizadas. Si aparece una diferencia, solicita las correcciones y revisa el diff actualizado.

## Utiliza Agent Merge

Solo después de completar la revisión, autoriza Agent Merge para la rama de la función. Confirma que se combina en la rama correcta y que el cambio esperado llega al repositorio.

## Resumen y siguiente paso

Has creado y entregado el cambio de filtrado con evidencia suficiente. Continúa con [la lección 9: Comandos de barra][next-lesson].

[next-lesson]: ../9-cli-power-tools/
