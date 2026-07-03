# ADR-149: In-flight Task-Persistence und Immutable Message-Log

> **Status**: Proposed
> **Datum**: 2026-07-02
> **Epic**: EPIC-41
> **Items**: IMP-41-03-01, IMP-41-03-04
> **Bezug**: ADR-145 (serialisierbarer LoopState als Voraussetzung), FIX-03-20-01 (Boot-Race), AUDIT-2026-07-02 L-2 (Array-Snapshot)

## Kontext

Zwei verwandte Lücken: (1) Laufende Tasks überleben keinen Reload/Crash; die History des unterbrochenen Turns ist verloren, obwohl Checkpoints die Datei-Ebene absichern. (2) Die Message-History ist ein shared-mutable `MessageParam[]` (in-place push/splice), das Loop UND Sidebar aliasen; die Boot-Race-Bugklasse (FIX-03-20-01, AUDIT-L-2) entstammt genau diesem Muster, und ein fehlgeschlagenes Condensing ist nicht rekonstruierbar.

## Entscheidung

1. **MessageLog** (append-only, Laufzeit-Konstrukt): `append/commit/rewriteFromCommit`, materialisierter View mit Cache, max. 3 Generationen. Engine und Condenser arbeiten gegen das Log; die Sidebar erhält materialisierte Kopien statt Live-Referenz. Persistenzformat der ConversationStore bleibt unverändert.
2. **InflightStore**: Snapshot (LoopState + materialisierte History + conversationId) nach jeder Iteration, debounced, nach `{globalfs}/inflight/{taskId}.json`. Löschen bei sauberem Ende. Boot-Scan bietet Resume/Verwerfen an. Offene Approvals resümieren fail-closed als rejected.

## Alternativen

- **A: Nur Inflight-Snapshots ohne Log (Array serialisieren).** Pro: kleiner. Contra: Aliasing-Bugklasse bleibt; Condensing-Forensik bleibt unmöglich. Verworfen.
- **B: Volles Event-Sourcing mit persistiertem Log.** Pro: komplette Historie. Contra: neues Persistenzformat, Migration, Speicherwachstum; der Nutzen über 3 Generationen hinaus ist theoretisch. Verworfen.
- **C: Resume via ConversationStore (letzten Save wiederverwenden).** Pro: keine neue Datei. Contra: ConversationStore speichert an Turn-Grenzen des UI, nicht an Iteration-Grenzen; mid-task-Zustand (iteration, budgets, mistakes) fehlt dort strukturell. Verworfen.
- **D (gewählt): Laufzeit-Log plus separater Inflight-Store im GlobalFS.**

## Konsequenzen

- Crash-Recovery wird vom Datenverlust zum Angebot ("Fortsetzen/Verwerfen").
- Die Aliasing-Bugklasse ist strukturell beendet; AUDIT-L-2-artige Snapshot-Workarounds entfallen perspektivisch.
- Debug-Timeline (`dumpTimeline`) macht mis-kondensierte Sessions diagnostizierbar.
- Kosten: ein JSON-Write pro Iteration (debounced); bei großen Histories relevant, durch Microcompaction gedeckelt.
- Kein Sync-Konflikt: inflight/ liegt außerhalb des Vaults (Obsidian-Sync-Regel bleibt unberührt).
