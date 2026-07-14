# FIX-04-03-12: Claude-5-Generation fehlt in den Sampling/Thinking-Capability-Checks

## Reasoned exception

59 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: FIX-04-03-12
> **Feature**: FEAT-04-03
> **Epic**: EPIC-04
> **Priorität**: P0 (Live-Incident)
> **Status**: siehe BACKLOG.md
> **Entdeckt**: 2026-07-02 (Live-Test während EPIC-41-Session)
> **Bezug**: FIX-04-03-02 (Ursprung der temperature-Registry), IMP-41-02-04 (strukturelle Lösung)

## Problem

Erster Send auf Bedrock mit `global.anthropic.claude-sonnet-5` (Cross-Region Global Profile) stirbt sofort:

```
ValidationException: The model returned the following errors:
`temperature` is deprecated for this model. (HTTP 400)
```

Der Task bricht ab, bevor ein einziges Token gestreamt wurde.

## Root Cause

`modelSupportsTemperature()` in `src/types/model-registry.ts:291` kennt drei Ausnahme-Familien (Opus 4.7+, Fable/Mythos, GPT-5), aber KEINE Regel für die Claude-5-Generation. Der String `sonnet-5` kam im gesamten Registry-Modul nicht vor.

## Kette

```
User sendet -> BedrockProvider.createMessage
  -> modelSupportsTemperature('global.anthropic.claude-sonnet-5')
  -> normalizeModelId strippt 'global.anthropic.' korrekt -> 'claude-sonnet-5'
  -> keine Regex matcht -> true
  -> temperature: 0.2 landet im Converse-Request
  -> Bedrock 400 ValidationException
  -> classifyProviderError: 'client' (nicht retryable, korrekt)
  -> Task-Fail beim ersten Turn
```

Gleiche Lücke in `modelUsesBudgetTokensThinking()` (`model-registry.ts:320`): mit aktiviertem Extended Thinking wäre der nächste 400 gekommen (`budget_tokens` statt `adaptive`).

## Fix

Generations-Regex in BEIDEN Funktionen:

```
/^claude-[a-z]+-(?:[5-9]|\d\d+)\b/
```

Deckt `claude-sonnet-5`, `claude-opus-5`, `claude-haiku-5`, Snapshots (`claude-sonnet-5-20260929`) und künftige 6er-Generationen. Gepunktete Minors wie `claude-haiku-4-5` (Major 4) und `claude-3-5-sonnet` (kein `[a-z]+` nach `claude-`) bleiben unberührt.

## Verifikation

- 7 neue Tests in `src/types/__tests__/model-registry.test.ts` (red-green): Sonnet 5 bare + Bedrock-global + OpenRouter-Alias, künftige 5+-Member, Guards für haiku-4-5/3-5-sonnet/sonnet-4-5, Thinking-Shape-Parität.
- Suite auf Baseline (3758 passed, 11 bekannte Bedrock-Failures unverändert), tsc clean, Build+Deploy clean.
- Live-Re-Test durch User: ausstehend (Obsidian reload, Send auf Sonnet 5/Bedrock).

## Strukturelle Wurzel

Verstreute Capability-Checks ohne Single Source (vierter Vorfall dieser Klasse nach TOOL_GROUP_MAP-, TOOL_METADATA- und WRITABLE_PATHS-Drift). Die strukturelle Lösung ist IMP-41-02-04 (einheitliche ModelCapabilities-Registry mit Paritäts-Invariantentest), geplant in EPIC-41 Welle 2.
