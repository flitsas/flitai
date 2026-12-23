---
name: plan-diario
description: Organiza el plan de trabajo del día (daily) a partir de work items de Azure asignados a la persona, PRs abiertos y PRs que piden revisión. Calcula sesiones (2–5), modelos y agentbus. Primero muestra el estado completo; las preguntas de foco/modelo van en un turno después. Úsala al arrancar el día o con /daily. No sustituye el flujo a producción.
category: [planificacion]
needs: [flujo-desarrollo]
next: [michael, anna]
---

# Plan de trabajo del día

Empaqueta **hoy**, no una épica. Anna sigue siendo el plan de una funcionalidad;
`flujo-desarrollo` sigue siendo Azure → develop → staging → release.

Cualquier terminal puede lanzarlo. Si esta sesión no conviene como orquesta
(cwd de un solo repo de producto, modelo caro ya implementando), dilo y pide
otra; **no** descalifiques Claude por ser Claude.

No implementes código de producto. No pongas work items en Active al listarlos:
Active es al **empezar** esa tarea.

Cada `/daily` **vuelve a consultar** Azure y GitHub. El archivo del día es
memoria de handoffs, no el inventario. Si el cwd es un repo distinto al foco
anterior, reordena el foco a ese repo; el inventario sigue siendo de todos los
proyectos.

## Dos turnos (hard-stop)

`/daily` es **primero ver, después decidir**. No mezclarlos.

| Turno | Qué hace | Qué no hace |
|---|---|---|
| **1 — estado** | Consulta Azure, GitHub y hardware. Escribe `daily-YYYY-MM-DD.md`. **Pega el artefacto completo en el chat** (inventario, techo, foco propuesto, cola, sesiones y modelos). Cierra con una sola línea: que la persona lea y, cuando quiera, cierre foco. | `AskQuestion`, `SwitchMode`, “¿con qué vamos a trabajar?”, confirmar modelo, arrancar plan de ejecución, crear worktrees |
| **2 — decisiones** | Solo **después** de que la persona haya visto el estado (siguiente mensaje, “ok”, “sigue”, “foco X”). Entonces pregunta foco, modelo y si el plan sigue aquí u otra sesión. | Inventario otra vez; implementar; Active; worktrees |

El archivo en `~/.agentbus/` **no sustituye** el mensaje: si el estado no está
en el chat, el daily falló. Un formulario de preguntas **antes** o **en lugar**
del artefacto también es fallo.

## 1. Contexto de sesiones y techo de hardware

1. `bus_whoami` y `bus_list_agents` (quién está, cwd, idle/busy).
2. Techo de sesiones, entre **2 y 5**:

   | Hardware | Techo |
   |---|---|
   | RAM &lt; 16 GB o ≤ 4 núcleos | 2 |
   | 16–32 GB y 6–8 núcleos | 3–4 |
   | ≥ 32 GB y ≥ 8 núcleos | 5 |

   Linux: `nproc` y `MemTotal` en `/proc/meminfo`. macOS: `sysctl -n hw.ncpu hw.memsize`.
3. Cuenta clientes agentbus ya vivos. **Reutiliza** idle antes de pedir
   terminales nuevas. No pidas más que el techo.
4. Mínimo **2**: orquesta + una de ejecución. Si el trabajo es uno solo y
   secuencial, 2 basta.

**Orquesta:** una sesión que no implementa. Preferible cwd amplio (home) e idle.
Si esta es Claude en un repo de producto, puede **ejecutar**; propone otra
(p. ej. Cursor idle en home) como orquesta. El catálogo sugiere Cursor para
orquestar (modelo medio, no quemar Opus). Eso no impide que Claude orqueste
si es la que está libre en el lugar adecuado.

## 2. Inventario (Azure, GitHub, git)

Haz esto **antes** de leer `daily-*.md`.

Org Azure: `https://dev.azure.com/FlitDevOps` (`AZDO_ORG_URL`).

**Work items asignados a la persona** (`@Me`), **todos los proyectos**,
excepto Closed y Removed. Incluye **New**, **Active**, **Resolved**, tags QA,
DeployDEV/QA/PDN y ítems bloqueados (secretos, login, espera de otra persona).

Orden al mostrar (prioridad, no exclusión):

1. **En curso** — Active, DeployDEV, trabajo a medias, PRs abiertos.
2. **En QA / certificación** — Resolved con tag QA, DeployQA, espera de QA o
   pase a staging/release. Siguen en el plan (seguimiento, evidencias, aviso).
3. **Bloqueados** — secretos, credenciales, login, decisión de la persona.
   Siguen en el plan: el slice de hoy puede ser desbloquear o preparar, no
   “fuera de alcance”.
4. **New** — sin empezar. Candidatos de hoy, **después** de lo abierto.
   Nunca los trates como fuera de alcance solo por estar New.

**PRs GitHub:** abiertos de la persona y los que le piden review. Localiza el
`gh` oficial (`gh --version` debe decir `gh version`; si no, `/usr/bin/gh`):

```bash
gh search prs --author=@me --state=open --limit 50
gh search prs --review-requested=@me --state=open --limit 50
```

Azure Repos solo si ese proyecto no usa GitHub.

Cada ítem se ata al **repo de código** (uno, a veces dos). El **cwd de esta
sesión**, si es un clon de producto, **prioriza** esos ítems en el foco; no
borres el resto del inventario.

**Git:** `git fetch` en el clon **principal** de los repos del foco propuesto.
No actualices a ciegas un worktree sucio. Avisa si hay cambios locales.

Worktrees **hermanos** (`<padre>/<repo>-<slug>`), **solo tras confirmar** el
foco. No crees ni pidas crear un worktree en el mensaje del turno 1.

## 3. Empaquetar el día

Elige un **foco propuesto** (1–2 hilos que quepan en el techo) y escríbelo
en el artefacto. **No lo preguntes en el turno 1.** El resto queda en
**cola**, no en “fuera de alcance”.

- Una épica no cabe entera: slice de hoy, incluidos desbloqueos (secretos) y
  seguimiento de QA.
- Diseño sustancial de UI → sesión **Claude** (Claude Design).
- New entra al foco si hay hueco después de lo abierto, o si la persona lo pide.
- “Fuera de hoy” solo si la persona lo aplaza o está Closed.

Luego lee `~/.agentbus/daily-YYYY-MM-DD.md` si existe: úsalo como **hecho /
handoffs**, no como lista de ítems. Reescribe el archivo con el inventario vivo.

## 4. Modelo y esfuerzo

Lee `references/modelos.md` (apartados **por cliente**). **No** llames APIs
de ranking. Si `generated_at` tiene más de 7 días, **ofrece**
`actualizar-catalogo-modelos` (en el artefacto, no como pregunta suelta del
turno 1).

**Clientes que tiene esta persona** (en este orden):

1. `~/.agentbus/modelos-locales.md` o `.json` si existe: lista de familias
   (`claude`, `cursor`, `codex`, `antigravity`) o de nombres de modelo.
2. Si no: `bus_list_agents` (ids `claude-*`, `cursor-*`, `agy-*`/`gemini-*`,
   `codex-*`) y carpetas `~/.claude`, `~/.cursor`, `~/.codex`, `~/.gemini`.

**No muestres un modelo cuyo proveedor no esté en esa lista.** Nada de Gemini
si no hay Antigravity/Gemini; nada de GPT si no hay Codex; nada de Grok si no
hay Cursor; nada de Claude si no hay Claude. No rellenes huecos con otro
proveedor.

Por cada sesión, elige **un cliente que sí tenga** y lista hasta **tres
opciones de esa familia** en el artefacto (mejor Max/xHigh → equilibrada High,
**sugerida** → económica Medium/Flash). Si Arena solo trae una o dos de esa
familia, enseña esas, no inventes.

Diseño UI sustancial: solo si hay Claude.

| Esfuerzo de la tarea | Cuándo |
|---|---|
| high | plan de épica, arquitectura, bug sin causa, seguridad, review |
| medium | implementar con plan acotado; orquestar |
| low | docs, chore, avisos, seguimiento QA |

## 5. Grafo agentbus

- Orquesta: reparte, recibe cierres, actualiza el daily. No implementa.
- Ejecución: al arrancar, leer el archivo del día y `bus_inbox`; al terminar,
  `bus_handoff` (estado, no historial).
- Diff listo → `adriana` si está activa. Alcance → la persona.
- Límite de saltos: parar y preguntar.

## 6. Artefacto (turno 1)

Escribe en el chat **y** en
`~/.agentbus/daily-YYYY-MM-DD.md` (`$AGENTBUS_HOME` si está). No va al repo
del producto. Borra `daily-*.md` de días anteriores si estorban.

```markdown
# Daily YYYY-MM-DD
Orquesta propuesta: …
Techo: N
Cwd de esta sesión: …
Catálogo modelos: <generated_at>

## Hecho / plan anterior
(si había archivo; si no, omite)

## Inventario
### En curso
### En QA / certificación
### Bloqueados
### New (candidatos)

## Foco propuesto
(prioriza el repo del cwd; 1–2 hilos)

## Cola (sigue en alcance, no hoy salvo que se pida)
## Sesiones propuestas (no abrir ni crear worktrees todavía)
Por sesión: tres modelos (mejor / equilibrada / económica)

## Siguiente
Cuando hayas leído el estado, cierra foco / modelo / dónde planear.
```

**Cierre del turno 1:** el mensaje al humano **es** ese artefacto, visible,
completo. Una línea al final basta (“Cuando lo hayas leído, dime y cerramos
foco”). **Para.** No implementes, no crees worktrees, no pongas Active, no
llames `AskQuestion` ni `SwitchMode`.

## 7. Turno 2: decisiones y plan de ejecución

Solo cuando la persona ya vio el estado. El daily decía *qué* entra hoy; ahora
se confirma y se planea *cómo* (archivos, orden, riesgos, criterios). Eso es
planificación, no código.

Pregunta entonces (sí `AskQuestion` / texto): foco, opción de modelo, y si el
plan sigue **aquí** u **otra sesión**. No reimprmas el inventario entero.

**Dónde (tras confirmar el foco):**

- **Esta sesión**, si el cwd es el repo del foco principal (o home y el foco
  no exige leer código de un producto). En Cursor/Grok: `SwitchMode` `plan`
  **en este turno 2**, no en el 1. En Claude: modo plan si el cliente lo tiene.
  Sigue el formato de `anna` para épicas o bugs medianos; para un seguimiento
  de QA, un plan corto basta.
- **Otra sesión**, si esta es mala para planear ejecución: cwd de orquesta
  en home y el foco es un repo concreto; modelo caro ya implementando; o
  hace falta Claude Design. Propón esa sesión (cliente, modelo equilibrado
  de **planificar**, cwd del repo, Anna). Pasa el foco por `bus_handoff`
  (estado: inventario ya hecho, ítems del foco, restricciones). No discutan
  el daily entre agentes.

Si la persona confirma el foco, el plan de ejecución cubre **solo ese foco**,
no todo el inventario.
