---
title: "Lección 4 - Orienta a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade una norma de documentación y aplícala al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Las instrucciones personalizadas proporcionan a Copilot las normas y el contexto que debe aplicar en todo el repositorio.

## Explora las instrucciones existentes

1. Abre `.github/copilot-instructions.md`.
2. Revisa la pila tecnológica, la estructura del repositorio y las normas de programación.
3. Abre los archivos de `.github/instructions` y observa los ámbitos definidos con `applyTo`.

> [!TIP]
> Las instrucciones globales deben centrarse en normas que afecten a todo el proyecto. Las instrucciones con ámbito específico convienen a lenguajes, tipos de archivo o tareas concretas.

## Añade una norma de documentación

Pide a Copilot que añada una norma clara de documentación al archivo de instrucciones del repositorio. Por ejemplo:

```markdown
- Toda función exportada debe tener un comentario TSDoc que describa su propósito, parámetros y valor de retorno.
```

Confirma el cambio y revisa el diff antes de continuar.

## Aplica las instrucciones al filtrado

Pide a Copilot que revise el cambio de filtrado y aplique la nueva norma a las funciones afectadas. No borres ni rehagas cambios válidos; solicita únicamente las mejoras necesarias.

## Resumen y siguiente paso

Has añadido contexto duradero a Copilot y lo has aplicado al código existente. Continúa con [la lección 5: Habilidad quality-checks][next-lesson].

[next-lesson]: ../5-agent-skills/
