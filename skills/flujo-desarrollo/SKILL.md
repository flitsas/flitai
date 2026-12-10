---
name: flujo-desarrollo
description: Flujo del equipo para llevar una épica de Azure DevOps a producción. Activar el work item, planificar con análisis y maqueta, implementar, PR a develop, evidencias y Resolved, promoción a QA (staging) y a producción (release). Úsala al arrancar una épica o funcionalidad para saber qué fase sigue, qué agente interviene y qué falta para cerrar.
---

# Flujo de desarrollo del equipo

Un desarrollo nace como **épica (o work item) en Azure DevOps** asignada a una
persona, viaja por tres ramas — `develop` → `staging` → `release` — y termina
en producción. Esta es la ruta completa; si una fase no aporta a un cambio
pequeño, se salta, pero las evidencias y los estados de Azure no se negocian.

## 0. Inicio — activar el trabajo en Azure

- Al empezar a trabajar, **activa el work item**: `az-estado <id> Active`.
- Lee el requerimiento completo (descripción, criterios de aceptación,
  adjuntos). Si falta información para estimar o diseñar, se pide antes de
  planificar, no durante el desarrollo.

## 1. Planificación — antes de escribir código

Agentes: `orquestador` dirige, `planificador` escribe el plan.

1. **Análisis riguroso del requerimiento**: qué se pide de verdad, qué criterios
   de aceptación hay que cubrir (todos), qué supuestos hay que validar.
2. **Análisis de riesgos**: qué puede romperse, qué dependencias hay, qué datos
   o permisos hacen falta.
3. **Diseño previo con artefacto**: si hay UI, `disenador-ui` produce primero
   una **maqueta o artefacto visual** (wireframe, HTML estático) que se valida
   antes de implementar. Si hay datos, `base-de-datos` propone el modelo.
4. **Reunir a los agentes y ponerse de acuerdo**: el `orquestador` contrasta el
   plan con los agentes que implementarán (frontend/backend/base-de-datos) y
   cierra una única versión: contratos de API, tareas, orden y responsables.
5. El plan queda con: criterios de aceptación cubiertos, tareas con
   dependencias y rol, riesgos y qué queda fuera de alcance.

**No se implementa sin plan aprobado por la persona.**

## 2. Implementación

Agentes: `backend`, `frontend`, `base-de-datos` (según toque).

- Rama de trabajo desde `develop`: `git-rama feature/<descripcion> develop`.
- Cada agente implementa su parte respetando los contratos acordados.
- Tests de la funcionalidad incluidos; la suite del proyecto sigue verde.

## 3. Revisión y PR a develop

1. `revisor` revisa el diff (y `seguridad` si toca auth, datos sensibles o
   entrada externa). Las correcciones vuelven a quien desarrolló.
2. PR de la rama a **`develop`** en GitHub: `gh-pr "<título>"`, enlazando el
   work item (AB#<id>) y con cómo probarlo.
3. Merge solo con pipeline verde y revisión sin bloqueantes.

## 4. Post-merge — evidencias y Resolved

1. Se prueba el ambiente de desarrollo (lo que despliega `develop`).
2. Se **adjuntan las evidencias al work item** en Azure: capturas, salidas de
   pruebas, enlaces al build. `qa` ayuda a generarlas y organizarlas.
3. Con las evidencias puestas: `az-estado <id> Resolved`.

## 5. Promoción a QA — rama staging

- Con las evidencias listas se da paso a QA: merge de `develop` a **`staging`**
  (despliega el ambiente de QA).
- **La persona de QA prueba en el ambiente QA.** El agente `qa` la apoya:
  casos de prueba, datos, reproducción de hallazgos, regresión automatizada.
- Los hallazgos de QA vuelven al paso 2 (nueva rama desde `develop`).

## 6. Certificación y producción — rama release

- Con las pruebas de QA exitosas, se **certifica** el pase: merge de `staging`
  a **`release`** (producción).
- `devops` confirma despliegue y verifica en producción.
- Con el pase a producción, **el desarrollo finaliza** y el work item se
  cierra en Azure.

## Resumen de ramas y ambientes

| Rama | Ambiente | Quién valida |
|---|---|---|
| `develop` | Desarrollo | El equipo (evidencias → Resolved) |
| `staging` | QA | La persona de QA (certifica) |
| `release` | Producción | Cierre del desarrollo |

## Definición de hecho (DoD)

- [ ] Criterios de aceptación de la épica cubiertos.
- [ ] Plan aprobado, con riesgos y maqueta/artefacto si había diseño.
- [ ] Tests nuevos verdes y suite completa pasando.
- [ ] PR a `develop` mergeado con revisión sin bloqueantes.
- [ ] Evidencias adjuntas en Azure y work item en Resolved.
- [ ] QA certificado en `staging`.
- [ ] Desplegado en producción desde `release` y work item cerrado.

## Herramientas

- Azure DevOps: `az-item` (crear items), `az-estado` (cambiar estado),
  `az-build` (pipelines). Sesión `az login` de cada persona; org
  `https://dev.azure.com/FlitDevOps` (`AZDO_ORG_URL`).
- GitHub: `gh-pr` (PR). Ramas: `git-rama`, limpieza: `git-limpia-ramas`.
- Handoffs entre agentes con agentbus (`bus_handoff`): objetivo, hecho,
  siguiente, decisiones, archivos y restricciones. Estado, no historial.
