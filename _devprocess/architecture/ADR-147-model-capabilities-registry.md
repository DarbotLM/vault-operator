# ADR-147: Einheitliche ModelCapabilities-Registry

> **Status**: Proposed
> **Datum**: 2026-07-02
> **Epic**: EPIC-41
> **Items**: IMP-41-02-04
> **Bezug**: ADR-111 (Cache-Capability-Tabelle, wird generalisiert)

## Kontext

Modell-Fähigkeiten sind über vier Orte verstreut (capabilities.ts nur Cache-Style; model-registry.ts Temperature/Effort/Thinking/Window; Provider-Klassen Vision; ModelTierClassifier eigene Pattern). Jedes neue Modell erfordert Änderungen an mehreren Stellen. Die Drift-Historie des Projekts (TOOL_GROUP_MAP, TOOL_METADATA) zeigt: verstreute Tabellen driften zuverlässig.

## Entscheidung

Eine Registry `getModelCapabilities(providerType, modelId): ModelCapabilities` als neues Modul im API-Layer (konkreter Pfad in IMP-41-02-04) nach dem bewährten Glob-Tabellen-Muster von ADR-111 (erster Match gewinnt, konservativer Fallback). Felder: cacheStyle, supportsTemperature, supportsVision, thinkingShape, effortLevels, contextWindow, maxOutputTokens, supportsParallelToolCalls. Bestehende Einzel-Helper bleiben als Delegates (kein Big-Bang an ~30 Call-Sites). Ein Invarianten-Test pinnt die Parität zwischen Registry und Legacy-Helpern. Live-Discovery (OpenRouter) darf numerische Felder überschreiben, Flags bleiben statisch.

## Alternativen

- **A: Status quo (verstreute Helper).** Contra: Drift, Mehrfach-Pflege pro Modell. Verworfen.
- **B: Capabilities live vom Provider abfragen.** Pro: keine Pflege. Contra: nur OpenRouter liefert brauchbare Metadaten; Anthropic/Bedrock nicht; offline kaputt. Teilübernahme: numerische Overrides aus Discovery.
- **C: Capabilities in ModelPricing integrieren.** Contra: Pricing hat eigene Update-Kadenz (Live-Katalog 24h) und eigene Pflege-Regel; Vermischung schafft neue Kopplung. Verworfen.
- **D (gewählt): eigene Glob-Registry mit Delegates und Paritäts-Test.**

## Konsequenzen

- Ein neues Modell = ein Tabellen-Eintrag; der Paritäts-Test erzwingt Konsistenz.
- Die Wire-Adapter (ADR-150) erhalten mit `caps` einen einzigen Parameter statt verstreuter Lookups.
- ADR-111 wird zur Teilmenge dieser Registry (Amendment-Vermerk dort).
- Risiko: Fallback zu konservativ für exotische Modelle; Gegenmaßnahme ist das Debug-Log beim Fallback-Treffer.
