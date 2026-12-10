---
name: flujo-desarrollo
description: Flujo completo del equipo para llevar una funcionalidad de la idea a producción usando los agentes de la biblioteca (orquestador, planificador, diseño, desarrollo, revisión, QA, documentación, entrega). Úsala al arrancar una funcionalidad para saber qué fases sigue, qué agente interviene en cada una y cuándo se considera terminada.
---

# Flujo de desarrollo del equipo

Cómo viaja una funcionalidad de la idea a producción. No todas las fases
aplican a todo: un fix de una línea no necesita diseño de UI. El criterio es:
**si una fase no aporta, se salta; si aporta, no se negocia.**

## Fases y agentes

| Fase | Agente | Salida |
|---|---|---|
| 1. Dirección | `orquestador` | Estrategia: qué se construye y quién interviene |
| 2. Planificación | `planificador` | Plan con tareas, dependencias y criterios de aceptación |
| 3. Diseño | `disenador-ui`, `base-de-datos` | Especificación de UI y/o modelo de datos |
| 4. Desarrollo | `frontend`, `backend` | Código + tests de la funcionalidad |
| 5. Revisión | `revisor`, `seguridad` | Hallazgos corregidos; PR aprobado |
| 6. Calidad | `qa` | Tests del flujo completo; bugs con test que los reproduce |
| 7. Documentación | `documentador` | Docs y changelog actualizados |
| 8. Entrega | `devops` | Pipeline verde, release publicada |

El `orquestador` coordina el conjunto. Las correcciones de las fases 5-6
vuelven siempre al agente que desarrolló: nadie se corrige a sí mismo.

## Mecánica

1. **Rama por trabajo**: `git-rama feature/<descripcion>` (o `fix/`, `chore/`).
   Nunca se trabaja sobre `main`.
2. **Commits**: `tipo: descripción` — `feat`, `fix`, `docs`, `refactor`,
   `test`, `chore`.
3. **Pull request** al terminar la fase 4, con:
   - Qué hace y por qué.
   - Work item enlazado: `AB#<id>` (Azure DevOps) si existe.
   - Cómo probarlo.
   GitHub: `gh-pr "<título>"`. Azure DevOps: `az-pr "<título>"`.
4. **Merge solo con**: pipeline verde, `revisor` sin bloqueantes, y `seguridad`
   sin críticos si el cambio toca auth, datos sensibles o entrada externa.
5. **Tras el merge**: `documentador` cierra docs y changelog; `devops`
   confirma que el despliegue quedó bien.

## Definición de hecho (DoD)

Una funcionalidad está terminada cuando:

- [ ] Cumple los criterios de aceptación del plan.
- [ ] Tests nuevos pasan y la suite completa sigue verde.
- [ ] Revisión aprobada sin bloqueantes ni críticos de seguridad.
- [ ] Documentación y changelog actualizados si el cambio se nota fuera.
- [ ] Mergeado con pipeline verde y despliegue confirmado.

## Handoffs entre agentes

Cuando el trabajo salte de un agente a otro con agentbus (`bus_handoff`),
pasa: objetivo, lo ya hecho, lo siguiente, decisiones que no se revierten,
archivos relevantes y restricciones. Estado, no historial de conversación.
