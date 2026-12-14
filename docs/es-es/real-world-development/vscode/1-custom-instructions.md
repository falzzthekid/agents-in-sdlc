---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las instrucciones personalizadas permiten proporcionar a Copilot el contexto y las normas específicas del proyecto.

## Explora las instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa la descripción del proyecto y las normas de programación.
3. Abre `.github/instructions` y observa los archivos específicos por tecnología y tarea.
4. Comprueba el campo `applyTo` de los archivos de ámbito para saber qué archivos afectan.

> [!NOTE]
> Las instrucciones del repositorio ofrecen contexto general. Los archivos `*.instructions.md` añaden normas específicas para lenguajes, componentes o tipos de pruebas.

## Añade una norma

Localiza la sección **Code formatting requirements** y añade una norma que requiera comentarios TSDoc en las funciones exportadas y un bloque de comentarios al principio de cada archivo.

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda el archivo y revisa el diff.

## Siguiente paso

Continúa con [el ejercicio 2: Modo agente][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
