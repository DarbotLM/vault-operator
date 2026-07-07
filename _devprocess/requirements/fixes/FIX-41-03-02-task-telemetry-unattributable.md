# FIX-41-03-02: tasks.jsonl-Einträge nicht attribuierbar (TaskMonitor.persist verwirft Kernfelder)

> **Item**: FIX-41-03-02
> **Epic**: EPIC-41
> **ADR**: ADR-145
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Created**: 2026-07-07

## Symptom

Task-Ende-Events in `.vault-operator/data/telemetry/tasks.jsonl` tragen keine taskId, `startedAt` = Endzeit, `durationMs=0`, `iterations=0`, `toolSequence=[]`. Im FIX-41-03-01-Trace führte das zum False Negative "kein Task-Ende-Event vorhanden" und damit zunächst zur falschen Engine-Hang-Hypothese.

## Root Cause

`TaskMonitor.persist` ([TaskMonitor.ts:161-182](src/ui/sidebar/TaskMonitor.ts#L161-L182)) instanziiert pro persist ein frisches `TaskTelemetry` (Konstruktor stempelt startedAt = jetzt = Endzeit) und reicht `data.toolSequence` / `data.iterations` aus AgentTask.ts:1798-1806 nicht an `TaskTelemetry.record()` weiter ([TaskTelemetry.ts:107-131](src/core/telemetry/TaskTelemetry.ts#L107-L131)); ein taskId-Feld existiert im Entry-Schema nicht.

## Fix (Vorschlag)

TaskTelemetry-Instanz einmal am Task-Start erzeugen (oder record()-Signatur erweitern) und in TaskMonitor.persist taskId, echte Startzeit, iterations und toolSequence durchreichen; `TaskTelemetryEntry` um `taskId` erweitern.

## Regression test

Task-Ende-Event enthält taskId, startedAt < Endzeit, iterations > 0 und nicht-leere toolSequence, wenn Tools liefen.
