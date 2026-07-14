# IMP-41-02-04: Einheitliche ModelCapabilities-Registry

## Reasoned exception

56 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-02-04
> **Epic**: EPIC-41
> **Welle**: 2 (P1)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-147

## Kontext (diagnostisch)

Modell-Fähigkeiten sind über mindestens vier Orte verstreut:

- `src/api/capabilities.ts`: NUR Cache-Style (anthropic-ephemeral, bedrock-cachepoint, ...), tabellarisch per Glob.
- `src/types/model-registry.ts`: `modelSupportsTemperature()`, `getModelEffortLevels()`, `getModelEffortSupport()`, `modelUsesBudgetTokensThinking()`, `getModelContextWindow()`, `resolveOutputBudget()`.
- Provider-Klassen: Vision-Konvertierung je ein Zweig in jedem `convertMessages()`; `supportsTools/supportsStreaming` hardgecodet.
- `ModelTierClassifier` (Routing): eigene Pattern-Banken.

Jedes neue Modell (Claude 5, GPT-6, ...) und jedes neue Feature-Flag (parallel-tool-calls, JSON-mode) erfordert Änderungen an mehreren Stellen; Drift ist vorprogrammiert (vgl. TOOL_GROUP_MAP-Drift-Historie).

## Anforderungen

1. Neues Modul `src/api/modelCapabilities.ts` mit EINEM Interface:
   ```ts
   interface ModelCapabilities {
     cacheStyle: CacheStyle;              // aus capabilities.ts
     supportsTemperature: boolean;
     supportsVision: boolean;
     thinkingShape: 'adaptive' | 'budget-tokens' | 'none';
     effortLevels: string[];              // [] = kein Effort-Support
     contextWindow: number;
     maxOutputTokens: number;
     supportsParallelToolCalls: boolean;
   }
   ```
2. Eine Lookup-Funktion `getModelCapabilities(providerType, modelId): ModelCapabilities`, implementiert als Glob-Tabelle (erster Match gewinnt, konservativer Fallback) nach dem bewährten Muster von `CACHE_CAPABILITY_TABLE`.
3. Die bestehenden Einzel-Helper (`modelSupportsTemperature`, `getCacheCapability`, ...) bleiben als dünne Delegates erhalten (kein Big-Bang an den ~30 Call-Sites); neue Consumer nutzen direkt die Registry.
4. Drift-Schutz: Vitest-Invarianten-Test, der prüft, dass jede Zeile der Legacy-Tabellen ein konsistentes Registry-Ergebnis liefert (Temperature/Cache/Effort-Parität).
5. Live-Discovery-Erweiterung: von OpenRouter gemeldete `context_length`/`max_completion_tokens` überschreiben die statischen Werte (bestehender ModelDiscovery-Pfad), Capability-Flags bleiben statisch.

## Akzeptanzkriterien

- SC-1: `getModelCapabilities('anthropic', 'claude-opus-4-7')` liefert konsistente Werte zu allen heutigen Einzel-Helpern (Paritäts-Test über die komplette Modell-Tabelle).
- SC-2: Unbekanntes Modell liefert konservativen Fallback (kein Cache, keine Effort-Levels, temperature true, 128k window).
- SC-3: Ein neues Modell erfordert genau EINEN Tabellen-Eintrag (Test: Eintrag hinzufügen, alle Helper konsistent).
- SC-4: Bestehende Tests bleiben grün (Delegates verhalten sich identisch).

## Key Files

- `src/api/modelCapabilities.ts` (neu)
- `src/api/capabilities.ts` (delegiert)
- `src/types/model-registry.ts` (delegiert)

## Abgrenzung

- ModelTierClassifier (Routing-Zuordnung fast/mid/flagship) bleibt eigenständig; Tier ist eine Routing-Policy, keine Modell-Fähigkeit.
- Pricing bleibt in ModelPricing (eigene Pflege-Regel).
