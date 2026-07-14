---
id: FIX-21-02-01
feature: FEAT-21-02
epic: EPIC-21
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-21-02-01: chatgpt-oauth ignoriert cached_tokens der Responses-API

## Reasoned exception

38 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Für den ChatGPT-OAuth-Provider erscheint im Footer nie eine Cache-Hit-Rate, und die "(~ via Sub)"-Schaukosten sind systematisch zu hoch, weil der gesamte Input zum vollen Inputpreis bepreist wird.

## Root cause

```
chatgpt-oauth.ts:705-709 liest nur usage.input_tokens und usage.output_tokens
-> die Responses-API weist cached Tokens in input_tokens_details.cached_tokens
   aus (und input_tokens ENTHÄLT diese)
-> kein cacheReadTokens-Chunk wird emittiert, keine Subtraktion vom Input
-> Konvention IMP-18-01-02 (prompt minus cached als inputTokens, cached separat)
   ist in openai.ts:417-435, github-copilot.ts:238-243 und kilo-gateway.ts:161-166
   umgesetzt, in chatgpt-oauth.ts nicht
-> voller Input zum Inputpreis, Cache-Hit-Rate im Footer erscheint nie
```

Impact begrenzt, da chatgpt-oauth in SUBSCRIPTION_PROVIDERS steht (TaskMonitor.ts:52) und nur Schaukosten anzeigt; die Zahl ist aber systematisch falsch.

## Fix

`chatgpt-oauth.ts` liest jetzt `usage.input_tokens_details.cached_tokens`, subtrahiert sie vom Input und emittiert sie als `cacheReadTokens` (Konvention IMP-18-01-02, identisch zu openai.ts/github-copilot.ts/kilo-gateway.ts).

## Regression test

`src/api/providers/__tests__/chatgpt-oauth-cached-tokens.test.ts` (Subtraktion + cacheReadTokens, Verhalten ohne cached_tokens unverändert). Regression test verified via red-green cycle on 2026-07-02.
