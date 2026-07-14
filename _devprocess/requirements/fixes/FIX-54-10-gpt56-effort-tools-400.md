# FIX-54-10: gpt-5.6-Plattform-Generation 400t bei Function-Tools + reasoning_effort auf chat/completions

**Status:** Built (2026-07-14)
**Branch:** fix/gpt56-effort-tools
**Prio:** P1 (Live-Bug, vom Owner zweimal im Feld reproduziert am 2026-07-14)
**Refs:** ADR-148 (Schicht 3), FEAT-45-01, IMP-54-05b, FIX-55-03, FEAT-45-03 (Capture)

## Problem

Mit gepinntem Plattform-Modell `gpt-5.6-sol` auf dem API-Key-Provider `openai` schlägt jeder Agent-Turn fehl:

```
400 Function tools with reasoning_effort are not supported for gpt-5.6-sol
in /v1/chat/completions. To use function tools, use /v1/responses or set
reasoning_effort to 'none'.
```

Endpoint `api.openai.com/v1/chat/completions`, Handler `(openai)`. Der Task failt hart, kein Retry griff (Fehlerklasse `client`).

## Root Cause

Die neue gpt-5.6-Plattform-Generation (`gpt-5.6-sol`/`-terra`/`-luna`, vermutlich auch plain `gpt-5.6`) lehnt die Kombination Function-Tools + `reasoning_effort` auf dem chat/completions-Wire ab. OpenAI nennt zwei Auswege: die Responses API oder explizit `reasoning_effort: 'none'`. Unser statisches Effort-Familien-Gate (`gpt-5`-Prefix auf Provider `openai` in `getModelEffortLevels`, `src/types/model-registry.ts`) stuft die Modelle korrekt als effort-fähig ein, kann die neue Zusatz-Restriktion "nicht zusammen mit Tools" aber nicht kennen; `src/api/providers/openai.ts` hängt das vom User gewählte Level deshalb an jeden Request an. Der Agent-Loop sendet praktisch immer Tools.

## Kette

```
User pinnt gpt-5.6-sol + wählt Effort-Level (pin-only Slider bzw. model.reasoningEffort)
  -> /v1/models-Discovery liefert gpt-5.6-sol, statisches Gate: gpt-5-Prefix = effort-fähig
  -> openai.ts baut chat/completions-Body mit tools[] UND reasoning_effort
  -> Plattform lehnt die Kombination für die gpt-5.6-Generation ab (HTTP 400)
  -> classifyProviderError: 400 ohne bekanntes Muster -> 'client' -> nicht retryable
  -> decideLoopErrorAction: fail -> Task bricht ab, jeder Turn erneut
```

Wichtig: Es wird kein Effort gesendet, den der User nie gewählt hat. `config.reasoningEffort` kommt ausschließlich vom User (per-Modell-Setting oder per-Konversation-Pin, `applyEffortOverride` in AgentSidebarView ist pin-only und an Thinking-On gebunden); undefined sendet kein Feld. Der Bug trifft also nur User mit aktiv gewähltem Effort-Level, dann aber jeden Turn.

## Fix (ADR-148 Schicht-3-Muster: classify -> corrective one-shot retry -> learn)

Spiegelt die bestehende output-cap-400-Maschinerie:

1. **Classify** (`src/api/retry.ts`): neue Fehlerklasse `effort-tools-unsupported`. Struktureller Match statt Wortlaut-Pin: Effort-Feld (`reasoning[._\s-]?effort`) + Tools-Erwähnung (`tools?`/`function call*`) + Ablehnungs-Verb (`not supported`/`unsupported`/`incompatible`/`cannot be used|combined|set`), im status>=400-Zweig vor output-cap geprüft plus Message-Fallback ohne Status (provider-agnostisch).
2. **Corrective Retry** (`src/core/agent/loopErrorPolicy.ts`, `src/core/AgentTask.ts`): one-shot pro Task (`effortToolsRetried` in LoopState, InflightStore-persistiert), exakt das output-cap-Muster. Der Retry lernt erst das Flag und re-entert dann den Loop; kein Loop-Risiko, zweiter Treffer failt hart.
3. **Learn** (`src/core/agent/LearnedCapsStore.ts`, `src/types/model-registry.ts`): per-Modell-Flag `effortWithToolsUnsupported` in `learned-model-caps.json` (gleiches File wie Caps, neues optionales `flags`-Feld, INP-3/INP-4-Härtung gespiegelt: Proto-Guard, Entry-Cap, nur literal `true` wird kopiert). Injection via `setLearnedModelFlags` beim Boot und nach jedem Learn-Event. Flags fügen nur Restriktionen HINZU (Spiegel von "caps only lower"), kein Unlearn-Pfad.
4. **Request-Builder** (`src/api/providers/openai.ts`): Flag gesetzt UND Tools vorhanden UND gültiger User-Effort -> `reasoning_effort: 'none'` statt des User-Levels. Explizit 'none', NICHT Feld weglassen: Reasoning-Modelle haben serverseitig einen non-none-Default, Weglassen wäre nicht äquivalent (der Fehlertext nennt 'none' als akzeptierten Escape). SDK-Typ `ReasoningEffort` (openai 5.23.2) kennt 'none' noch nicht, der bestehende Record-Cast trägt es. Nur der chat/completions-Zweig konsultiert das Flag; OpenRouters `reasoning.effort` ist eine andere Wire-Surface.
5. **UX**: `console.debug` einmal pro Session pro Modell bei Suppression; beim Corrective Retry eine onText-Statuszeile im Chat (Muster der Transient-Retry-Zeile, kein i18n-Key nötig, dieselbe Konvention wie die bestehende Retry-Zeile).

## Nicht betroffen

- **ChatGPT-OAuth** verifiziert unaffected: spricht `https://chatgpt.com/backend-api/codex/responses` (Responses-Wire, `reasoning: { effort }`), also genau die Surface, die OpenAI als supported nennt; kein `reasoning_effort` auf chat/completions.
- OpenRouter-Pfad unverändert (Flag wird dort nicht konsultiert; sollte derselbe Fehler dort je auftreten, greift der one-shot Retry, failt beim zweiten Mal und der Befund wandert als eigener Fix ins Backlog).
- Anthropic/Bedrock/Copilot/Kilo-Gateway: eigene Wire-Pfade, kein chat/completions-`reasoning_effort` aus diesem Builder.

## Echter Fix (Capture)

FEAT-45-03: Responses-API-Support für den openai-Provider (Streaming, Tools, Reasoning) ist der eigentliche Fix für die gpt-5.6-Generation; Referenz-Implementierung `forked-kilocode/src/api/providers/openai-native.ts` (client.responses.create). Estimate L.

## Key Files

- `src/api/retry.ts` (Klassifikator)
- `src/core/agent/loopErrorPolicy.ts` (Policy)
- `src/core/AgentTask.ts` (Corrective-Retry-Zweig)
- `src/core/agent/LearnedCapsStore.ts` + `src/types/model-registry.ts` (Learn + Injection)
- `src/core/agent/LoopState.ts` + `src/core/agent/InflightStore.ts` (one-shot-Flag)
- `src/api/providers/openai.ts` (Suppression auf 'none')

## Tests (TDD, RED verifiziert: 18/18 failed vor Implementierung)

`src/api/providers/__tests__/effort-tools-unsupported.test.ts` (18 Cases): Klassifikation (Live-Message, 4 Wortlaut-Varianten, Message-Fallback ohne Status, 3 Negativ-Abgrenzungen inkl. output-cap-Shadowing), Policy (one-shot, fail beim zweiten Mal, unabhängig vom output-cap-Budget), Store (learn+persist+inject, Boot-Reload, Caps+Flags side-by-side, Tamper-Rejection), Builder ('none' bei Flag+Tools, User-Effort ohne Tools, Regression unflagged, byte-identisch ohne User-Effort), End-to-End-Kette (klassifizierter 400 -> corrective retry -> learn -> Folge-Request baut mit 'none').

## Nachtrag 2026-07-14: Zweiter Feldbefund, Fix unvollständig

Problem: Der korrektive Retry lief, aber der zweite Request scheiterte identisch.
Root Cause: Die Unterdrückung war an effortValid gekoppelt, griff also nur bei explizit gewähltem User-Effort. Ohne gewählten Effort senden wir kein Feld, der Server wendet für Reasoning-Modelle seinen eigenen non-none Default an und lehnt mit derselben Meldung ab.
Kette: kein User-Effort -> effortValid=false -> suppressEffortForTools=false -> Retry-Request feldlos wie zuvor -> Server-Default-Effort -> identischer 400 -> Retry-Budget verbraucht -> Task-Abbruch.
Fix: suppressEffortForTools von effortValid entkoppelt; bei gesetztem Flag und vorhandenen Tools wird IMMER das explizite 'none' gesendet, unabhängig vom User-Effort. Tests angepasst (der alte "byte-identical ohne User-Effort"-Test kodierte die falsche Annahme) plus zwei neue Regressions-Tests für ungeflaggte Modelle und den tool-losen Fall.
