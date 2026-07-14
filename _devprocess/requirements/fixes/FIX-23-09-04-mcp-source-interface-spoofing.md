# FIX-23-09-04: MCP source_interface ist client-waehlbar (Source-Isolation-Spoof)

> **Item**: FIX-23-09-04
> **Epic**: EPIC-23
> **Refs**: FIX-23-09-01, Codex-Audit 2026-07-14 H-1
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Schwere**: Low-Medium (Codex sagte High; adversarial korrigiert)
> **Created**: 2026-07-14

## Symptom

Ein externer MCP-Client (Bearer-Token, lokal oder ueber den Cloudflare-Relay) kann in seinen Tool-Argumenten `source_interface` frei setzen. Mit `source_interface="obsilo"` liefert `get_context` persoenliches Memory (user-profile, projects, patterns, soul), die Skill-Liste und die User-Rules aus, auch wenn der Nutzer die strikte Quellen-Isolation eingeschaltet hat.

## Root Cause

Die Quellen-Identitaet wird ausschliesslich aus dem Client-Argument abgeleitet, nirgends aus Session, Transport oder Token:

- `get_context` liest `args.source_interface` roh (`src/mcp/tools/getContext.ts:24`), ebenso `recallMemory.ts:39` und `searchHistory.ts:35`.
- Es gibt genau EINEN geteilten Token je Transport (`McpBridge.ts:213` lokal; ein globaler Relay-Token), keine Bindung Client -> Identitaet.
- Keine Schema-Validierung mit `additionalProperties:false`; `get_context` deklariert `source_interface` nicht einmal im inputSchema (`toolDefinitions.ts:38`), liest es aber.
- `strictMode = strictSourceIsolation && sourceInterface !== 'obsilo'` (`getContext.ts:27`). Der Wert `'obsilo'` ist der plugin-interne Trust-Anker (die echte Sidebar), deaktiviert also `strictMode` und schaltet den vollen Memory-Pfad frei.

## Warum nicht High

- Der Angreifer braucht den geteilten Bearer-Token. Wer ihn hat, kann ohnehin den ganzen Vault ueber `search_vault`/`read_notes` lesen, eine weit groessere Datenmenge als die Memory-Facts. Die Isolation ist keine Grenze zwischen Sicherheitsprinzipalen, sondern eine Feinsteuerung von Quell-Labels innerhalb derselben Trust-Zone.
- `strictSourceIsolation` ist Default AUS (`SourceInterface.ts:82`). Ohne die aktiv eingeschaltete Funktion existiert gar keine Isolation.
- Der reale, nicht widerlegbare Kern: der Settings-Text verspricht eine Connector-Trennung ("prevent the ChatGPT or Perplexity connectors from reading facts that came from claude"), die per `source_interface`-Spoof umgehbar ist. Das ist eine gebrochene Zusage einer aktiv eingeschalteten Privacy-Funktion (A01/CWE-863), aber Low-Medium.

## Fix

1. An der MCP-Grenze den Client-Wert `'obsilo'` grundsaetzlich ablehnen und auf `'unknown'` mappen, transport-unabhaengig, in `getContext`, `recallMemory`, `searchHistory` (bzw. zentral vor `validateSourceInterface`). Damit wird `strictMode` fuer jeden externen Caller `true`, das persoenliche Memory bleibt ausgeblendet, und die `obsilo`-History-/Fact-Partition ist nicht mehr ueber ein frei gewaehltes Label erreichbar.
2. Zusaetzliche, nicht deklarierte Schemafelder ablehnen bzw. `source_interface` in `get_context` nur noch aus der serverseitig bestimmten Identitaet ableiten.
3. Dieselbe Regel auf indirekte Reads anwenden, die heute `source_interface` konsumieren.

Auch die Write-Seite (Codex re-review): `sync_session` und `save_to_memory` coercen `'obsilo'` jetzt ebenfalls (sonst haette ein externer Client eine Konversation/einen Fakt als `obsilo` in die vertrauenswuerdige Partition getaggt; `sync_session` laeuft im ungated History-Block).

## Bekannte Grenze (dokumentiert, braucht eigenes Feature)

Der Fix schliesst den `'obsilo'`-Anker, weil der nie ein legitimer externer Wert ist (die echte Sidebar geht nicht ueber MCP). Die **anderen** persoenlichen Anker `'claude-ai'` und `'claude-code'` bleiben aber frei behauptbar, weil sie legitime externe Connector-Werte SIND (der claude.ai-Connector taggt seine Konversationen als `claude-ai`). Ein blanker Reject wuerde den legitimen Cross-Surface-Connector brechen. Unter dem heutigen **Shared-Token**-Design (ein `mcpServerToken` fuer alle Connectoren, keine Per-Connector-Identitaet) kann ein family-shared oder prompt-injizierter ChatGPT/Perplexity-Connector daher weiterhin `source_interface="claude-ai"` behaupten und bei aktivem `strictSourceIsolation` die Claude-Memory-/History-Partition lesen. `strictSourceIsolation` ist damit **best-effort**, nicht wasserdicht.

**Wurzel-Loesung (eigenes Feature, nicht Teil dieses Fixes):** ein Token pro Connector, dann leitet der Server `source_interface` aus dem praesentierten Token ab statt aus dem Argument. Das entwertet den Spoofing-Vektor fuer ALLE Anker vollstaendig. Bis dahin sollte der Settings-Text von `strictSourceIsolation` die best-effort-Natur nennen.

## Regression tests

`src/mcp/tools/__tests__/sourceInterfaceBoundary.test.ts`: `get_context` mit `source_interface="obsilo"` von einem externen Caller liefert KEIN persoenliches Memory (strictMode aktiv); `recall_memory`/`search_history` mit gespooftem Label liefern nicht die obsilo-Partition; ein unbekanntes Zusatzfeld wird ignoriert/abgelehnt.

## Kontext

Codex-Audit 2026-07-14 H-1, adversarialer Refute-Pruefer 2026-07-14 (PARTIALLY CONFIRMED, Schwere High -> Low-Medium). Verwandt: FIX-23-09-01 (MCP indirect prompt injection + soul.md leak), FIX-23-09-06 (Memory in den System-Prompt).
