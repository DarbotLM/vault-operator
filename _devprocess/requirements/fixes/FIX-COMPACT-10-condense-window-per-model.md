# FIX-COMPACT-10: Context-Condensing skaliert nicht mit dem Modell-Kontextfenster

- **Status:** Done / Built
- **Prioritaet:** P1
- **Refs:** FEAT-24-02 (Microcompaction/Condensing), EPIC-24
- **Source:** USER (Live-Fund 2026-07-08)
- **Branch:** dev
- **Datum:** 2026-07-08

## Problem

Das Context-Condensing kompaktiert zu frueh. Bei einem Modell mit 1M-Kontextfenster
(Opus 4.7/4.8, Sonnet 5, Fable) greift die Kompaktierung bereits bei rund 100k bis 160k
Token statt bei rund 800k.

## Root Cause

Die Condense-Schwelle selbst ist korrekt:

```
Schwelle = contextWindow * (condensingThreshold / 100)   // Default 80 %
```

Der Fehler liegt in der Quelle von `contextWindow`. Jeder Provider liefert es ueber
`api.getModel().info.contextWindow`, und diese eine Quelle speist BEIDE Ketten:

1. Condense-Loop: `AgentTask.getModelContextWindow()` -> `AgentLoopEngine` Trigger,
   `microcompact`, `maybeRollingSummary`, voller Condense-Trigger.
2. UI-Anzeige: `ContextTracker` (getrennt in `AgentSidebarView` gespeist).

`getModel()` ist per-Provider implementiert. Zwei Provider lasen bereits die zentrale
Registry, vier hardcodeten ein zu kleines Fenster:

| Provider | Alt (getModel().info.contextWindow) | Fuer 1M-Modell korrekt? |
|----------|-------------------------------------|-------------------------|
| anthropic / openai | `getModelContextWindow(config.model)` | ja |
| bedrock | `BEDROCK_DEFAULT_CONTEXT_WINDOW = 200_000` (hart) | nein |
| kilo-gateway | `128_000` (hart) | nein (80 % = ~102k, exaktes Symptom) |
| github-copilot | `KNOWN_MODELS[id] ?? DEFAULT_MODEL_INFO (128k)` | nein (Claude faellt auf 128k) |
| chatgpt-oauth | `KNOWN_MODELS[id] ?? DEFAULT_MODEL_INFO (400k)` | nur GPT betroffen |

Die zentrale Registry kennt das Modell bereits korrekt als 1M
(`ANTHROPIC_MODELS` plus Familien-Inferenz `inferModelInfo` fuer neue IDs), und
`getModelInfo` normalisiert die ID intern, sodass auch die Bedrock-dekorierte ID
`eu.anthropic.claude-opus-4-8-v1:0` sauber zu 1M aufloest.

## Klarstellung zum "beim Fetch abrufen"

Der User vermutete, das Fenster liesse sich beim Fetch der Modell-Liste mitziehen.
Das stimmt nur teilweise: Nur die OpenRouter-Model-List-API liefert ein echtes
Fenster (`top_provider.context_length`). Die direkten Anthropic- und
Bedrock-Endpunkte (`/v1/models`) liefern nur `id` + `display_name`, kein Fenster.
Fuer diese Provider ist die bundled Registry die richtige Quelle. Der eigentliche Bug
war, dass vier Provider die Registry ignorierten.

## Fix

TDD, RED zuerst (`src/api/providers/__tests__/contextWindow.test.ts`, 10 Tests).

- `src/api/providers/bedrock.ts`: `getModel()` -> `getModelContextWindow(this.config.model)`;
  Konstante `BEDROCK_DEFAULT_CONTEXT_WINDOW` entfernt.
- `src/api/providers/kilo-gateway.ts`: `getModel()` -> `getModelContextWindow(this.config.model)`.
- `src/api/providers/github-copilot.ts` und `src/api/providers/chatgpt-oauth.ts`:
  Registry-first fuers Fenster, Tabelle als Override:
  ```ts
  const known = KNOWN_MODELS[this.config.model] ?? DEFAULT_MODEL_INFO;
  const contextWindow = getModelInfo(this.config.model)?.contextWindow ?? known.contextWindow;
  return { id: this.config.model, info: { ...known, contextWindow } };
  ```
  So greift die Registry-Familien-Inferenz fuer Claude-IDs (1M), waehrend die
  KNOWN_MODELS-Tabelle die registry-unbekannten GPT-5.x-IDs weiter abdeckt und die
  `supportsTools`/`supportsStreaming`-Flags liefert. (Zwei getrennte `ModelInfo`-Typen:
  `api/types.ts` ist strikt, `model-registry.ts` optional -- deshalb nur das Fenster
  aus der Registry uebernehmen, nicht das ganze Objekt.)
- `src/core/AgentTask.ts`: die tote, aber falsche Fallback-Leiter
  (`claude=200k`/`gpt=128k`) durch `registryContextWindow(modelId)` ersetzt (Import
  als Alias wegen Namensklash mit der privaten Methode). Nur erreichbar, wenn ein
  Provider gar kein Fenster meldet -- konsistent statt willkuerlich.

## Nicht geaendert (Blast-Radius)

- `AgentSidebarView.ts` `?? 200_000`-Fallbacks: seit dem Fix tote Zweige (Provider
  melden immer ein positives Fenster), bewusst unangetastet.
- Condense-Schwelle / `condensingDefaults.ts`: unveraendert, war nie das Problem.
- anthropic.ts / openai.ts: bereits korrekt.

## Verifikation

- `npm run build`: tsc clean, Deploy clean.
- `npx vitest run`: 4218 passed, 1 expected fail (vorbestehend), 0 Regressionen.
- Neue Suite pinnt pro Provider: 1M fuer Opus 4.7/4.8 (inkl. Bedrock-EU-ID-Format),
  Regressionsguards fuer gpt-4o (128k), gpt-5.4 (KNOWN 200k), gpt-5.5 (272k),
  unbekannt (Registry-Floor 200k / chatgpt-oauth-Default 400k).

## Offen (optionale Phase 2)

Das echte gefetchte Fenster bevorzugen, wo ein Provider es liefert (OpenRouter
`top_provider.context_length`) oder fuer registry-unbekannte Modelle. Erfordert das
Durchreichen des `DiscoveredModel.contextWindow` in die Handler-Config (per-Provider,
gegen globale Kollisionen). Fuer die aktuell genutzten Provider (Anthropic OAuth,
Bedrock EU) ohne Nutzen, da deren APIs kein Fenster liefern.
