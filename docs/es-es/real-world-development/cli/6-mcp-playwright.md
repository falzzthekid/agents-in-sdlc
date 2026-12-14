---
title: "Lección 6 - Valida la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y utilízalo para explorar la función de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Playwright MCP permite a Copilot controlar un navegador y observar el comportamiento real de una aplicación.

## Configura Playwright MCP

1. Comprueba el estado de los servidores MCP disponibles con `/mcp`.
2. Si Playwright no está configurado, sigue las instrucciones del proyecto para añadir el servidor.
3. Reinicia Copilot CLI si necesitas cargar la nueva configuración.

## Explora el filtrado

Pide a Copilot que abra la aplicación en el navegador y pruebe varios filtros. Indica qué casos deben comprobarse:

- el estado inicial;
- una categoría con resultados;
- una categoría sin resultados;
- el restablecimiento de los filtros;
- el comportamiento de teclado y accesibilidad.

> [!IMPORTANT]
> No relies solo en una captura o en el resumen del agente. Revisa la página real y conserva las evidencias útiles para la solicitud de incorporación de cambios.

## Resumen y siguiente paso

Has conectado Copilot con Playwright y utilizado el navegador como fuente de comprobación. Continúa con [la lección 7: Agente de control de calidad][next-lesson].

[next-lesson]: ../7-qa-agent/
