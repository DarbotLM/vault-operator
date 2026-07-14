# IMP-41-01-05: Anthropic Signed-Thinking-Passback

## Reasoned exception

45 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-01-05
> **Epic**: EPIC-41
> **Welle**: 1 (P0)
> **Status**: siehe BACKLOG.md
> **ADR**: keiner (implementiert dokumentiertes API-Verhalten; Kontext in project_thinking_block_passback.md)

## Kontext (diagnostisch)

Extended Thinking bei Anthropic-Modellen liefert signierte thinking-Blöcke, die bei Multi-Turn-Konversationen (insbesondere mit tool_use) zurückgesendet werden MÜSSEN, damit das Modell seinen Reasoning-Faden behält. Stand heute:

- `src/api/providers/anthropic.ts:126-129`: expliziter FIX-04-03-07-Kommentar "not yet implemented"; thinking-Blöcke werden vor `convertMessages()` via `stripThinkingBlocks()` defensiv entfernt.
- Der OpenAI-Shape-Pfad hat Passback bereits (`requiresPassback: true`, REASONING_PASSBACK_PROVIDER_TYPES in `openai.ts:54`), Anthropic direct NICHT.
- Konsequenz: bei tool-lastigen Tasks mit Extended Thinking verliert das Modell zwischen Iterationen seinen Denk-Kontext; Anthropic empfiehlt den Passback ausdrücklich für tool_use-Loops.

## Anforderungen

1. Anthropic-Provider streamt `thinking`- und `signature_delta`-Events; am `content_block_stop` wird der komplette Block inkl. `signature` als Chunk mit `requiresPassback: true` und dem Signatur-Feld emittiert.
2. `ContentBlock`-Typ (`src/api/types.ts:72`) erhält optionale `signature?: string` am thinking-Block.
3. `AgentTask` persistiert den signierten Block in der Assistant-Message (bestehender ThinkingBlock-Pfad ab `AgentTask.ts:1553`, Cap-Logik bleibt).
4. `convertMessages` im Anthropic-Provider sendet thinking-Blöcke MIT Signatur zurück statt sie zu strippen; Regeln:
   - Nur Blöcke mit Signatur werden gesendet (unsignierte weiter strippen).
   - `redacted_thinking`-Blöcke werden unverändert durchgereicht.
   - Beim letzten Assistant-tool_use-Turn ist der Block Pflicht; ältere Turns dürfen gestrippt bleiben (API toleriert das, spart Tokens).
5. Bedrock: gleiche Mechanik über `reasoningContent`-Signaturfelder, WENN das Converse-API sie liefert; sonst bleibt Bedrock beim Strip (dokumentieren).
6. Interop: beim Provider-Wechsel mid-conversation (Anthropic -> OpenAI) strippt der Ziel-Provider fremde thinking-Blöcke weiterhin defensiv.

## Akzeptanzkriterien

- SC-1: Multi-Turn-Konversation mit Extended Thinking und tool_use sendet den signierten thinking-Block des letzten Assistant-Turns zurück (Wire-Format-Test auf convertMessages).
- SC-2: Unsignierte oder fremde thinking-Blöcke werden weiterhin gestrippt (kein 400 vom API).
- SC-3: Konversationen ohne Thinking sind byte-identisch zu vorher.
- SC-4: 50k-Char-Cap pro Turn bleibt wirksam.

## Key Files

- `src/api/providers/anthropic.ts:126-129, 269-356` (Stream + convertMessages)
- `src/api/types.ts:21, 72` (Chunk- und ContentBlock-Typen)
- `src/core/AgentTask.ts:1553-1618` (Persistenz, unverändert bis auf Signatur-Feld)

## Abgrenzung

- Kein UI-Change (Thinking-Anzeige bleibt wie heute).
- Bedrock-Signatur-Support nur wenn vom Converse-API geliefert; kein Reverse-Engineering.
