---
title: "Lección 2 - Añade puntuaciones con estrellas: una victoria rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

En esta lección realizarás tu primer cambio pequeño con Copilot CLI: mostrar la puntuación existente con estrellas y dejar claro el estado sin valorar en las tarjetas de juegos.

## Revisa la incidencia

1. Vuelve a tu codespace y abre Copilot CLI.
2. Pide al agente que localice la incidencia correspondiente a las puntuaciones y explique el cambio esperado.
3. Confirma qué archivos representan las tarjetas de juegos y cómo se muestra el estado sin valorar.

> [!NOTE]
> Describe tanto el resultado como las comprobaciones necesarias. Por ejemplo: «Añade la valoración existente a cada tarjeta y muestra un estado sin valorar cuando no haya puntuación».

## Implementa el cambio

Pide a Copilot que prepare el cambio en una rama nueva y que siga los estándares del proyecto. Revisa el diff antes de permitir que el agente ejecute más acciones.

## Verifica en el navegador

1. Ejecuta la aplicación con las instrucciones del proyecto.
2. Abre el puerto reenviado en el navegador.
3. Comprueba las tarjetas con puntuación y las que no la tienen.

## Crea y combina la solicitud de incorporación de cambios

Revisa las pruebas, el diff y el funcionamiento visible. Después, pide a Copilot que cree una solicitud de incorporación de cambios. Espera las comprobaciones necesarias y combínala solo después de haber completado la revisión.

## Resumen y siguiente paso

Has realizado tu primer cambio pequeño con Copilot CLI, lo has comprobado en el navegador y lo has entregado mediante una solicitud de incorporación de cambios. Continúa con [la lección 3: Modos de agente][next-lesson].

[next-lesson]: ../3-agent-modes/
