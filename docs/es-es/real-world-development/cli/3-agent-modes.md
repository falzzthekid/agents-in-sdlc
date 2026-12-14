---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza el modo Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

En esta lección utilizarás varios modos de agente para pasar de una incidencia a una implementación revisable.

## Modos de agente

- **Plan** ayuda a acordar el enfoque antes de modificar archivos.
- **Autopilot** permite que Copilot avance por pasos claros con menos intervención.
- **Interactive** mantiene el control en los puntos importantes y facilita revisar el progreso.

## Planifica la función

1. Abre la incidencia de filtrado.
2. Pide a Copilot que prepare un plan sin modificar todavía el repositorio.
3. Revisa los archivos afectados, las pruebas necesarias y los riesgos.
4. Pide las correcciones que considere el plan.

> [!NOTE]
> Un plan concreto debe indicar qué cambiará, cómo se verificará y dónde se añadirán las pruebas.

## Construye con Autopilot

Cuando el plan esté aprobado, cambia a Autopilot y pide a Copilot que implemente el filtrado dentro del alcance acordado. Supervisa el progreso y detén el agente si se aleja del objetivo.

## Revisa en el modo Interactivo

Vuelve al modo Interactivo y revisa el diff. Comprueba la interfaz, la capa de datos y las pruebas. Solicita correcciones cuando el resultado no coincida con la incidencia.

## Resumen y siguiente paso

Has utilizado el modo Plan para acordar el enfoque, Autopilot para implementar y el modo Interactivo para revisar. Continúa con [la lección 4: Instrucciones personalizadas][next-lesson].

[next-lesson]: ../4-custom-instructions/
