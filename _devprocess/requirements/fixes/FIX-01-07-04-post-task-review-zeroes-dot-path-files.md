<!-- See skills/coding/SKILL.md for how to fill. Reader budget and section policy: skills/project-conventions/SKILL.md#canonical-specs -->

---
id: FIX-01-07-04
feature: FEAT-01-07
epic: EPIC-01
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-05
---

# FIX-01-07-04: Post-Task-Review nullt Dot-Pfad-Dateien (.vault-operator/)

## Reasoned exception

54 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Nach einem erfolgreichen Agent-Run wird eine unter `.vault-operator/` liegende, gerade korrekt geschriebene Datei (Daily-Briefing-Tagesdatei, 19962 Zeichen) beim Bestätigen des Post-Task-Review-Modals auf 0 Bytes genullt.

## Root cause

```
Task endet -> showPostTaskReview (AgentSidebarView.ts) sammelt Checkpoint-Dateien
  -> Nachher-Stand wird per vault.getFileByPath(filePath) gelesen
  -> Dot-Pfade (.vault-operator/) sind nicht im Vault-Index -> null -> after = ''
  -> Review-Modal zeigt die Datei faelschlich als komplett geleert (before=alt, after='')
  -> EditReviewPanel-Decisions haben skipped=false als Default, finalContent = angezeigtes after
  -> User bestaetigt (Apply) -> adapter.write(path, '') schreibt die leere Fassung ROH zurueck
  -> vorbei an guardDestructiveEmptyOverwrite UND atomicAdapterWrite (beide nur in WriteFileTool)
  -> Datei ist 0 Bytes; System-Message "Post-task review: User edited 1 file(s)" suggeriert User-Edit
```

Beweis (Vorfall 6, 2026-07-05 21:23): Transkript `2026-07-05-955fdbd68092.json` zeigt erfolgreichen `write_file` (19962 Zeichen) + Verifikations-Read mit Inhalt, danach KEIN weiterer Tool-Write im Log; Datei-mtime 21:23 bei 0 Bytes; Post-Task-Review-Message im Transkript. Dieselbe Signatur (Nullung Minuten nach Run-Ende ohne neuen Checkpoint-Commit) erklaert vermutlich auch die Nullung aus Vorfall 5, die dort dem write_file-Pfad zugeschrieben wurde.

Sekundaerdefekte im selben Pfad:

- Der Apply-Loop schreibt JEDE nicht geskippte Datei zurueck, auch wenn der User nichts geaendert hat (unnoetige Rewrites, irrefuehrende "User edited"-Message).
- Der newFiles-Loop liest ebenfalls per `vault.getFileByPath` -> neue Dot-Pfad-Dateien erscheinen nie im Review.

## Fix

Lese- und Schreibpfad des Post-Task-Reviews auf Index-unabhängige Helfer umgestellt (`src/ui/edit-review/postTaskReviewIO.ts`): Nachher-Stand mit Adapter-Fallback für nicht indizierte Pfade lesen; Apply nur bei tatsächlicher User-Änderung (unveränderte Decisions sind No-Op statt Rewrite); Schreiben über atomaren Temp+Rename-Write mit Empty-Overwrite-Guard. Der Atomic-Write wurde aus WriteFileTool nach `src/core/utils/atomicAdapterWrite.ts` extrahiert (plus Binary-Variante `atomicAdapterWriteBinary`).

Parity-Konvertierungen aus dem Workflow-verifizierten adapter.write-Sweep (28 Agenten, jedes Finding adversarial gegengeprüft):

- `EditFileTool.ts` (2 Sites, HIGH): edit_file auf Dot-Pfaden schrieb roh non-atomar, gleiche Dateiklasse wie die Tagesdateien.
- `VaultDataFileAdapter.write` (medium): TaskTelemetry-Read-Modify-Write von tasks.jsonl war truncate-gefährdet.
- `SandboxBridge.vaultWrite/vaultWriteBinary` (medium): Sandbox-Skill-Writes auf Hidden-Paths ohne Guard/Atomicity.
- Rest-Finding SkillSnapshotService.restore als FIX-29-09-01 erfasst (P2, recoverbar via Pre-Restore-Snapshot).

Flankierend (außerhalb des Plugin-Codes, direkt im Nexus-Vault): Daily-Briefing-Dashboard bekam einen Always-on-Hintergrund-Poll (60 s plus Fokus-Wechsel, erkennt auch Chat-getriggerte Runs), der Button heißt jetzt ehrlich "Neues Briefing", und der Poll-onerror-Pfad restauriert den In-Memory-Tagesstand. Genullte Tagesdatei 2026-07-05.js (20123 Bytes) aus dem Task-Transkript wiederhergestellt.

## Regression test

`src/ui/edit-review/__tests__/postTaskReviewIO.test.ts` (9 Tests: Adapter-Fallback-Read, Incident-Replay, Empty-Guard, Unchanged-No-Op, Atomic-Write, TFile-Pfad, Skip). Regression test verified via red-green cycle on 2026-07-05 (Simulation des alten Verhaltens: 5 von 9 Tests rot, Fix restauriert: 9 grün). Suite 4144 passed, tsc clean.
