---
name: plan-diario
description: Organiza el plan de trabajo del día (daily) a partir de work items de Azure asignados a la persona, PRs abiertos y PRs que piden revisión. Calcula cuántas terminales abrir (2–5), en qué worktree hermano, con qué cliente, modelo y esfuerzo, y cómo se coordinan por agentbus. Úsala al arrancar el día, con /daily, o cuando haya varios ítems que repartir. No planifica una sola funcionalidad (eso es anna) ni sustituye el flujo a producción.
category: [planificacion]
needs: [flujo-desarrollo]
next: [michael, anna]
---

# Plan de trabajo del día

Empaqueta **hoy**, no una épica. Anna sigue siendo el plan de una funcionalidad;
`flujo-desarrollo` sigue siendo Azure → develop → staging → release.

Cualquier terminal puede lanzarlo. Si esta sesión no conviene como orquesta
(cwd de un solo repo, modelo caro ya implementando), dilo y pide otra.

No implementes código de producto. No pongas work items en Active al listarlos:
Active es al **empezar** esa tarea.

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

Si otra sesión idle (p. ej. Cursor en el home) es mejor orquesta, indícalo.

## 2. Inventario (Azure, GitHub, git)

Org Azure: `https://dev.azure.com/FlitDevOps` (`AZDO_ORG_URL`).

**Work items asignados a la persona** (`@Me`), no Closed/Removed, **todos los
proyectos**. MCP Azure DevOps (`wit_query`) si está; si no, `az boards query`
con WIQL equivalente. Cada ítem se ata al **repo de código** (casi siempre uno,
a veces dos): README, remoto git, o lo que diga el proyecto.

**PRs GitHub:** abiertos de la persona y los que le piden review. Localiza el
`gh` oficial (`gh --version` debe decir `gh version`; si no, `/usr/bin/gh`):

```bash
gh search prs --author=@me --state=open --limit 50
gh search prs --review-requested=@me --state=open --limit 50
```

Azure Repos solo si ese proyecto no usa GitHub.

**Git de cada repo que entre en el día:** `git fetch` en el clon **principal**.
Actualiza `develop` (o la base del equipo) ahí, no en un worktree sucio. Si hay
cambios locales, avisa; no hagas rebase a ciegas.

No abras dos ejecuciones sobre el mismo checkout. Worktrees **hermanos**:

```text
<padre>/<repo>                 ← clon principal
<padre>/<repo>-<slug>          ← worktree (slug = ab<id> o nombre de rama)
```

Ejemplo (tras confirmar con la persona):

```bash
git -C /ruta/flito fetch origin develop
git -C /ruta/flito worktree add -b feature/ab1234 ../flito-ab1234 origin/develop
```

Pide la ruta exacta. No crees el worktree sin confirmación.

## 3. Empaquetar el día

Ordena por dependencias, conflicto de árbol, tipo de trabajo y lo que cabe hoy.

- Una épica no cabe entera: el daily dice el **slice de hoy**.
- Diseño sustancial de UI → sesión **Claude** (Claude Design), no maqueta en Cursor.
- Más focos que techo → elige hasta el techo y deja el resto fuera de hoy.
- Siempre **pide** las terminales del plan recortado; no asumas que ya existen.

## 4. Modelo y esfuerzo

Lee `references/modelos.md` (tabla). El JSON canónico es `references/modelos.json`.
**No** llames APIs de ranking en el daily.

Si `generated_at` tiene más de 7 días, **ofrece**
`actualizar-catalogo-modelos` (script en el PATH). No lo ejecutes sin que lo
pidan. Si el catálogo falta o falla, declara la fecha y sigue con lo que haya.

Capa local opcional: `~/.agentbus/modelos-locales.md` (o `.json`) con lo que
esta máquina puede abrir. Si no existe, pregunta o usa el `client_hint` del
catálogo.

Elige en el leaderboard de la tarea el modelo **disponible en el cliente de
esa sesión**. Esfuerzo (no sale del leaderboard):

| Esfuerzo | Cuándo |
|---|---|
| high | plan de épica, arquitectura, bug sin causa, seguridad, review serio |
| medium | implementar con plan y archivos acotados |
| low | aplicar un plan cerrado, docs, chore, avisos |

El nombre Arena `(Max)` / `(High)` / `(Medium)` es una pista, no sustituye la tabla.

## 5. Grafo agentbus

- Una **orquesta** que no implementa: reparte, recibe cierres, actualiza el daily.
- Cada ejecución, al arrancar: leer el archivo del día y `bus_inbox`; al
  terminar: `bus_handoff` (objetivo, hecho, siguiente, archivos, restricciones).
  Estado, no historial.
- Diff listo → aviso a `adriana` si está activa. Cambio de alcance → la persona.
- Límite de saltos de agentbus: parar y preguntar.

## 6. Artefacto

Escríbelo en el chat **y** en
`~/.agentbus/daily-YYYY-MM-DD.md` (o `$AGENTBUS_HOME/daily-YYYY-MM-DD.md`).
No va al repo del producto. Las otras sesiones lo leen al empezar. Puedes
borrar `daily-*.md` de días anteriores en esa carpeta.

```markdown
# Daily YYYY-MM-DD
Orquesta: <agente agentbus> (<cliente>, cwd)
Techo: N (hardware: …; ya abiertas: …)
Catálogo modelos: <generated_at>

## Inventario
- AB#… — … — proyecto Azure — repo — estado
- PR #… — … — review-requested | autor

## Fuera de hoy
- …

## Sesiones (pedir)
### S1 — orquesta
Cliente / modelo / esfuerzo / cwd
Hace: …
Habla con: …

### S2 — AB#…
Worktree: ../repo-ab…
Rama: feature/…
Cliente / modelo / esfuerzo / rol (anna, danny, …)
Al terminar: bus_handoff a orquesta
```

Pide confirmación del plan antes de crear worktrees o activar ítems.

## Fuera de alcance de esta skill

- Abrir terminales sola (lo hace la persona).
- El plan de una funcionalidad (`anna`) o el pase a staging/release.
- Servicios de ranking de pago; scraping de Arena.
