# Flujo del equipo (biblioteca flitAi)

- El trabajo nace como work item en Azure DevOps: se **activa** al empezar
  (`az-estado <id> Active`) y se marca **Resolved** con evidencias adjuntas
  tras probar el ambiente de desarrollo.
- Ramas y ambientes: `develop` (desarrollo, PRs de trabajo) → `staging` (QA,
  certifica la persona de QA) → `release` (producción). Ramas de trabajo
  `feature/...` desde `develop` y PR de vuelta a `develop`.
- Nunca push directo a `develop`, `staging` ni `release`: siempre pull request.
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
