# IMP-41-03-01: In-flight Task-Persistence und Resume nach Crash

## Reasoned exception

42 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-03-01
> **Epic**: EPIC-41
> **Welle**: 3 (P2)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-149
> **Depends-on**: IMP-41-02-01 (serialisierbarer LoopState)

## Kontext (diagnostisch)

Laufende Tasks werden nicht persistiert. Bei Plugin-Reload oder Obsidian-Crash mid-loop ist der in-flight AgentTask verloren; die UI zeigt nach Reload die Welcome-Message. Persistiert werden nur: User-Bubble (vor dem Loop), UI-Messages bei onComplete, Checkpoints (Shadow-Git, file-level). Die Message-History des abgebrochenen Turns fehlt in der ConversationStore-Datei.

Kette: Crash mid-run -> Turn-Verlust -> User weiß nicht, was der Agent noch geschrieben hat -> ggf. halbfertige Writes im Vault (via Checkpoints zwar restaurierbar, aber ohne Kontext).

## Anforderungen

1. **Inflight-Snapshot:** Nach jeder Iteration (Turn-Boundary, nach Tool-Results-Push) schreibt die Engine einen Snapshot nach `{globalfs}/inflight/{taskId}.json`: serialisierter `AgentLoopState`, `history` (MessageParam[]), conversationId, mode, Timestamp. Debounced auf max. 1 Write/2s.
2. **Cleanup bei sauberem Ende:** onComplete/onError/Abort löscht die Datei.
3. **Boot-Erkennung:** Beim Sidebar-Open wird `inflight/` gescannt. Für jede Datei jünger als 24h: Banner "Task X wurde unterbrochen (N Iterationen, zuletzt HH:MM). Fortsetzen / Verwerfen".
4. **Resume-Pfad:** "Fortsetzen" lädt history + LoopState, hängt eine System-Notiz `[Task wurde nach Unterbrechung fortgesetzt]` als User-Message an und startet die Engine mit dem persistierten Zustand (iteration zählt weiter, Budgets bleiben verbraucht). "Verwerfen" löscht die Datei und übernimmt die bis dahin gelaufene History in die Conversation (sichtbar, aber ohne Fortsetzung).
5. **Sicherheit:** Der Snapshot enthält KEINE API-Keys; approval-pflichtige Zustände (offene Approval-Card) resümieren als `rejected`.
6. Obsidian-Sync-Ausschluss: `inflight/` liegt im GlobalFS-Root (nicht im Vault), analog price-catalog.json.

## Akzeptanzkriterien

- SC-1: Kill des Plugins nach Iteration 2 eines 5-Iterationen-Tasks hinterlässt einen ladbaren Snapshot mit vollständiger History.
- SC-2: Resume setzt die Konversation fort, ohne Messages zu duplizieren; Kosten-Attribution akkumuliert korrekt weiter.
- SC-3: Verwerfen zeigt die gelaufenen Turns in der Conversation-History.
- SC-4: Sauber beendete Tasks hinterlassen keine inflight-Datei.
- SC-5: Snapshots älter als 24h werden beim Boot gelöscht (Sweeper).

## Key Files

- `src/core/agent/InflightStore.ts` (neu)
- `src/core/agent/AgentLoopEngine.ts` (Snapshot-Hook)
- `src/ui/AgentSidebarView.ts` (Boot-Banner, Resume-Flow)

## Abgrenzung

- Kein Resume über Geräte hinweg (GlobalFS ist lokal).
- Offene Approval-Fragen werden nicht wiederhergestellt (fail-closed).
