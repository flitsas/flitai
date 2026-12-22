# Catálogo de modelos (plan-diario)

Generado: **2026-12-22**. Fuente: dataset público `lmarena-ai/leaderboard-dataset` (Hugging Face, split `latest`, categoría `overall`).
OpenRouter y servicios de pago no se usan. El daily lee esta tabla, no la API.

No elige el #1 Max: por tarea usa el mejor modelo **dentro del tope de coste** (low ≤ medium/flash, medium/high ≤ High; Max/xHigh solo si no hay High).
Traduce a lo que **puedas abrir** (`~/.agentbus/modelos-locales.md` si existe).

| Tarea | Esfuerzo | Cliente (pista) | Modelo (eficiente) | Tier Arena | Leaderboard |
|---|---|---|---|---|---|
| Planificar / análisis | high | claude | Claude Opus 5.5 (High) | high | agent |
| Orquestar el día / handoffs | medium | cursor | Gemini 4 Carbon (High) | high | agent |
| Implementar código | medium | claude | Claude Sonnet 5.5 (High) | high | webdev |
| Revisar código o seguridad | high | claude | Claude Sonnet 5.5 (High) | high | webdev |
| Diseño de interfaz (Claude Design) | high | claude | Claude Sonnet 5.5 (High) | high | webdev |
| Docs, Q&A, chores | low | cursor | Gemini 3.5 Flash (Medium) | medium | text_style_control |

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
