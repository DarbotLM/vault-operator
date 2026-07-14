# IMP-41-03-03: Provider-Adapter-Layer (MessageConverter-Interface)

## Reasoned exception

46 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-03-03
> **Epic**: EPIC-41
> **Welle**: 3 (P2)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-150
> **Depends-on**: IMP-41-02-04 (Capabilities speisen die Adapter)

## Kontext (diagnostisch)

Ein neuer Provider kostet heute ~600 Zeilen `createMessage`, weil jede Provider-Klasse ihr komplettes Wire-Format selbst übersetzt: Message-Konvertierung, Tool-Schema-Mapping, Effort/Thinking-Quirks, Cache-Marker, Stream-Parsing. Teile sind bereits konsolidiert (`openaiShapeUserBlocks.ts` REF-06, `toolCallFlush.ts`, `truncatedToolInputError`), aber es gibt kein durchgängiges Adapter-Muster. Real existieren nur VIER Wire-Formate: Anthropic-Blocks, OpenAI-Chat-Completions, Bedrock-Converse, OpenAI-Responses (chatgpt-oauth).

## Anforderungen

1. Interface `WireAdapter` in `src/api/adapters/types.ts`:
   ```ts
   interface WireAdapter {
     convertMessages(system, msgs, caps): unknown;
     convertTools(tools, caps): unknown;
     applyGenerationParams(req, params, caps): void;  // temperature, effort, thinking
     applyCacheMarkers(req, caps): void;
     parseStream(raw): AsyncIterable<ApiStreamChunk>;
   }
   ```
2. Vier Adapter-Implementierungen unter `src/api/adapters/` (anthropic-blocks, openai-chat, bedrock-converse, openai-responses), extrahiert aus den bestehenden Provider-Klassen. Bestehende Shared-Helpers (toolCallFlush, openaiShapeUserBlocks) wandern hinein.
3. Provider-Klassen schrumpfen auf: Auth/Endpoint/Headers, Adapter-Auswahl, Provider-Quirks (z.B. Copilot-Token-Refresh). Ziel <200 Zeilen pro Provider.
4. Migration inkrementell: ein Provider pro Schritt, Wire-Format-Snapshot-Tests VOR der Extraktion (Request-Payload-Golden-Files), byte-identische Payloads nachher.
5. Kein Verhaltens-Delta; reines Refactoring mit Golden-File-Absicherung.

## Akzeptanzkriterien

- SC-1: Golden-File-Tests: identische Request-Payloads vor/nach Migration für alle 6 Provider über repräsentative Fixtures (Text, Tools, Vision, Thinking, Cache-Marker).
- SC-2: Jede Provider-Klasse <200 Zeilen (ohne Adapter).
- SC-3: Ein Test-Provider "openrouter-direct" ist mit <100 neuen Zeilen (Auth + Adapter-Wahl) lauffähig (Proof für das 200-Zeilen-Ziel).
- SC-4: Bestehende Provider-Tests bleiben grün.

## Key Files

- `src/api/adapters/` (neu, 4 Adapter + types)
- `src/api/providers/*.ts` (Rückbau)

## Abgrenzung

- Kein LiteLLM-Vendoring; eigene, schmale Abstraktion.
- Keine neuen Provider in diesem Item (nur der Proof-Stub).
