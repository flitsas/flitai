# Biblioteca de IA

Biblioteca compartida del equipo: skills, agentes, comandos, reglas, scripts,
servidores MCP y definiciones de clientes. Todo lo que hay aquí queda disponible
en todos los clientes de IA (Claude Code, Codex, Cursor, Antigravity...), en
cualquier proyecto. Lo gestiona [agentbus](https://github.com/flitsas/agentbus).

## Recibir los cambios del equipo

No hay que hacer nada: la biblioteca **se actualiza sola**. Con agentbus v0.6.0,
cada 4 horas, al abrir un cliente, trae los cambios del repo en segundo plano
(`git pull --ff-only` y vuelve a enlazar), usando la sesión de `gh` de cada
persona. Nunca mezcla ni descarta cambios locales: si algo impide el pull, no
hace nada y lo indica en `agentbus doctor`. En una máquina nueva, el instalador
la clona solo si la biblioteca local está vacía.

Para recibir los cambios **ya**, sin esperar:

```bash
agentbus library sync     # git pull + volver a enlazar en los clientes
```

## Elegir qué usas tú

Por defecto tienes todo. Si prefieres solo una parte, abre el menú (agentbus
v0.8.0 o posterior), elige para qué la usas y ajusta la lista con las flechas y
la barra espaciadora; Enter guarda:

```bash
agentbus library select
```

| Preselección | Incluye |
|---|---|
| Todo | Toda la biblioteca |
| Desarrollo | Planificar, programar, revisar, probar, documentar y desplegar, con las maquetas de interfaz |
| Diseño | Marca, piezas gráficas y maquetas de interfaz, sin agentes que programan |

Las preselecciones se definen en `presets.json`: por categorías (`categories`),
más elementos sueltos (`include`), menos los que sobren (`exclude`). Para añadir
otra, abre un pull request.

También puedes elegir sin menú:

```bash
agentbus library list                          # qué hay y qué tienes activo
agentbus library select --preset diseno        # una preselección
agentbus library select desarrollo anna        # solo la categoría desarrollo, y además anna
agentbus library select desarrollo --except albert
agentbus library deps adiris                   # de quién depende y quién depende de ella
agentbus library add adiris --flow             # adiris y el resto de su flujo
agentbus library remove tarhos
agentbus library select --all                  # volver a tenerlo todo
```

Es tu elección, en tu máquina: se guarda en `~/.agentbus/config.json` y no
cambia este repo ni lo que usan los demás. Al elegir, agentbus avisa de lo que
falta para completar el flujo (por ejemplo, `adiris` sin `jiwoon`), pero no te
obliga a añadirlo. Los scripts y los servidores MCP no se eligen: van siempre.

## Proponer cambios

1. Crea una rama: `git checkout -b mi-cambio`
2. Haz tus cambios y commit.
3. Abre un pull request contra `main` (si `git push` te pide usuario y
   contraseña, ejecuta una vez `gh auth setup-git`).
4. Tras el merge, los cambios llegan solos al resto del equipo el mismo día.
5. Al terminar, vuelve a `main`: mientras estés en tu rama, tus clientes usan
   el contenido de esa rama.

## Lo propio de cada proyecto: `.flitai/`

La biblioteca es para lo que sirve en **cualquier** proyecto. Lo específico de
uno (sus reglas de negocio, agentes de su dominio, comandos y skills propios)
**no va aquí**: va en el repo del proyecto, en una carpeta `.flitai/` con el
mismo formato (`skills/`, `agents/`, `commands/`, `rules/`). Se crea con
`agentbus project init` y agentbus la enlaza en los clientes al abrirlos en el
proyecto. La skill `disenar-agentes-proyecto` guía su diseño.

## Contenido actual

### Agentes

| Nombre | Descripción |
|---|---|
| `michael` | Orquestador: dirige al equipo, decide cómo se implementa y asigna el trabajo |
| `anna` | Planificadora: análisis del requerimiento, riesgos y plan con tareas y dependencias |
| `art` | Sistema de marca: maestros SVG, tokens de identidad, reglas y versiones |
| `adiris` | Diseño de producto: flujos, maquetas/artefactos, tokens de UI y accesibilidad |
| `jason` | Pieza gráfica: cartel, post, banner o lámina en SVG/PPTX |
| `caleb` | Revisión de pieza contra el pedido y la marca (no código) |
| `jiwoon` | Frontend: componentes, vistas, estado, formularios y responsive |
| `danny` | Backend: APIs, lógica de negocio, validación e integraciones |
| `albert` | Base de datos: modelo, migraciones reversibles, índices y rendimiento |
| `william` | Seguridad: revisión OWASP, secretos, auth y dependencias |
| `adriana` | Revisión de código: diffs por severidad antes de mergear |
| `max` | QA: pirámide de tests, bugs con test que falla primero, cobertura |
| `otto` | Documentación: README, guías, API refs, changelog y ADRs |
| `tarhos` | DevOps: pipelines Azure/GitHub Actions, releases y diagnóstico de builds |

### Skills

| Nombre | Descripción |
|---|---|
| `flujo-desarrollo` | De la épica de Azure a producción: develop → staging → release, con evidencias y estados del work item |
| `plan-diario` | Plan de trabajo del día: estado (Azure, PRs, sesiones) primero; foco/modelo después |
| `disenar-agentes-proyecto` | Crea los agentes, reglas, comandos y skills específicos de un proyecto (en `.flitai/`) a partir de su negocio y arquitectura |
| `diseno-interfaces` | Diseña interfaces con personalidad según la marca de cada proyecto, prepara maquetas revisables y guía su validación visual |
| `sistema-de-identidad` | Crea o actualiza el sistema de marca del proyecto y revisa coherencia |
| `pieza-grafica` | Produce o adapta una pieza gráfica en SVG o PPTX |
| `revision-de-pieza` | Contrasta pieza o páginas estáticas con el pedido y la marca |
| `checklist-licencias` | Comprueba fuentes, fotos e iconos antes de entregar una pieza |

### Comandos

| Nombre | Descripción |
|---|---|
| `daily` | Lanza `plan-diario`: primero el estado del día; después las decisiones de foco |

### Scripts

| Nombre | Descripción |
|---|---|
| `git-rama` | Crea una rama normalizada desde la base actualizada del remoto |
| `git-limpia-ramas` | Borra ramas locales ya fusionadas en la base |
| `gh-pr` | Sube la rama actual y crea el PR en GitHub (detecta el GitHub CLI real) |
| `az-item` | Crea un work item en Azure DevOps y muestra su URL |
| `az-estado` | Cambia el estado de un work item (Active, Resolved...) |
| `az-pr` | Crea un PR en Azure DevOps desde la rama actual |
| `az-build` | Lista ejecuciones de pipelines y muestra sus logs |
| `actualizar-catalogo-modelos` | Refresca el catálogo Arena (HF, gratis) de `plan-diario`; no corre solo |

### Reglas

| Nombre | Descripción |
|---|---|
| `flujo-equipo` | Convenios mínimos del equipo: estados del work item, ramas, PR siempre, sin secretos |

### MCP

| Nombre | Descripción |
|---|---|
| `azure-devops` | Azure DevOps (oficial de Microsoft), con la sesión de `az login` de cada persona |

## Qué va en cada carpeta

| Carpeta      | Contenido                                   | Cómo llega a cada cliente |
|--------------|---------------------------------------------|---------------------------|
| skills/      | `<nombre>/SKILL.md` (+ scripts y material)  | enlace en la carpeta de skills de cada cliente |
| agents/      | `<nombre>.md` (subagentes)                  | enlace (Claude, Cursor) o `agent.json` generado (Antigravity) |
| commands/    | `<nombre>.md` (comandos `/nombre`)          | enlace (Claude, Cursor, Codex prompts, Antigravity workflows) |
| rules/       | `*.md` (instrucciones globales)             | bloque dentro de CLAUDE.md, AGENTS.md (Codex) y GEMINI.md (Antigravity) |
| scripts/     | ejecutables                                 | se añaden al PATH de la terminal |
| mcp/         | `<nombre>.json` (servidores MCP)            | se registran en la configuración de usuario de todos los clientes |
| clients/     | `<id>.json` (definiciones de clientes de IA)| los lee agentbus |

### skills/ — `<nombre>/SKILL.md`

Estándar Agent Skills. Frontmatter mínimo:

```markdown
---
name: mi-skill
description: Qué hace y cuándo usarla. Sé específico: es lo que ve el modelo para decidir si la carga.
---

# Mi skill

Instrucciones...
```

La skill puede llevar scripts y material de referencia en su misma carpeta
(`skills/<nombre>/scripts/...`).

> **Nota:** `skills/agentbus/` la gestiona el propio agentbus (la escribe y la
> sobrescribe al actualizar) y está en `.gitignore`: no la subas ni la edites.

### Categorías y dependencias

Agentes, skills, comandos y reglas admiten tres campos opcionales en el
frontmatter:

```markdown
---
name: adiris
description: ...
category: [diseno, desarrollo]
needs: [diseno-interfaces]
next: [jiwoon]
---
```

| Campo | Para qué |
|---|---|
| `category` | Una o varias categorías, para elegir por grupos. Las actuales: `planificacion`, `diseno`, `desarrollo`, `calidad`, `seguridad`, `documentacion`, `devops`. Sin categoría, solo se puede elegir por nombre |
| `needs` | Lo imprescindible para que haga **su propio** trabajo. Si falta, agentbus avisa |
| `next` | A quién entrega su trabajo. Si falta, agentbus ofrece completar el flujo |

- Escribe cada relación **una sola vez**: con `next: [jiwoon]` en `adiris`,
  `jiwoon` ya muestra que recibe de `adiris`.
- No pongas a `michael` en el `next` de nadie: dirige, no recibe entregas.
- La identidad es `name`, no la ruta. Puedes agrupar archivos en subcarpetas:
  agentbus los publica planos, porque no todos los clientes las recorren. Los
  nombres no se pueden repetir dentro de un mismo tipo.
- Cualquiera puede tenerlo todo activo a la vez, así que dos agentes no deben
  activarse con lo mismo: la diferencia va en la `description`, no en la
  categoría.
- Si dos tipos comparten nombre, concreta en `needs` y `next`: `skill:nombre`.

### agents/ — `<nombre>.md`

Subagentes en Markdown con frontmatter simple:

```markdown
---
name: experto-facturacion
description: Conoce el modelo de facturación del proyecto X
tools: Read, Grep, Bash
antigravity-tools: view_file, grep_search, run_command
---

Instrucciones del agente...
```

- `name` y `description` son obligatorios.
- `tools` usa los nombres de Claude (`Read`, `Grep`, `Bash`...); agentbus los
  traduce al formato de cada cliente.
- `category`, `needs` y `next` son opcionales (ver "Categorías y dependencias").
- `antigravity-tools` es opcional: fija la lista exacta de herramientas para
  Antigravity si la traducción automática no vale.

### commands/ — `<nombre>.md`

Comandos que se invocan como `/nombre`. Markdown sin frontmatter (o con
frontmatter mínimo según el cliente). El cuerpo es el prompt que recibe el
agente.

### rules/ — `*.md`

Instrucciones globales que se aplican siempre. Se insertan como un bloque
marcado dentro de `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` y
`~/.gemini/GEMINI.md`, sin tocar lo que cada persona haya escrito en esos
archivos. Cursor guarda sus reglas de usuario en su configuración interna, así
que no las recibe: para Cursor usa skills o los `AGENTS.md` del proyecto.

### scripts/ — ejecutables

Se añaden al PATH de la terminal (en terminales nuevas). En Linux y macOS se
marcan como ejecutables automáticamente.

### mcp/ — `<nombre>.json`

Cada servidor MCP se define una sola vez aquí y agentbus lo registra en todos
los clientes. Ejemplo:

```json
{
  "description": "Para qué sirve, para las personas.",
  "command": "npx",
  "args": ["-y", "@paquete/servidor-mcp@1.2.3"],
  "env": {"API_KEY": "${secret:MI_API_KEY}"},
  "requires": ["node"]
}
```

| Campo | Para qué |
|---|---|
| `command`, `args`, `env` | servidor local (stdio). Admiten `${env:NOMBRE}`, `${env:NOMBRE\|por defecto}` y `${secret:NOMBRE}` |
| `url`, `headers` | servidor remoto (HTTP). Cada cliente hace su propio login (OAuth). No admite `${...}` |
| `clients` | solo estos clientes, p. ej. `["claude", "cursor"]` (por defecto, todos) |
| `requires` | programas que necesita; `agentbus doctor` avisa si faltan |
| `disabled` | `true` para quitarlo de todos los clientes sin borrar el archivo |
| `description` | para las personas |

Reglas de oro:

- **Nunca tokens en el repo.** Usa `${secret:NOMBRE}` y cada persona guarda el
  suyo con `agentbus secrets set NOMBRE`. O el login propio de la herramienta
  (por ejemplo `az login` en Azure DevOps).
- **Versiones fijadas** (`@2.11.1`, no `@latest`): todo el equipo usa exactamente
  la misma.
- **Pocos servidores globales.** Cada servidor añade todas sus herramientas a
  cada conversación, y con demasiadas el modelo elige peor. Limítalas con las
  opciones del propio servidor.

Borrar el archivo de la biblioteca quita el servidor de todos los clientes.

### clients/ — `<id>.json`

Definiciones de clientes de IA para que agentbus los reconozca sin recompilar.
Un archivo con el mismo `id` que uno incluido (`claude`, `codex`, `cursor`,
`agy`, `antigravity`) lo reemplaza. Formato (ejemplo completo en
[`examples/clients/gemini.json`](https://github.com/flitsas/agentbus/blob/main/examples/clients/gemini.json)
del repo de agentbus):

```jsonc
{
  "id": "gemini",                        // id corto: agentes gemini-1, gemini-2...
  "name": "Gemini CLI",
  "commands": ["gemini"],                // binarios; con wrap=true se crea la función de shell
  "detect": ["~/.gemini/settings.json"], // instalado si existe alguna ruta o comando
  "wrap": true,                          // conectar al bus al abrirlo desde la terminal
  "delivery": "notify",                  // hooks | heuristic | notify
  "mcp": {"format": "json", "path": "~/.gemini/settings.json"},
  "hooks": null,
  "skills": ["~/.gemini/skills"],
  "agents": [{"dir": "~/.gemini/agents", "format": "markdown"}]
}
```

Rutas: admite `~` y `{env:VAR|valor por defecto}`.
