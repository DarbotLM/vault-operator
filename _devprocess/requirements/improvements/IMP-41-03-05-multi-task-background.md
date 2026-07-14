# IMP-41-03-05: Multi-Task-Background (Sekundär-Runner)

## Reasoned exception

41 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-03-05
> **Epic**: EPIC-41
> **Welle**: 3 (P2)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-145 (nutzt Engine + Runner-Trennung)
> **Depends-on**: IMP-41-02-01, IMP-41-02-03 (Rate-Limiter schützt Provider bei Parallel-Tasks)

## Kontext (diagnostisch)

Der Harness ist single-active-turn: `AgentSidebarView.currentAbortController` gated den Send-Pfad; ein zweiter Send landet in der Steering-Queue. Für langlaufende Recherche-Tasks ("durchsuche den ganzen Vault nach X und schreibe einen Report") blockiert das den Chat für Minuten. Der `AgentTaskRunner` (ADR-138) ist bereits sidebar-unabhängig; die Infrastruktur für einen Zweit-Runner existiert konzeptionell.

## Anforderungen

1. Neues Modul `src/core/background/BackgroundTaskRunner.ts`: verwaltet maximal EINEN Hintergrund-Task parallel zum Foreground-Chat (bewusst konservativ; ein Vault ist ein shared write target).
2. Start über neues Tool `run_in_background` (Gruppe subtask, approval-pflichtig): der Agent selbst kann eine Teilaufgabe abspalten. Alternativ Kontext-Menü "Als Hintergrund-Task starten" am Chat-Input.
3. **Write-Serialisierung:** Hintergrund-Tasks laufen mit read-only Tool-Set per Default (PARALLEL_SAFE-Gruppe plus Suche). Write-Tools erfordern explizite Freigabe beim Start; dann gilt: Writes des Hintergrund-Tasks werden über die BackgroundJobCoordinator-Mutex-Tags (`vault-write`) gegen Foreground-Writes serialisiert.
4. UI: kompakte Status-Kachel über dem Chat-Input (Titel, Iteration, Kosten, Stop-Button). Ergebnis landet als neue Conversation in der History plus Notice.
5. Eigener AbortController, eigenes Kosten-Tracking (usageByModel), Helper-Model als Default-Tier (kostengünstig).
6. Kein Persist über Reload (Task-Resume IMP-41-03-01 deckt den Foreground; Hintergrund-Tasks sterben bei Reload mit Notice).

## Akzeptanzkriterien

- SC-1: Ein Hintergrund-Research-Task läuft, während der User im Chat einen normalen Turn ausführt; beide terminieren korrekt mit getrennten Kosten.
- SC-2: Hintergrund-Task ohne Write-Freigabe wird am Write-Tool abgewiesen.
- SC-3: Stop auf der Kachel beendet nur den Hintergrund-Task.
- SC-4: Provider-Rate-Limits (IMP-41-02-03) greifen über beide Tasks hinweg (gemeinsamer Bucket pro Modell).
- SC-5: Ergebnis erscheint als eigene Conversation in der History.

## Key Files

- `src/core/background/BackgroundTaskRunner.ts` (neu)
- `src/core/tools/agent/RunInBackgroundTool.ts` (neu)
- `src/ui/sidebar/` (Status-Kachel)
- `src/core/agent/AgentTaskRunner.ts` (Wiederverwendung)

## Abgrenzung

- Maximal 1 Hintergrund-Task (kein Task-Pool).
- Kein Cross-Device, kein Scheduling (das bleibt bei scheduleRecurring/Coordinator).
