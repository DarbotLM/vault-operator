# FIX-44-57: MCP-Schreibsperre laesst persistierende Session-Tools durch

> **Item**: FIX-44-57
> **Epic**: EPIC-44
> **Refs**: ADR-153, FIX-44-47, FIX-44-26
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Schwere**: Medium (Codex sagte High; adversarial korrigiert)
> **Created**: 2026-07-14

## Symptom

Bei `mcpAllowWriteTools=false` (Default) verspricht die UI externen MCP-Clients Lese-, aber keinen Schreibzugriff (`en.ts:2332` "Off by default: external clients can read but not write"). Trotzdem koennen `sync_session` und `save_conversation` Langzeitgedaechtnis, Semantic Index und Recipe-Lernen persistent veraendern. Ein Client mit Bearer-Token kann so Facts, Session-Summaries und den Suchindex vergiften und ungefragt Modell-Kosten fuer die Extraktion ausloesen.

## Root Cause

Der Dispatcher-Gate blockt nur `effect === 'write'` (`src/mcp/tools/index.ts:262`). Die Effektklasse `session` ist per Definition ungated (`src/mcp/types.ts:64`, "persists only the caller's own conversation-history / session bookkeeping ... Ungated by design"). Diese Invariante halten die Handler aber nicht ein:

- `syncSession.ts:126` schreibt `memoryService.writeSessionSummary` (INSERT in `memory.db`), `:131` indexiert semantisch, `:140` legt eine Episode an und stoesst `recipePromotionService.checkForPromotion` an.
- `saveConversation.ts:187` (create) und `:281` (append) enqueuen bei `syncMode='auto'` eine Memory-Extraktion. Default fuer `claude-ai`/`claude-code` ist `'global'` -> `defaultSyncMode:'auto'` (`SourceInterface.ts:71`), `memory.enabled` ist `true`. Der `SingleCallProcessor` schreibt daraus Facts in den FactStore (`SingleCallProcessor.ts:157`).

Die Asymmetrie: `save_to_memory` ist ausdruecklich als `write` gated (FIX-44-26), `save_conversation` erreicht denselben Store ueber die Auto-Extraktion offen. Die direkte Tuer ist zu, die Hintertuer offen.

## Nicht Teil des Findings (Audit-Korrekturen)

- `close_conversation` schreibt nichts Persistentes (`closeConversation.ts:34`, nur In-Memory-Session-Bookkeeping). Gehoert nicht in das Finding.
- History-Vergiftung ist kein Zugewinn gegenueber dem Baseline: der Dispatcher trackt ohnehin jeden Tool-Call in den ConversationStore. Die Session-Tools erhoehen nur Volumen/Glaubwuerdigkeit.

## Warum nicht High

Kein Vault-CUD (`write_vault` bleibt gesperrt), keine Codeausfuehrung, keine Rechteausweitung. Schaden ist persistente Integritaets-Vergiftung von Memory/Index/Recipes, die spaeter als vertrauenswuerdiges PERSISTENT MEMORY in den System-Prompt zurueckfliesst (persistente indirekte Prompt-Injection, LLM08) plus ungefragte Modell-Kosten. Neue Conversations tauchen fuer den Nutzer sichtbar in der History-Sidebar auf.

## Fix

Nicht die Tools auf `write` umflaggen (das killt den Connector-Zweck, Conversations von claude.ai in die History zu sichern). Stattdessen die Invariante der Klasse `session` wiederherstellen, indem die Nicht-History-Seiteneffekte an den Toggle gehen:

1. `syncSession.ts`: `memoryService.writeSessionSummary`, `semanticIndex.indexSessionSummary` und `episodicExtractor.recordEpisode`/`recipePromotionService` hinter `plugin.settings.mcpAllowWriteTools` legen. Ohne Toggle schreibt `sync_session` nur noch ConversationStore-Rows (das, was der Dispatcher ohnehin schreibt).
2. `saveConversation.ts`: bei `!mcpAllowWriteTools` den `syncMode` auf `'manual'` und `syncState` auf `'pending'` zwingen. Die Extraktion entfaellt, die Conversation landet trotzdem in der Sidebar, der Nutzer bestaetigt sie ueber den bestehenden Manual-Pfad (Star / mark_for_memory), der fuer chatgpt/perplexity ohnehin Standard ist.
3. `src/mcp/types.ts` Doku und `mcpToolEffects.test.ts` nachziehen: Kontrakt-Test, der bei `mcpAllowWriteTools=false` sicherstellt, dass `handleSyncSession` weder MemoryService noch SemanticIndex noch EpisodicExtractor anfasst und `handleSaveConversation` nicht enqueuet.
4. `en.ts:2332` plus 8 Sprachpakete korrigieren: Toggle-off erlaubt Lesen und das Ablegen von Conversations in der History, aber keine Vault-Dateien und kein Langzeitgedaechtnis.

## Regression tests

`src/mcp/__tests__/mcpToolEffects.test.ts` (Kontrakt: session-Seiteneffekte bei Gate-off unterdrueckt) und `src/mcp/tools/__tests__/sessionWriteGate.test.ts` (sync_session/save_conversation bei Toggle off schreiben nur ConversationStore, keine Extraktion; bei Toggle on voller Pfad).

## Kontext

Codex-Audit 2026-07-14 H-2, adversarialer Refute-Pruefer (PARTIALLY CONFIRMED, High -> Medium). Verwandt: FIX-44-47 (Effekt-Registry fail-closed), FIX-44-26 (save_to_memory/update_memory gated), FIX-23-09-06 (Memory in den System-Prompt).
