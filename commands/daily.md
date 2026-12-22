---
name: daily
description: Plan de trabajo del día (Azure, PRs, sesiones, modelos y agentbus)
category: [planificacion]
needs: [plan-diario]
---

Organiza el **plan de trabajo de hoy** siguiendo la skill `plan-diario`.

Reúne work items de Azure DevOps asignados a la persona (todos los proyectos,
no cerrados), PRs de GitHub abiertos y los que piden revisión, y el estado git
de los repos que toquen. Calcula el techo de sesiones (2–5) según hardware y
clientes agentbus ya abiertos. Propón worktrees **hermanos**, cliente, modelo y
esfuerzo por sesión, y el grafo de handoffs.

Lee `skills/plan-diario/references/modelos.md`. No implementes. Escribe el
artefacto en el chat y en `~/.agentbus/daily-YYYY-MM-DD.md`. Si esta terminal
no es buena orquesta, dilo.
