---
id: FEAT-24-02
title: History-Komprimierung -- Microcompaction der Tool-Results an Turn-Grenzen
epic: EPIC-24
priority: P0
date: 2026-05-12
related: RESEARCH-36
adr-refs: [ADR-12]
plan-refs: []
depends-on: []
---

# FEAT-24-02: History-Microcompaction

## Description

Wenn ein Turn abgeschlossen ist (kein `tool_use` mehr), die Tool-Results dieses Turns auf Skelette + Pointer eindampfen, bevor der naechste Turn startet (Volltext raus, `tool_use`/`tool_result`-Skelett + Referenz bleiben). Plus Rolling-Summary alter Turn-Bloecke als zweite Stufe. Stoppt den dominanten Wachstumstreiber (akkumulierende Tool-Results). Setzt ADR-12-Amendment um.

Quelle: RESEARCH-36 Befund C (dominanter Treiber). Architektur: ADR-12 (Amendment 2026-05-12, Microcompaction + Rolling-Summary).

## Success Criteria

`[AWAITING RE]` -- Richtwert: ein 4-Datei-Read-Turn endet bei ~48k Input-Tokens, der unmittelbar folgende Turn startet unter ~20k; ein 10-Turn-Chat bleibt im History-Anteil deutlich unter linearem Wachstum (gemessen via `[InputBreakdown]`); keine messbare Qualitaetsregression (Shadow-Mode / A-B).

## FIX-COMPACT-09: Ökonomie-Guard (2026-07-04)

Live-Traces (Daily-Briefing-Läufe, Bedrock Sonnet 5) zeigten, dass die
ADR-12-Annahme "gesparte Re-Send-Kosten >> Cache-Rebuild" für kleine Frees
nicht hält: Microcompact lief nach jedem Tool-Batch ohne Schwelle, prunte in
der Region vor dem stabilen Rolling-Cache-Breakpoint und drückte die
Prompt-Cache-Hit-Rate auf 43-56 Prozent (20-50k cacheCreate-Tokens pro Turn;
Worst Case ~260 Tokens befreit gegen 30k+ Tokens Rebuild). Gepruntes Material
wurde vom Agenten zudem teilweise neu gefetcht.

Mechanik seitdem:
- `microcompactToolResults(history, { dryRun: true })` liefert prunedBlocks
  und freedCharsApprox, ohne History oder Dossier anzufassen.
- `shouldDeferMicrocompact({ pressure, wouldFreeTokens, pressureFloor,
  minFreedTokens })` (MicroCompactor.ts) entscheidet: Defer, solange
  Kontextdruck unter `MICROCOMPACT_PRESSURE_FLOOR` (0.60) UND der Free unter
  `MICROCOMPACT_MIN_FREED_TOKENS` (3000) liegt (Konstanten in
  condensingDefaults.ts).
- Der Guard sitzt im AgentTask-Wrapper `microcompact()`; die
  AgentLoopEngine-Call-Sites sind unverändert. Deferred-Kandidaten
  akkumulieren, bis ein Batch-Prune den einmaligen Cache-Rebuild amortisiert.
- Bewusste Vereinfachung: Der Guard gilt auch am Text-Final-Pfad; kleine
  Tails können dadurch ungeprunt persistiert werden.
