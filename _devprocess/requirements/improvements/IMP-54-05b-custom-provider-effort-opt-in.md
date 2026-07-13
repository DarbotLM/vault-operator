# IMP-54-05b: Effort-Opt-in für Custom/OpenAI-kompatible Provider

**Status:** Built
**Prio:** P2
**Quelle:** Issue [#54](https://github.com/pssah4/vault-operator/issues/54), Follow-up-Kommentar von fleps (Custom-Provider mit GLM-5.2, Effort-Slider erscheint nie)
**Branch:** feature/effort-custom-providers
**Datum:** 2026-07-14

## Problem

Der Reasoning-Effort-Slider im Chat-Model-Picker erscheint für Modelle auf
Custom/OpenAI-kompatiblen Endpoints nie, auch wenn das Modell (z.B. GLM-5.2,
DeepSeek-R1, Qwen-Reasoning) ein `reasoning_effort`-Feld akzeptiert.

Root Cause (verifiziert):

- `getModelEffortLevels` (`src/types/model-registry.ts:463`) kennt nur zwei
  statische Familien: die adaptive Claude-Lineup auf anthropic/bedrock/openrouter
  und gpt-5/o-Serie auf openai/github-copilot/chatgpt-oauth/openrouter.
  Provider-Typ `custom` und unbekannte Modell-IDs bekommen IMMER `[]`.
- Das UI-Gate (`AgentSidebarView.resolveEffortLevelsForPinnedModel` ->
  `ChatModelPickerPopover` `effortCapable = levels.length > 0`) baut die
  Slider-Zeile deshalb nie.
- Ein reiner UI-Fix wäre wirkungslos: die Wire-Seite
  (`src/api/providers/openai.ts:290`) validiert den Effort-Level gegen DIESELBE
  Registry-Funktion und droppt ihn still.

## Lösung

Per-Modell-Opt-in, persistiert im kanonischen `providerConfigs[]`-Store,
mit EINEM Auflösungs-Chokepoint, den beide Gates (Picker und Request-Body)
benutzen.

### Datenmodell

- `ProviderConfig.effortOptIn?: Record<string, boolean>` (Provider-Level-Map,
  Key = Modell-ID). Bewusst NICHT auf `DiscoveredModel`, weil Discovery-Refresh
  das Array ersetzt und manuelle Tier-Override-IDs (FIX-55-01) gar nicht in
  `discoveredModels` liegen.
- Threading zur Wire-Seite: `CustomModel.effortOptIn?: boolean` und
  `LLMProvider.effortOptIn?: boolean`. `providerConfigToCustomModel` setzt das
  Flag aus der Map, `modelToLLMProvider` reicht es durch.

### Chokepoint (src/types/model-registry.ts)

```ts
resolveEffortLevels(modelId, providerType, effortOptedIn?) : EffortLevel[]
```

Auflösungsreihenfolge: Opt-in zuerst (liefert OPENAI_EFFORT_LEVELS
minimal/low/medium/high), dann die statischen Familien. Das Opt-in wird nur
für Provider-Typen honoriert, die durch den OpenAI-kompatiblen
Chat-Completions-Pfad laufen (`OpenAiProvider`): openai, azure, custom,
gemini, ollama, lmstudio, openrouter (`providerSupportsEffortOptIn`).
Damit zeigen Picker und Wire-Pfad nie unterschiedliches Verhalten, auch bei
handeditierter data.json (z.B. Opt-in auf einem bedrock-Modell bleibt inert).

### Konsumenten

- Picker-Gate: `resolveEffortLevelsForPin` (pure, `chatModelDropdown.ts`),
  delegiert von `AgentSidebarView.resolveEffortLevelsForPinnedModel`.
- Request-Body: `openai.ts` validiert gegen
  `resolveEffortLevels(model, type, config.effortOptIn)`. Opted-in Modelle
  senden `reasoning_effort` (chat-completions) bzw. `reasoning: { effort }`
  (openrouter). `'auto'`/unset sendet weiterhin NICHTS (byte-identisch).

### UI (ProviderDetailModal)

Unaufdringliche Sektion "Reasoning effort" (nur für gespeicherte Provider
mit unterstütztem Typ): Liste der opted-in Modelle mit Toggle zum Entfernen
plus ein Dropdown "Enable for model" mit den Kandidaten (Picker-Rows, deren
statische Registry-Levels `[]` sind). Modelle, die statisch bereits Levels
auflösen (z.B. gpt-5 auf openai), erscheinen NICHT als Kandidaten.
Persistiert beim Save des Modals.

## Abgrenzung

- Kein Opt-in für anthropic/bedrock/github-copilot/chatgpt-oauth/kilo-gateway
  (eigene Wire-Pfade, statische Familien decken die Reasoning-Modelle ab).
- Keine Level-Anpassung pro Modell: Opted-in Modelle bekommen pauschal das
  OpenAI-Set minimal/low/medium/high.
- Kein Auto-Detect, ob der Endpoint das Feld wirklich akzeptiert; Fehlnutzung
  ist Opt-in-Entscheidung des Users, der Endpoint-Fehler wird durchgereicht.
- FIX-55-01-Verhalten (manuelle Tier-Override-Rows im Picker) bleibt unberührt;
  manuelle IDs sind Opt-in-fähig.

## Akzeptanzkriterien

1. Custom-Provider + GLM-5.2 + Opt-in + Thinking On + Modell gepinnt:
   Slider erscheint mit minimal/low/medium/high; gewählter Level landet als
   `reasoning_effort` im Request-Body.
2. Gleiches Setup mit Provider-Typ `openai` und Custom-Base-URL: identisch.
3. Ohne Opt-in: Verhalten byte-identisch zu vorher (kein Feld, kein Slider).
4. Opted-in Modell + Claude-only Level (xhigh/max, stale Override): gedroppt.
5. Statisch aufgelöste Modelle zeigen die Opt-in-Kontrolle nicht.
6. Bestehende reasoning-effort-Suite bleibt grün (Default-Preservation).

## Key Files

- `src/types/model-registry.ts` (Chokepoint + Opt-in-Helpers)
- `src/types/settings.ts` (Schema + modelToLLMProvider)
- `src/core/routing/tierResolution.ts` (providerConfigToCustomModel)
- `src/api/providers/openai.ts` (Wire-Validierung)
- `src/ui/sidebar/chatModelDropdown.ts` (resolveEffortLevelsForPin)
- `src/ui/AgentSidebarView.ts` (Delegation)
- `src/ui/settings/effortOptInSection.ts` (pure View-Logik) +
  `src/ui/settings/ProviderDetailModal.ts` (Rendering + Save)

## Tests

- `src/types/__tests__/modelEffortOptIn.test.ts` (Chokepoint-Matrix)
- `src/api/providers/__tests__/reasoning-effort.test.ts` (Wire, opted-in Fälle)
- `src/core/routing/__tests__/tierResolution*.test.ts` (Flag-Threading)
- `src/ui/sidebar/__tests__/chatModelDropdown.test.ts` (Picker-Gate)
- `src/ui/settings/__tests__/effortOptInSection.test.ts` (Kandidaten/Opted-in)
