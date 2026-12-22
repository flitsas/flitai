# Catálogo de modelos (plan-diario)

Generado: **2026-12-22**. Fuente: dataset público `lmarena-ai/leaderboard-dataset` (Hugging Face, split `latest`, categoría `overall`).
OpenRouter y servicios de pago no se usan. El daily lee esta tabla, no la API.

Cada tarea tiene **tres opciones**: mejor (Max/xHigh) → equilibrada (High, la sugerida) → económica (Medium/Flash). El daily las ofrece; no elige Max solo.
Traduce a lo que **puedas abrir** (`~/.agentbus/modelos-locales.md` si existe).

### Planificar / análisis

Esfuerzo de la tarea: **high**. Cliente pista: **claude**. Leaderboard: `agent`.

| Opción | Modelo | Tier | Rank Arena |
|---|---|---|---|
| Mejor | Claude Fable 5.2 (Max) | max | 1 |
| Equilibrada (sugerida) | Claude Opus 5.5 (High) | high | 8 |
| Económica | GPT-6.3 Astra (Medium) | medium | 6 |

### Orquestar el día / handoffs

Esfuerzo de la tarea: **medium**. Cliente pista: **cursor**. Leaderboard: `agent`.

| Opción | Modelo | Tier | Rank Arena |
|---|---|---|---|
| Mejor | Claude Fable 5.2 (Max) | max | 1 |
| Equilibrada (sugerida) | Gemini 4 Carbon (High) | high | 5 |
| Económica | GPT-6.3 Astra (Medium) | medium | 6 |

### Implementar código

Esfuerzo de la tarea: **medium**. Cliente pista: **claude**. Leaderboard: `webdev`.

| Opción | Modelo | Tier | Rank Arena |
|---|---|---|---|
| Mejor | Claude Opus 5.5 (Max) | max | 2 |
| Equilibrada (sugerida) | Claude Sonnet 5.5 (High) | high | 18 |
| Económica | MiMo-V2.6-Flash | flash | 40 |

### Revisar código o seguridad

Esfuerzo de la tarea: **high**. Cliente pista: **claude**. Leaderboard: `webdev`.

| Opción | Modelo | Tier | Rank Arena |
|---|---|---|---|
| Mejor | Claude Opus 5.5 (Max) | max | 2 |
| Equilibrada (sugerida) | Claude Sonnet 5.5 (High) | high | 18 |
| Económica | MiMo-V2.6-Flash | flash | 40 |

### Diseño de interfaz (Claude Design)

Esfuerzo de la tarea: **high**. Cliente pista: **claude**. Leaderboard: `webdev`.

| Opción | Modelo | Tier | Rank Arena |
|---|---|---|---|
| Mejor | Claude Opus 5.5 (Max) | max | 2 |
| Equilibrada (sugerida) | Claude Sonnet 5.5 (High) | high | 18 |
| Económica | MiMo-V2.6-Flash | flash | 40 |

### Docs, Q&A, chores

Esfuerzo de la tarea: **low**. Cliente pista: **cursor**. Leaderboard: `text_style_control`.

| Opción | Modelo | Tier | Rank Arena |
|---|---|---|---|
| Mejor | GPT-6.3 Astra (Max) | max | 1 |
| Equilibrada (sugerida) | Gemini 4 Carbon (High) | high | 2 |
| Económica | Gemini 3.5 Flash (Medium) | medium | 39 |


## Tops por leaderboard

### `agent`

| Rank | Modelo | Tier | Org |
|---|---|---|---|
| 1 | Claude Fable 5.2 (Max) | max | anthropic |
| 2 | GPT-6.3 Astra (Max) | max | openai |
| 3 | Claude Opus 5.5 (Max) | max | anthropic |
| 4 | Gemini 4 Neon (xHigh) | xhigh | google |
| 5 | Gemini 4 Carbon (High) | high | google |
| 6 | GPT-6.3 Astra (Medium) | medium | openai |
| 7 | Claude Sonnet 5.5 (Max) | max | anthropic |
| 8 | Claude Opus 5.5 (High) | high | anthropic |
| 9 | Gemini Helium (xHigh) | xhigh | google |
| 10 | Gemini 4 Hydrogen (xHigh) | xhigh | google |
| 11 | GPT-6 Astra (Max) | max | openai |
| 12 | Claude Fable 5.1 (Max) | max | anthropic |

### `text_style_control`

| Rank | Modelo | Tier | Org |
|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | max | openai |
| 2 | Gemini 4 Carbon (High) | high | google |
| 3 | Gemini 4 Argon (High) | high | google |
| 4 | Gemini 4 Neon (xHigh) | xhigh | google |
| 5 | Muse Wonder (Max) | max | meta |
| 6 | Claude Fable 5.2 (Max) | max | anthropic |
| 7 | Claude Fable 5 (High) | high | anthropic |
| 8 | Claude Opus 5.5 (High) | high | anthropic |
| 9 | Claude Opus 4.6 (High) | high | anthropic |
| 10 | Claude Fable 5.1 (Max) | max | anthropic |
| 11 | Claude Opus 4.7 (High) | high | anthropic |
| 12 | Muse Spark 1.3 (Max) | max | meta |

### `webdev`

| Rank | Modelo | Tier | Org |
|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | max | openai |
| 2 | Claude Opus 5.5 (Max) | max | anthropic |
| 3 | Claude Fable 5.2 (xHigh) | xhigh | anthropic |
| 4 | GPT-6.2 Astra (Max) | max | openai |
| 5 | Kimi K3.2 Flash (Max) | max | moonshot |
| 6 | Claude Sonnet 5.5 (xHigh) | xhigh | anthropic |
| 7 | GPT-6 Astra (Max) | max | openai |
| 8 | Gemini 4 Neon (xHigh) | xhigh | google |
| 9 | Gemini 4 Carbon (High) | high | google |
| 10 | Gemini Helium (xHigh) | xhigh | google |
| 11 | GPT-6.2 Sol (Max) | max | openai |
| 12 | GPT-6.1 Sol (Max) | max | openai |

Diseño de interfaz sustancial: sesión **Claude** (Claude Design), aunque otro modelo lidere webdev.
