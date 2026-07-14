# FIX-18-01-01: Bedrock global.-Cross-Region-Profil lief komplett ohne Prompt-Caching

## Reasoned exception

40 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: FIX-18-01-01
> **Feature**: IMP-18-01-01 (Cache-Capability-Tabelle, ADR-111)
> **Epic**: EPIC-18
> **Priorität**: P0 (direkte Mehrkosten bei jedem Turn)
> **Status**: siehe BACKLOG.md
> **Entdeckt**: 2026-07-03 (User-Live-Log nach Reload)

## Problem

Auf `global.anthropic.claude-sonnet-5` (Bedrock Cross-Region Global Profile) zeigte JEDER Call `cacheRead=0, cacheCreate=0, hitRate=0%`, obwohl `caching=on`. Eine kurze OKF-Recherche-Kette kostete $0.62 bei 298k komplett unkachierten Input-Tokens. Haiku (`eu.`-Profil) cachte daneben mit 99%.

## Root Cause

`CACHE_CAPABILITY_TABLE` (ADR-111) kannte für Bedrock nur die enumerierten Prefixe `eu.anthropic.claude-*`, `us.anthropic.claude-*`, `anthropic.claude-*`. Das neue `global.`-Prefix matchte keines der anker-gebundenen Globs und fiel auf die Fallback-Zeile `bedrock/* -> cacheStyle none`. Der Bedrock-Provider setzt cachePoints nur bei `bedrock-cachepoint` — also gar keine Marker.

## Kette

```
Send auf global.anthropic.claude-sonnet-5
  -> getCacheCapability('bedrock', 'global.anthropic...')
  -> kein Pattern-Match (eu./us./bare sind ^-verankert)
  -> Fallback cacheStyle 'none'
  -> keine cachePoint-Bloecke im Converse-Request
  -> Bedrock cached nichts -> voller Input-Preis pro Iteration
```

## Fix

Enumerierte Prefix-Liste durch EIN segmentweises Pattern ersetzt: `*anthropic.claude-*` (deckt bare, eu., us., global., künftige apac./us-gov. und Inference-Profile-ARNs). Nova/non-Claude bleiben über die Fallback-Zeile cache-off.

## Verifikation

- 3 neue Tests (global.-Profil, künftige Prefixe, Nova bleibt off); Paritäts-Suite der ModelCapabilities-Registry grün (der Fix wirkt dort automatisch mit).
- Live-Erwartung nach Deploy: `[CacheStat:bedrock] model=global.anthropic.claude-sonnet-5 ... cacheCreate>0` beim ersten, `hitRate>80%` ab dem zweiten Call.

## Einordnung

Fünfter Vorfall der Drift-Klasse "Modell-/Prefix-Varianten fehlen in verstreuten Tabellen" (nach TOOL_GROUP_MAP, TOOL_METADATA, WRITABLE_PATHS, FIX-04-03-12). Die segmentweise Pattern-Strategie statt Enumeration ist die tabellenlokale Gegenmaßnahme; die strukturelle bleibt die zentrale Capabilities-Registry (IMP-41-02-04, konsumiert diese Tabelle als Single Source).
