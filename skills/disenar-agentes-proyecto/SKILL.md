---
name: disenar-agentes-proyecto
description: Diseña los agentes, skills, comandos y reglas específicos de un proyecto, partiendo de sus reglas de negocio, arquitectura y funcionalidad. Úsala al arrancar un proyecto de cero, al incorporarte a uno existente que aún no tiene esta configuración, o cuando el proyecto cambie lo suficiente como para revisarla.
---

# Diseñar los agentes de un proyecto

Los agentes de la biblioteca (`michael`, `jiwoon`, `danny`...) son
genéricos. Cada proyecto necesita además su propia capa: reglas de negocio que
no se negocian, decisiones de arquitectura que ya se tomaron, y agentes con
contexto de su dominio. Esta skill guía ese diseño.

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

Crea los archivos **en el repo del proyecto** (viajan con él y se versionan):

| Qué | Dónde |
|---|---|
| Reglas comunes (todos los clientes) | `AGENTS.md` en la raíz del repo |
| Reglas extra de Claude Code | `CLAUDE.md` (importa o resume AGENTS.md) |
| Agentes de proyecto | `.claude/agents/<nombre>.md` (Claude Code) y `.cursor/agents/<nombre>.md` (Cursor) |
| Comandos | `.claude/commands/<nombre>.md` |
| Skills de proyecto | `.claude/skills/<nombre>/SKILL.md` |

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

1. Comprueba que los archivos cargan: abre un cliente en el proyecto y pide que
   liste sus agentes/reglas disponibles.
2. Prueba al menos un agente con una tarea real pequeña.
3. Entrega un resumen: qué se creó, qué decisiones de negocio quedaron escritas
   como reglas, y qué quedó fuera (y por qué).
4. Los archivos entran por PR como cualquier otro cambio del proyecto.

## Reglas

- **No muevas ni copies** configuraciones que la persona ya tenga en sus
  clientes sin preguntarle.
- Los agentes de proyecto **complementan** a los de la biblioteca, no los
  repiten: si escribes un agente genérico de "frontend" en un proyecto, algo va
  mal (para eso ya está `jiwoon` en la biblioteca).
- Ningún secreto ni dato sensible en ningún archivo generado.
- Revisa esta configuración cuando el proyecto cambie de arquitectura o de
  reglas de negocio: una regla obsoleta es peor que ninguna.
