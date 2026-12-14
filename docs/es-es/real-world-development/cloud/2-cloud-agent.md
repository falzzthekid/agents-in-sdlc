---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Instrucciones personalizadas][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

En este ejercicio, asignarás una incidencia de GitHub al agente de GitHub Copilot en la nube y supervisarás el trabajo que realiza de forma asincrónica.

## Asigna una incidencia

1. Abre el repositorio creado desde la plantilla y selecciona **Issues**.
2. Elige una incidencia preparada para el taller.
3. En la página de la incidencia, asigna el trabajo a **Copilot**.

El agente puede tardar varios minutos en analizar el repositorio, prepararse en una sesión aislada y abrir una solicitud de incorporación de cambios.

> [!NOTE]
> El agente utiliza las instrucciones que existen en la rama de destino de la incidencia. Por eso las instrucciones añadidas en el ejercicio anterior deben estar combinadas en `main`.

## Supervisa la sesión

Abre el panel de agentes y observa las tareas en curso. Puedes comprobar el razonamiento resumido, el progreso y los cambios a medida que avanza la sesión.

Si el trabajo no coincide con el resultado esperado, añade comentarios o solicitudes de modificación a la sesión antes de que termine. Cuando se abra la solicitud de incorporación de cambios, revisa su diff y ejecuta las comprobaciones necesarias.

## Resumen

Has asignado una incidencia a un agente asincrónico y has aprendido a supervisar su progreso y revisar el resultado.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
