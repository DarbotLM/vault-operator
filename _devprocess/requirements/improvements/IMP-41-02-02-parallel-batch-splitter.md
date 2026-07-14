# IMP-41-02-02: Parallel-Batch-Splitter

## Reasoned exception

39 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-02-02
> **Epic**: EPIC-41
> **Welle**: 2 (P1)
> **Status**: siehe BACKLOG.md
> **ADR**: keiner (lokale Optimierung innerhalb ADR-090-Rahmen)

## Kontext (diagnostisch)

Tool-Batches eines Turns werden heute Alles-oder-Nichts parallelisiert (`src/core/AgentTask.ts:1841`): NUR wenn ALLE Tool-Calls in `PARALLEL_SAFE` (`:938`) liegen, läuft `Promise.all`; sonst strikt sequenziell. Liefert das Modell `[read_file, read_file, search_files, write_file]`, laufen auch die drei Reads sequenziell, obwohl sie unabhängig sind.

Cursor/Claude Code parallelisieren den parallel-sicheren Präfix und führen nur den Rest sequenziell aus. Bei typischen Mixed-Batches (3 Reads + 1 Write) kostet uns das 2-3x Wall-Clock der Read-Phase.

## Anforderungen

1. Batch-Splitting in `runToolBatch`: Der Batch wird in ein maximales parallel-sicheres PRÄFIX und einen sequenziellen REST geteilt. Präfix läuft `Promise.all`, Rest in Reihenfolge.
2. Nur das Präfix wird gesplittet (nicht beliebige parallel-safe Inseln), damit die vom Modell gewählte Reihenfolge für Writes strikt erhalten bleibt: ein Read NACH einem Write könnte dessen Output lesen wollen.
3. Result-Reihenfolge im tool_result-Block bleibt die Original-Reihenfolge der tool_use-Blöcke (Anthropic-Kontrakt).
4. consecutiveMistakes-Zählung und Fehler-Semantik identisch zu heute (pro Result geprüft).
5. Abort-Signal: nach dem parallelen Präfix und vor jedem sequenziellen Tool geprüft.
6. `attempt_completion` und `switch_mode` bleiben IMMER im sequenziellen Teil (sind nicht in PARALLEL_SAFE, ergibt sich automatisch).

## Akzeptanzkriterien

- SC-1: Batch `[read, read, write]` führt die zwei Reads parallel aus, dann den Write (Timing-Test mit künstlicher Verzögerung).
- SC-2: Batch `[write, read]` läuft komplett sequenziell (Read folgt auf Write).
- SC-3: Batch nur-Reads verhält sich identisch zu heute (voll parallel).
- SC-4: Result-Order im tool_result-Block entspricht der tool_use-Order, auch wenn parallele Tools out-of-order fertig werden.
- SC-5: Ein Fehler im parallelen Präfix erhöht consecutiveMistakes genau wie im sequenziellen Pfad.

## Key Files

- `src/core/AgentTask.ts:1830-1900` (Batch-Ausführung; nach IMP-41-02-01 entsprechend in der Engine)

## Abgrenzung

- PARALLEL_SAFE-Whitelist selbst bleibt unverändert (kein neues Tool wird parallel-safe erklärt).
- Kein paralleles Ausführen von Writes untereinander.
