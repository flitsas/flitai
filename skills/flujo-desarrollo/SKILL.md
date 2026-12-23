---
name: flujo-desarrollo
description: Flujo del equipo para llevar una épica de Azure DevOps a producción. Activar el work item, planificar con análisis y maqueta, implementar, PR a develop, evidencias y Resolved, promoción a QA (staging) y a producción (release). Úsala al arrancar una épica o funcionalidad para saber qué fase sigue, qué agente interviene y qué falta para cerrar.
category: [planificacion, desarrollo]
next: [michael, anna]
---

# Flujo de desarrollo del equipo

Un desarrollo nace como **épica (o work item) en Azure DevOps** asignada a una
persona, viaja por tres ramas — `develop` → `staging` → `release` — y termina
en producción. Esta es la ruta completa; si una fase no aporta a un cambio
pequeño, se salta, pero las evidencias y los estados de Azure no se negocian.

Los agentes que se nombran aquí son los habituales, no un requisito: cada
persona elige los suyos (`agentbus library list` muestra cuáles están activos).
Trabaja con los que haya. Si una fase necesita un rol que no está, dilo y
ofrece activarlo (`agentbus library add <nombre>`) o que lo cubra el agente
principal; no actives a nadie sin preguntar.

## 0. Inicio — activar el trabajo en Azure

- Si arrancas el **día** con varios ítems (épicas, bugs, PRs), primero
  `plan-diario` (`/daily`): **turno 1** muestra el estado (inventario,
  sesiones); **turno 2**, cuando la persona ya lo vio, cierra foco y el
  plan de **cómo** se ejecuta. Esta skill cubre **una** funcionalidad
  hasta producción, no el daily.
- Al empezar a trabajar **ese** work item, **actívalo**: `az-estado <id> Active`.
- Lee el requerimiento completo (descripción, criterios de aceptación,
  adjuntos). Si falta información para estimar o diseñar, se pide antes de
  planificar, no durante el desarrollo.

## 1. Planificación — antes de escribir código

Agentes: `michael` dirige, `anna` escribe el plan.

1. **Análisis riguroso del requerimiento**: qué se pide de verdad, qué criterios
   de aceptación hay que cubrir (todos), qué supuestos hay que validar.
2. **Análisis de riesgos**: qué puede romperse, qué dependencias hay, qué datos
   o permisos hacen falta.
3. **Diseño previo con artefacto**: si hay una pantalla nueva o un rediseño
   sustancial, `adiris` activa `diseno-interfaces` y produce un artefacto visual
   que la persona aprueba antes de implementar. Si hace falta el sistema de
   marca y `art` está activo, Adiris lo consume; no abras un rebrand ni
   encargues un cartel (`jason`) dentro de esta épica salvo que el work item
   lo pida. En Claude usa Claude Design.
   En Codex, Cursor u otro cliente, ofrece una sola vez continuar en una sesión
   Claude o crear una maqueta HTML local con Playwright. Si elige Claude, usa
   agentbus para pasar el contexto si está disponible; de lo contrario entrega
   un handoff listo para copiar y espera el cambio de sesión. Si elige local,
   el HTML se mantiene aislado del código de producción. Para cambios menores,
   basta una especificación breve. Si hay datos, `albert` propone el modelo.
4. **Reunir a los agentes y ponerse de acuerdo**: el `michael` contrasta el
   plan con los agentes que implementarán (frontend/backend/base-de-datos) y
   cierra una única versión: contratos de API, tareas, orden y responsables.
5. El plan queda con: criterios de aceptación cubiertos, tareas con
   dependencias y rol, riesgos y qué queda fuera de alcance.

**No se implementa sin plan aprobado por la persona.**

## 2. Implementación

Agentes: `danny`, `jiwoon`, `albert` (según toque).

- Rama de trabajo desde `develop`: `git-rama feature/<descripcion> develop`.
- Cada agente implementa su parte respetando los contratos acordados.
- Tests de la funcionalidad incluidos; la suite del proyecto sigue verde.

## 3. Revisión y PR a develop

1. `adriana` revisa el diff (y `william` si toca auth, datos sensibles o
   entrada externa). Las correcciones vuelven a quien desarrolló.
2. PR de la rama a **`develop`** en GitHub: `gh-pr "<título>"`, enlazando el
   work item (AB#<id>) y con cómo probarlo.
3. Merge solo con pipeline verde y revisión sin bloqueantes.

## 4. Post-merge — evidencias y Resolved

1. Se prueba el ambiente de desarrollo (lo que despliega `develop`).
2. Se **adjuntan las evidencias al work item** en Azure: capturas, salidas de
   pruebas, enlaces al build. `max` ayuda a generarlas y organizarlas.
3. Con las evidencias puestas: `az-estado <id> Resolved`.

## 5. Promoción a QA — rama staging

- Con las evidencias listas se da paso a QA: merge de `develop` a **`staging`**
  (despliega el ambiente de QA).
- **La persona de QA prueba en el ambiente QA.** El agente `max` la apoya:
  casos de prueba, datos, reproducción de hallazgos, regresión automatizada.
- Los hallazgos de QA vuelven al paso 2 (nueva rama desde `develop`).

## 6. Certificación y producción — rama release

- Con las pruebas de QA exitosas, se **certifica** el pase: merge de `staging`
  a **`release`** (producción).
- `tarhos` confirma despliegue y verifica en producción.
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
- [ ] Plan aprobado, con riesgos y maqueta/artefacto aprobado para UI sustancial.
- [ ] La UI implementada se revisó visualmente contra el artefacto en tamaños
      relevantes, o se documentó que el navegador no estaba disponible.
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
