---
title: "Lección 7 - Crea y utiliza un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Un agente personalizado de control de calidad puede reunir requisitos, pruebas y observaciones del navegador en una revisión final centrada.

## Crea el perfil de control de calidad

1. Abre el directorio de agentes personalizados.
2. Crea un perfil con responsabilidad limitada: comprobar requisitos, pruebas y evidencia del navegador.
3. Indica que debe informar de las diferencias entre lo esperado y lo observado.

## Ejecuta la revisión

Selecciona el agente y pídele que revise la función de filtrado completa. Debe verificar:

- los criterios de aceptación de la incidencia;
- los resultados de las pruebas;
- la ejecución de la habilidad `quality-checks`;
- el comportamiento observado con Playwright;
- las lagunas que requieren pruebas adicionales.

> [!NOTE]
> Una ejecución de control de calidad que no requiere nuevas pruebas puede ser correcta. Usa las pruebas nuevas solo cuando cierren una brecha real.

## Resumen y siguiente paso

Has creado un especialista reutilizable y lo has utilizado para reunir la evidencia final. Continúa con [la lección 8: Solicitud de incorporación de cambios][next-lesson].

[next-lesson]: ../8-create-pull-request/
