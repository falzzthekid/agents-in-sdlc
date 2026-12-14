---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es esencial al trabajar con IA generativa. Cuando una tarea debe realizarse de una forma concreta, el contexto debe estar accesible para Copilot. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación.

En este ejercicio:

- explorarás cómo llegan a Copilot las instrucciones específicas del proyecto;
- añadirás una nueva norma general para el repositorio en `.github/copilot-instructions.md`.

## Archivos de instrucciones

Tailspin Toys utiliza estándares de desarrollo que deben aplicarse de forma coherente. Entre ellos se incluyen pruebas unitarias para la capa de datos, una interfaz moderna en modo oscuro, comentarios TSDoc en el código y bloques de comentarios que describan cada archivo.

Existen dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md` proporciona contexto global a cada solicitud relacionada con el repositorio.
- Los archivos `.github/instructions/*.instructions.md` proporcionan instrucciones específicas por lenguaje, tipo de archivo o tarea.

> [!NOTE]
> Copilot Chat, Copilot CLI y el agente de GitHub Copilot en la nube utilizan las instrucciones del repositorio y los archivos con el campo `applyTo` al generar código.

## Añade una nueva norma del repositorio

1. Abre `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**.
3. Añade las siguientes líneas justo debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

## Confirma y combina la actualización

Crea una rama, confirma los cambios, envíalos y abre una solicitud de incorporación de cambios hacia `main`. Combina la solicitud para que el agente en la nube pueda leer las nuevas instrucciones al trabajar en futuras incidencias.

```bash
git checkout -b custom-instructions-cloud
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

## Resumen y siguientes pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido una norma nueva a nivel de repositorio. La utilizarás en las siguientes solicitudes de incorporación de cambios generadas por el agente en la nube.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
