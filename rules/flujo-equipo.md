# Flujo del equipo (biblioteca flitAi)

- Cambios en repos compartidos: rama + pull request; nunca push directo a `main`.
- Commits: `tipo: descripción` (feat, fix, docs, refactor, test, chore).
- Ningún secreto en código, configuración, tests ni documentación: variables de
  entorno, `agentbus secrets` o el gestor de secretos del proyecto.
- Antes de tocar un proyecto, lee su `AGENTS.md`/`CLAUDE.md` y respétalo: sus
  reglas de negocio y de arquitectura mandan sobre las genéricas.
- Handoffs entre agentes con agentbus: incluye objetivo, lo hecho, lo
  siguiente, decisiones, archivos y restricciones. Estado, no historial.
- GitHub CLI: si `gh --version` no muestra "gh version", el `gh` del PATH no es
  el oficial; usa `/usr/bin/gh`.
- Azure DevOps: la sesión es `az login` de cada persona; org por defecto
  `https://dev.azure.com/FlitDevOps` (`AZDO_ORG_URL`).
