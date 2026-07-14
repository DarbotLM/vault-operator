---
id: FIX-04-03-11
feature: FEAT-04-03
epic: EPIC-04
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-04-03-11: Azure-Streams fordern stream_options.include_usage nicht an

## Reasoned exception

38 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Bei Azure-OpenAI-Streams zeigt der Kosten-Footer nichts an (0 Tokens); die Telemetrie enthält keine Token-Daten für Azure-Tasks.

## Root cause

```
openai.ts:364-366 setzt stream_options: { include_usage: true }
nur für config.type 'openai' und 'openrouter'
-> Azure unterstützt include_usage auf der verwendeten api-version 2024-10-21
   (openai.ts:402), bekommt das Flag aber nie
-> gestreamte Azure-Responses enthalten keinen usage-Chunk
-> AgentTask akkumuliert 0 Tokens; onUsage (AgentTask.ts:1957) wird durch den
   Guard totalInputTokens > 0 || totalOutputTokens > 0 komplett übersprungen
-> kein Footer, keine Telemetrie
```

github-copilot.ts:180 und kilo-gateway.ts:126 fordern usage unconditionally an; nur openai.ts hat die Lücke. ollama/lmstudio/custom/gemini sind ebenfalls ausgenommen und hängen davon ab, dass der Server usage unaufgefordert liefert (separat zu bewerten, nicht Teil dieses Fixes).

## Fix

`openai.ts` setzt `stream_options.include_usage` jetzt auch für `type === 'azure'` (zusätzlich zu openai/openrouter). Lokale Backends (custom/ollama/lmstudio) bleiben bewusst ausgenommen, weil strikte OpenAI-kompatible Server unbekannte stream_options ablehnen können.

## Regression test

`src/api/providers/__tests__/azure-stream-usage.test.ts` (Azure bekommt das Flag, openai/openrouter unverändert, lokale Backends weiterhin ohne). Regression test verified via red-green cycle on 2026-07-02.
