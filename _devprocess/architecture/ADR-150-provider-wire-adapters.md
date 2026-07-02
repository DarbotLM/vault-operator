# ADR-150: Provider-Wire-Adapter (MessageConverter-Interface)

> **Status**: Proposed
> **Datum**: 2026-07-02
> **Epic**: EPIC-41
> **Items**: IMP-41-03-03
> **Bezug**: ADR-147 (caps als Adapter-Input), REF-06 (openaiShapeUserBlocks-Konsolidierung)

## Kontext

Sechs Provider-Klassen übersetzen je ihr komplettes Wire-Format selbst (~200-700 Zeilen); ein neuer Provider kostet ~600 Zeilen, obwohl real nur vier Wire-Formate existieren (Anthropic-Blocks, OpenAI-Chat, Bedrock-Converse, OpenAI-Responses). Teile sind konsolidiert (toolCallFlush, openaiShapeUserBlocks, truncatedToolInputError), aber ohne durchgängiges Muster; Effort/Thinking/Cache-Quirks sind je Provider dupliziert.

## Entscheidung

Ein `WireAdapter`-Interface (convertMessages, convertTools, applyGenerationParams, applyCacheMarkers, parseStream) mit vier Implementierungen unter `src/api/adapters/`. Provider-Klassen behalten Auth/Endpoint/Quirks und wählen ihren Adapter; Ziel <200 Zeilen pro Provider. Migration provider-weise mit Golden-File-Tests (Request-Payload-Snapshots vor der Extraktion, byte-identisch danach).

## Alternativen

- **A: Status quo mit punktuellen Shared-Helpers.** Contra: Quirk-Duplikation wächst mit jedem Modell-Feature (Effort-Formate, Thinking-Shapes). Verworfen.
- **B: LiteLLM-artige externe Abstraktion vendoren.** Contra: Bundle, Python-Ökosystem-Ausrichtung, Review-Bot. Verworfen.
- **C: Ein einziges internes Format + ein Über-Adapter.** Contra: die vier Formate unterscheiden sich strukturell (Blocks vs. flaches Chat vs. Converse vs. Responses-Events); ein Über-Adapter würde zum if-else-Monster. Verworfen.
- **D (gewählt): vier explizite Adapter hinter schmalem Interface.**

## Konsequenzen

- Neuer Provider = Auth + Adapter-Wahl (~100-200 Zeilen); Proof-Stub im Item enthalten.
- Golden-File-Suite wird dauerhafte Regressionsversicherung für Wire-Formate.
- Adapter konsumieren ModelCapabilities (ADR-147) statt eigener Lookups.
- Risiko: Golden-Files veralten bei bewussten Format-Änderungen; Pflege-Regel: Golden-Update nur mit begründetem Commit.
