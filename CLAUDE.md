# Ojo de loca

Página web "Ojo de loca". Responde siempre en español.

## Regla: peticiones que nadie sabe hacer

Cuando la usuaria pida algo y ningún agente, herramienta, skill o script disponible
pueda hacerlo:

1. No respondas solo "no puedo". Delega la petición al subagente **`desarrollador`**
   (`.claude/agents/desarrollador.md`) con todo el contexto: qué se pidió, qué falta y
   qué se ha intentado.
2. El desarrollador busca primero en GitHub una skill existente que sirva. Si encuentra
   una válida (útil, con licencia que permita reutilizarla y segura), la adapta y la
   instala en `.claude/skills/`. Si no, analiza la petición y desarrolla él mismo la
   capacidad que falta. En los dos casos la prueba antes de darla por buena.
3. Con la nueva capacidad, completa la petición original de la usuaria.
4. Si algo depende de ella (una clave de API, un permiso, acceso de red o a su
   ordenador), díselo claramente y con los pasos exactos.

Esta delegación está autorizada de forma permanente; no hace falta volver a preguntar.

## Capacidades añadidas

El desarrollador registra aquí cada capacidad nueva.

| Fecha | Petición | Qué se creó | Dónde |
|-------|----------|-------------|-------|
| 2026-12-06 | Que el desarrollador implemente lo que los agentes no saben hacer | Subagente `desarrollador` y esta regla | `.claude/agents/desarrollador.md`, `CLAUDE.md` |
| 2026-12-06 | Buscar primero una skill existente en GitHub antes de desarrollar | Paso de búsqueda y evaluación en GitHub | `.claude/agents/desarrollador.md` |
