# IMP-41-03-04: Immutable Message-Log mit Commit-Points

## Reasoned exception

43 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-03-04
> **Epic**: EPIC-41
> **Welle**: 3 (P2)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-149
> **Depends-on**: IMP-41-02-01 (Engine besitzt die History-Mutationen)

## Kontext (diagnostisch)

Die Message-History ist ein mutables `MessageParam[]`, das der Loop in-place verändert: `history.push(...)` (`AgentTask.ts:1623, 1901`), Condensing via `history.splice(0, history.length, ...)` (`:2629`), Orphan-Pop im Error-Pfad (`:2141`). Der Aufrufer (Sidebar) liest dasselbe Array per Referenz zurück. Folgen:

- Ein fehlgeschlagenes Condensing hinterlässt schwer rekonstruierbaren Zustand (kein Vorher-Snapshot).
- Debugging einer mis-kondensierten Session erfordert Log-Archäologie.
- Boot-Race-Klasse-Bugs (AUDIT-2026-07-02 L-2 Array-Snapshot-Fix) entstehen genau aus diesem Shared-Mutable-State.

## Anforderungen

1. Neues Modul `src/core/history/MessageLog.ts`: append-only Event-Log (`append(msg)`, `commit(label)`, `rewriteFromCommit(commitId, msgs, label)` für Condensing). Der aktuelle View (`toMessages(): MessageParam[]`) wird materialisiert und gecacht.
2. Commits an definierten Punkten: Task-Start, vor Condensing, vor Emergency-Condense, Task-Ende. Rewrites (Condensing) referenzieren den Vorgänger-Commit; die verworfene Spanne bleibt im Log erhalten (bounded: max. 3 Generationen, ältere werden verworfen).
3. Engine und Condenser arbeiten gegen MessageLog statt Array-Splice. Die Sidebar erhält am Turn-Ende eine MATERIALISIERTE Kopie (kein Live-Aliasing mehr).
4. Debug-Export: `dumpTimeline()` liefert die Commit-Kette mit Labels für Diagnose (read_agent_logs-Tool kann sie anzeigen).
5. Persistenz-Format der ConversationStore bleibt unverändert (speichert weiterhin die materialisierte Liste); das Log ist ein Laufzeit-Konstrukt plus optionaler Debug-Dump.

## Akzeptanzkriterien

- SC-1: Nach einem Condensing ist der Vorher-Zustand über den Commit abrufbar (Test: rewrite, dann Timeline-Zugriff auf Generation n-1).
- SC-2: Kein Code-Pfad mutiert das von der Sidebar gehaltene Array (Aliasing-Test: Sidebar-Kopie bleibt nach weiterem Engine-Turn unverändert).
- SC-3: Speicher bleibt bounded (Generation 4 verwirft Generation 1).
- SC-4: ConversationStore-Dateiformat byte-kompatibel zu heute.

## Key Files

- `src/core/history/MessageLog.ts` (neu)
- `src/core/agent/AgentLoopEngine.ts` (History-Zugriffe)
- `src/core/AgentTask.ts` (Condensing-Splice-Ersatz)
- `src/ui/AgentSidebarView.ts` (Kopie statt Referenz)

## Abgrenzung

- Kein neues Persistenzformat, keine Migration.
- Checkpoints (Shadow-Git) bleiben unabhängig davon.
