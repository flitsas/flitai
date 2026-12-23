---
name: daily
description: Plan de trabajo del día (Azure, PRs, sesiones, modelos y agentbus)
category: [planificacion]
needs: [plan-diario]
---

Organiza el **plan de trabajo de hoy** siguiendo la skill `plan-diario`.

Consulta Azure y GitHub **antes** de leer `~/.agentbus/daily-*.md`. Incluye
New, QA/Resolved y bloqueados (secretos, espera); prioriza lo abierto, no los
saques de alcance. Si el cwd es un repo de producto, priorízalo en el foco y
reescribe el archivo del día.

Calcula el techo 2–5 y propone sesiones. Detecta qué clientes tiene la persona
y **solo ofrece modelos de esos proveedores**. Hasta tres opciones (mejor →
equilibrada → económica); sugiere la equilibrada.

**Turno 1 — estado, no decisiones.** Pega el artefacto **completo** en el
chat (inventario, hardware, PRs, foco propuesto, cola, sesiones). El archivo
`daily-*.md` no sustituye ese mensaje. **Prohibido** en este turno:
`AskQuestion`, `SwitchMode`, “¿con qué vamos a trabajar?”, confirmar modelo
o arrancar el plan de ejecución. Cierra con una línea: que lea el estado y,
cuando quiera, cierre foco.

**Turno 2 — solo después** de que la persona haya visto el estado: pregunta
foco, modelo, y si el plan sigue aquí u otra sesión. En Cursor/Grok, modo
plan **entonces**, no antes. **No implementes. No crees worktrees.**
