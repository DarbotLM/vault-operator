# IMP-41-03-06: Hierarchisches Condensing (per-File Rolling Summaries)

## Reasoned exception

37 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-03-06
> **Epic**: EPIC-41
> **Welle**: 3 (P2)
> **Status**: siehe BACKLOG.md
> **ADR**: keiner (erweitert bestehende Condensing-Architektur FIX-COMPACT-Welle)

## Kontext (diagnostisch)

Das Full-Condensing (`AgentTask.ts:2381` condenseHistory) kollabiert alles zwischen history[0] und dem adaptiven Tail in EINE flache Summary. Der Tool-Ledger (RepetitionDetector.getLedger) und readFiles fließen zwar in den Condense-Prompt, aber die Summary verliert die per-Datei-Struktur: welche Datei wurde mit welchem Ergebnis gelesen/geschrieben. Folge nach Condensing: das Modell liest bereits bekannte Dateien erneut (Re-Read-Rate steigt), weil die flache Summary Datei-Details verschluckt.

## Anforderungen

1. **Datei-Dossiers:** Der MicroCompactor pflegt beim Prunen pro Datei ein kompaktes Dossier (`Map<path, {lastRange, keyFindings, writeState}>`, max. 200 Zeichen pro Datei, max. 30 Dateien LRU).
2. **Zwei-Ebenen-Summary:** condenseHistory rendert die Summary als (a) Task-Narrativ (wie heute, LLM-generiert) plus (b) deterministische FILE-DOSSIER-Sektion aus den Dossiers (kein LLM, kein Halluzinationsrisiko). Der Condense-Prompt weist das Helper-Modell an, Datei-Details dem Dossier zu überlassen und das Narrativ auf Entscheidungen/offene Schritte zu fokussieren.
3. Dossiers überleben mehrere Condense-Zyklen (sie hängen nicht an der History, sondern am Task).
4. Budget: Dossier-Sektion maximal 3000 Zeichen; LRU-Eviction.
5. Messbarkeit: Telemetrie-Zähler `reReadAfterCondense` (Datei innerhalb 5 Iterationen nach Condense erneut voll gelesen) zur Erfolgskontrolle.

## Akzeptanzkriterien

- SC-1: Nach einem Condense enthält die neue History-Spitze eine FILE-DOSSIER-Sektion mit den zuletzt bearbeiteten Dateien und ihren Range/Findings-Hinweisen.
- SC-2: Dossier-Sektion ist deterministisch (gleicher Input, gleicher Output; kein LLM-Anteil).
- SC-3: Budget-Grenzen halten (31. Datei evicted die älteste).
- SC-4: Bestehende Condensing-Tests bleiben grün; die Tool-Boundary-Safety-Fälle sind unberührt.

## Key Files

- `src/core/context/MicroCompactor.ts` (Dossier-Pflege)
- `src/core/AgentTask.ts:2381-2687` (condenseHistory, Dossier-Sektion)
- `src/core/context/` (neues FileDossier-Modul)

## Abgrenzung

- Kein per-File-LLM-Summarizing (Kosten).
- Rolling Summary (50-Prozent-Stufe) bleibt unverändert.
