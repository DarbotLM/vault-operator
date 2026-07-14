---
id: IMP-24-05-02
feature: FEAT-24-05
epic: EPIC-24
adr-refs: [ADR-90]
plan-refs: []
depends-on: []
created: 2026-07-02
---

# IMP-24-05-02: Live-Preiskatalog über OpenRouter als Best-Guess für alle Modelle

## Reasoned exception

40 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Description

Die Kostenanzeige bezieht Modellpreise künftig primär aus dem öffentlichen OpenRouter-Katalog (`/v1/models`, ohne API-Key abrufbar) statt nur aus der statischen PRICING-Tabelle. Die Tabelle bleibt als Offline- und Fallback-Quelle bestehen.

## Reason

FIX-24-05-01 hat gezeigt, dass die manuell gepflegte Tabelle bis zur Unbrauchbarkeit driftet (Opus 3x, o3 30x daneben) und die Staleness-Warnung niemanden erreicht. User-Entscheidung 2026-07-02: OpenRouter deckt alle gängigen Modelle ab (auch die via Bedrock genutzten) und taugt als Best-Guess-Näherung für alles. Live-Verifikation am 2026-07-02: Preise entsprechen exakt den offiziellen Vendor-Raten inkl. Cache-Read/Write für Anthropic/Gemini (bei OpenAI korrekt ohne Write-Rate), Sonnet 5 zeigt sogar den gültigen Intro-Preis (2/10), und der Katalog kennt Modelle jenseits jeder statischen Pflege (gpt-5.5, gpt-5.4).

## Success criteria

- [x] Für Modelle im OpenRouter-Katalog zeigt der Footer den Live-Preis (z.B. Sonnet 5 Intro 2/10 statt Sticker 3/15), auch für Bedrock-IDs (`eu.anthropic.claude-haiku-4-5-...` matcht `anthropic/claude-haiku-4.5`).
- [x] Ohne Netz / vor dem ersten Fetch verhält sich die Anzeige exakt wie heute (statische Tabelle, dann FALLBACK).
- [x] Der Katalog wird höchstens einmal pro 24h gefetcht (persistiert mit fetchedAt) und blockiert den Boot nicht.

## Scope

Nur die Preisquelle für computeCost/computeCostForBuckets. Keine Änderung an Tier-Klassifikation, Anzeige-Format oder Telemetrie-Schema. Katalog-Persistenz unter dem GlobalFS-Datenroot (`price-catalog.json`). OpenRouter-Varianten-IDs mit `:`-Suffix (`:free`, `:extended`) werden übersprungen.

## Implementation Notes

Umgesetzt 2026-07-02 (TDD red-green, 20 neue Tests). `src/core/pricing/PriceCatalogService.ts`:
`normalizeCatalogKey` (Vendor-Prefix strippen, Versions-Punkte zu Bindestrichen, `:`-Varianten skippen),
`parseOpenRouterCatalog` (per-Token zu per-1M, Cache-Raten nur wenn der Vendor sie berechnet),
`PriceCatalogService` (load aus persistiertem Snapshot, refreshIfStale mit 24h-TTL, defensiv gegen leere
Kataloge und Fetch-Fehler). `ModelPricing.getModelPrice` löst jetzt auf: exakt live, längster
Live-Substring, exakt statisch, längster statischer Substring, FALLBACK; eingehende IDs werden für den
Live-Lookup normalisiert (Bedrock- und OpenRouter-Schreibweisen matchen). Wiring in main.ts nach dem
ConversationStore (non-blocking). Persistenz: `price-catalog.json` im GlobalFS-Datenroot.
