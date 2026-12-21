---
name: disenar-agentes-proyecto
description: Diseña los agentes, skills, comandos y reglas específicos de un proyecto, partiendo de sus reglas de negocio, arquitectura y funcionalidad. Úsala al arrancar un proyecto de cero, al incorporarte a uno existente que aún no tiene esta configuración, o cuando el proyecto cambie lo suficiente como para revisarla.
category: [planificacion]
---

# Diseñar los agentes de un proyecto

Los agentes de la biblioteca (`michael`, `jiwoon`, `art`, `jason`...) son
genéricos. Cada proyecto necesita además su propia capa: reglas de negocio que
no se negocian, decisiones de arquitectura que ya se tomaron, y agentes con
contexto de su dominio. Esta skill guía ese diseño. No dupliques en el
proyecto un “frontend” (`jiwoon`) ni un “sistema de marca” (`art`).

## Fase 1 — Descubrimiento

Antes de escribir nada, entiende el proyecto:

1. **Lee lo que hay**: README, `AGENTS.md`/`CLAUDE.md` existentes, manifiestos
   (`package.json`, `go.mod`, `pyproject.toml`...), estructura de carpetas y
   configuración de pipelines. Deduce stack, arquitectura y convenciones.
2. **Lee el código representativo**: un módulo típico de cada capa basta para
   ver los patrones reales (no los que dice el README).
3. **Entrevista a la persona** sobre lo que el código no cuenta:
   - Reglas de negocio que no deben violarse nunca.
   - Decisiones de arquitectura tomadas (y qué alternativas se descartaron).
   - Partes delicadas: módulos que "funcionan, no tocar", deuda conocida.
   - Flujos de trabajo del equipo en ese proyecto (cómo se entra, cómo se
     despliega, qué se revisa).
4. Si el proyecto tiene work items o documentación en Azure DevOps, consúltalos.

## Fase 2 — Diseño

Con lo descubierto, decide:

1. **Reglas del proyecto** (lo más importante): invariantes de negocio,
   convenciones obligatorias, prohibiciones. Cada regla debe ser comprobable:
   "los precios se calculan siempre en `PricingService`" sirve; "código limpio"
   no. Pocas y buenas: cada regla cuesta tokens en cada conversación.
2. **Agentes específicos**: solo los que aporten contexto de dominio que los
   genéricos no tienen. Ejemplos: un agente que conoce el modelo de facturación,
   uno que domina la integración con el ERP, uno para el motor de reglas del
   negocio. Si un agente genérico de la biblioteca basta, no crees uno.
3. **Comandos**: los flujos repetitivos del proyecto (`/desplegar-staging`,
   `/nuevo-endpoint`, `/seed-datos`).
4. **Skills de proyecto**: procesos con varios pasos y criterio propio
   (migraciones de datos de clientes, generación de informes regulatorios).

## Fase 3 — Materialización

Todo va **en el repo del proyecto**, en una carpeta `.flitai/` con el mismo
formato que la biblioteca. agentbus la enlaza en `.claude/`, `.cursor/` y
`.agents/` al abrir un cliente en el proyecto:

```bash
agentbus project init     # crea .flitai/ en la raíz del repo, con su README
```

| Qué | Dónde |
|---|---|
| Agentes de proyecto | `.flitai/agents/<nombre>.md` |
| Skills de proyecto | `.flitai/skills/<nombre>/SKILL.md` |
| Comandos | `.flitai/commands/<nombre>.md` |
| Reglas | `.flitai/rules/<nombre>.md` |
| Instrucciones generales del repo | `AGENTS.md` (y `CLAUDE.md` si hace falta) |

Cómo se enlaza:

- Skills, agentes y comandos se enlazan en la carpeta de proyecto de cada
  cliente; las reglas, y los agentes de Antigravity, se generan con el formato
  de cada cliente. Lo generado se apunta en `.git/info/exclude`: no ensucia el
  repo y funciona en worktrees.
- agentbus **nunca pisa archivos propios del proyecto**: si ya existe uno con
  el mismo nombre en `.claude/` o `.cursor/`, lo deja y lo indica.
- **Codex solo recibe las skills**: no tiene reglas por carpeta ni este formato
  de agentes. Lo que deba ver Codex va en el `AGENTS.md` del repo.
- **Reglas con alcance**: sin frontmatter se aplican siempre; con `globs`, solo
  al trabajar con esos archivos:

  ```markdown
  ---
  description: Cálculo de precios
  globs: src/billing/**, src/prices/**
  ---
  Los precios se calculan siempre en PricingService.
  ```

Plantilla de agente de proyecto:

```markdown
---
name: <nombre-sin-tildes>
description: <qué hace y cuándo usarlo; específico del dominio del proyecto>
tools: Read, Grep, Glob, Bash
---

Contexto del dominio que necesita: <reglas de negocio, módulos, vocabulario>.

## Qué hace
...

## Reglas
- <invariantes del proyecto que debe respetar>
```

## Fase 4 — Validación y entrega

1. `agentbus project` muestra qué hay enlazado en cada cliente y avisa de
   conflictos con archivos propios del proyecto.
2. Reabre un cliente en el proyecto y comprueba que los agentes, skills y
   comandos aparecen. Claude Code y el CLI de Cursor piden **confiar en la
   carpeta** la primera vez; en los IDE, si algo no aparece, recarga la ventana
   (los enlaces se crean al arrancar la sesión).
3. Prueba al menos un agente con una tarea real pequeña.
4. Entrega un resumen: qué se creó, qué decisiones de negocio quedaron escritas
   como reglas, y qué quedó fuera (y por qué).
5. `.flitai/` entra por PR como cualquier otro cambio del proyecto: quien clona
   el repo recibe la configuración.

## Reglas

- **No muevas ni copies** configuraciones que la persona ya tenga en sus
  clientes sin preguntarle.
- Los agentes de proyecto **complementan** a los de la biblioteca, no los
  repiten: un "frontend" genérico ya es `jiwoon`; un custodio de marca genérico
  ya es `art`.
- Ningún secreto ni dato sensible en ningún archivo generado.
- Revisa esta configuración cuando el proyecto cambie de arquitectura o de
  reglas de negocio: una regla obsoleta es peor que ninguna.
