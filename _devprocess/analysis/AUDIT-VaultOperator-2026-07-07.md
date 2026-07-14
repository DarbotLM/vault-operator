# Security Audit Report

## Reasoned exception

165 Zeilen gegen Cap 65 (audit). Die Überschreitung stammt überwiegend aus der vollständigen Findings-Tabelle (H/M/L). Die Skill-Konvention (skills/project-conventions/SKILL.md#canonical-specs) nennt Findingtabellen explizit von der Cap ausgenommen; die aktuelle Script-Implementierung (tools/consistency-check.py, anders als beim backlog-header- oder plan-Key) setzt diese Ausnahme für den audit-Key nicht um.

| Field | Value |
|-------|-------|
| Project | Vault Operator (obsidian-agent) |
| Date | 2026-07-07 |
| Scan Scope | Delta-Audit der seit Baseline 2b836c9d (Audit 2026-07-05) unauditierten dev-Änderungen: 16 Produktiv-Dateien aus 4 heute gemergten Branches (fix/fix-01-12-03, feature/community-issues-48-35-32, feature/epic-41-testing, feature/model-robustness-Folge-Commits). 5 adversariale Multi-Agenten-Dimensionen (DOM/XSS, Write-Paths, Concurrency/DoS, Parser/Bundle, SCA-Delta), jedes Finding einzeln adversarial gegengeprüft (9/9 bestätigt, 0 widerlegt). |
| Risk Rating | **Low** |

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, Zero Trust, Quality) | 0 | 0 | 1 | 5 | 2 |
| SCA (Dependencies) | 0 | 0 | 0 | 1 | 0 |
| License Compliance | 0 | 0 | 0 | 0 | 0 |
| Total | 0 | 0 | 1 | 6 | 2 |

Das Delta seit dem 2026-07-05-Audit ist sauber: kein Injection-, XSS- oder Traversal-Finding, keine neuen Dependencies (package.json/lock unverändert, SCA-Bewegung ist reine Advisory-Datenbank-Drift). Ein Medium (ATW-1): der neue geteilte `atomicAdapterWrite`-Util hat im Rename-Fallback ein Zwei-Writer-Race, dessen Endzustand eine gelöschte Zieldatei ist; vor dem Delta war der schlimmste Concurrent-Write-Fall ein Lost Update. Fix ist klein (Effort S) und sollte vor dem Release landen. Dazu ein SCA-Korrektur-Befund: `fast-uri` 4.0.0 (CVE-2026-13676, Critical laut Advisory) ist entgegen der Baseline-Tabelle DOCH in main.js gebundelt (via MCP-SDK -> ajv); im Plugin-Kontext Low, Ein-Zeilen-Override verfügbar.

---

## Findings (nach Priorität)

### P1: Must Fix (Critical + High)

Keine.

### P2: Should Fix (Medium)

- **ATW-1** - Medium / CWE-362, CWE-367 / `src/core/utils/atomicAdapterWrite.ts:25,34-45` - Risk: Fester tmp-Name `${safePath}.vo-tmp` plus unbedingter remove-then-rename-Fallback: Schreiben zwei Writer parallel denselben Zielpfad (real: unserialisierter TaskTelemetry-Read-Modify-Write auf tasks.jsonl bei EPIC-41-Multi-Task; 6 Call-Sites teilen den Util), löscht der Verlierer die frisch geschriebene Zieldatei und der zweite rename wirft erneut, Endzustand Zieldatei GELÖSCHT (still, Fehler wird als non-fatal geschluckt); gleicher Endzustand bei doppeltem transienten Rename-Fehler (iCloud-Lock, AV-Scanner). - Remediation: (1) Im Fallback vor `remove(safePath)` prüfen, dass tmpPath noch existiert, sonst Original-Fehler rethrowen; (2) tmp-Namen eindeutig machen (Random-Suffix) oder per-Pfad-Mutex. - Effort: S - Status: Resolved

### P3: Consider (Low + Info)

- **ATW-2** - Low / CWE-367, CWE-459 / `src/core/utils/atomicAdapterWrite.ts:34-45` - Risk: Auf Adaptern ohne Overwrite-Rename (Mobile/Capacitor der plausible Normalfall) läuft jeder Overwrite durch ein nicht-atomares remove-then-rename-Fenster; Crash dazwischen hinterlässt fehlendes Ziel plus verwaiste `.vo-tmp`, die nie recovered wird (kein Orphan-Sweep, entgegen dem "recoverable temp file"-Kommentar). - Remediation: Orphan-Sweep beim Plugin-Start (tmp existiert + Ziel fehlt -> rename; Ziel existiert -> stale tmp löschen) plus Retry mit Backoff um den zweiten rename. - Effort: S - Status: Resolved
- **PTR-1** - Low / CWE-73 / `src/ui/edit-review/postTaskReviewIO.ts:24-25,83` - Risk: Neuer Adapter-Sink (exists/read/atomicAdapterWrite) ohne eigene `validateVaultRelativePath`-Revalidierung; heute durch Upstream-Validierung (GitCheckpointService isVaultRelative) gedeckt, verletzt aber die AUDIT-034-M-1-Sink-Konvention (Defense-in-Depth), künftige Caller könnten Traversal-Strings durchreichen. - Remediation: `validateVaultRelativePath` an beiden Sinks wie in WriteFileTool.writeViaAdapter; bei null -> outcome.failed. - Effort: S - Status: Resolved
- **PTR-2** - Low / CWE-392 / `src/ui/AgentSidebarView.ts:5730-5736` + `postTaskReviewIO.ts:70-72,86-89` - Risk: guarded/failed-Ergebnisse aus applyReviewDecisions landen nur in console.warn/error; der User sieht nach Apply nicht, dass sein Review-Edit verworfen wurde (z.B. iCloud-Lock), Modal schließt, Inhalt weg. - Remediation: Notice bei guarded/failed > 0 und betroffene finalContents nicht verwerfen (Modal offen lassen oder Recovery-Notiz). - Effort: S - Status: Resolved
- **SEM-1** - Low / CWE-400 / `src/core/semantic/SemanticIndexService.ts:1177,319-321,1191` - Risk: cancelEnrichment() erreicht weder die Semaphore-Queue noch In-Flight-Calls: bis zu 50 Chunk-LLM-Calls (je bis 15 s, 6-fach parallel) laufen nach Cancel zu Ende (Token-Kosten, verzögertes deleteIndex/buildIndex). - Remediation: enrichmentCancelled als erste Prüfung im Semaphore-Callback + AbortSignal in Race und createMessage verdrahten. - Effort: S - Status: Resolved
- **SEM-2** - Low / CWE-772 / `src/core/semantic/SemanticIndexService.ts:1394-1415` - Risk: Bei 15-s-Timeout released die Semaphore den Slot, aber der for-await konsumiert den createMessage-Stream weiter (Zombie-Streams außerhalb des 6-Slot-Caps, kein AbortSignal). - Remediation: Per-Call-AbortController, Signal an createMessage, abort im finally nach dem Race, Timer clearen. - Effort: S - Status: Resolved
- **SCA-0707-L1** - Low / CWE-1104 (Advisory: CWE-436/551) / `package-lock.json` (fast-uri 4.0.0 via @modelcontextprotocol/sdk -> ajv 8.20.0), erreichbar ab `src/core/mcp/McpClient.ts:10` - Risk: Einziges Critical-Advisory, das tatsächlich ausgeliefert wird: fast-uri < 4.0.1 (CVE-2026-13676, URI-Interpretation-Conflict) ist in main.js gebundelt (ajv-Schema-Validierung MCP-Server-gelieferter Output-Schemas); die Baseline-Tabelle ("0x in main.js") war ein Grep-False-Negative auf minifiziertem Output. Kein Security-Entscheid hängt am Parse-Ergebnis, daher Low im Kontext. - Remediation: `"overrides": { "fast-uri": "^4.0.1" }` in package.json (reiner Patch-Bump), reinstall, `npm ls fast-uri` verifizieren; Baseline-Tabelle korrigieren. - Effort: S - Status: Resolved
- **DOM-D1** - Info / CWE-1088 / `src/ui/AgentSidebarView.ts:2101-2107,4303-4307` - Risk: Überlappende async-Render-Pässe im neuen Q&A-Streaming (Render > 120 ms) verdrahten Link-Click-Handler doppelt (Doppel-Navigation als Worst Case; beide Sinks sanitisiert, keine Injection). - Remediation: Render-Generation-Counter, wireInternalLinks nur für die aktuelle Generation. - Effort: S - Status: Resolved
- **POOL-1** - Info / CWE-400 / `src/core/utils/asyncPool.ts:56-62` - Risk: Nach der ersten Worker-Rejection settled Promise.all, aber verbleibende Runner arbeiten alle restlichen Items detached ab (verwaiste LLM-Calls, spätere Rejections verschluckt); zudem deadlockt limit <= 0. - Remediation: shared failed-Flag im Runner-Loop + `limit >= 1`-Validierung im Semaphore-Konstruktor. - Effort: S - Status: Resolved

---

## SCA: Vulnerable Dependencies

Dependencies seit Baseline UNVERÄNDERT (git diff auf package.json/package-lock.json/esbuild.config.mjs leer). Zählerbewegung (322 -> 321/320 je nach Lauf; 4-5 Critical, 5-6 High, ~310 Low) ist reine Advisory-Datenbank-Drift des Nexus-IQ-Feeds.

| Package | Version | CVE | Severity | Bundle-Realität | Fix |
|---------|---------|-----|----------|-----------------|-----|
| fast-uri | 4.0.0 | CVE-2026-13676 | Critical (Advisory) / Low (Kontext) | **IN main.js** (Baseline-Tabelle korrigiert) | Override ^4.0.1 (SCA-0707-L1) |
| image-size | 2.0.2 | CVE-2025-71330/-71329 | Critical | Nicht gebundelt (0x in office-bundle.js, browser-build zieht es nicht) | keiner nötig |
| pptxgenjs | 4.0.1 | (Propagation) | Critical | Externalisiertes Optional Asset, lazy | keiner nötig |
| @modelcontextprotocol/sdk | 1.29.0 | kein eigenes Advisory (Propagation express/ajv) | High | Nur Client-Subpaths importiert; express/raw-body/cross-spawn nachweislich tree-shaken (0 Treffer in main.js) | bereits neueste Version; npm-"fixAvailable 1.5.0" ist ein Downgrade-Artefakt, ignorieren |
| brace-expansion, js-yaml, @eslint/eslintrc u.a. | div. | div. | High/Low | devDependency-only (eslint-Kette) | Rauschen |

Netto SCA-Severity im Kontext: **Low**. Einziges Ship-Delta-Item ist der fast-uri-Override.

## License Compliance

Keine Änderung seit Baseline (keine neuen Dependencies).

---

## Scope and Tools

- Diff-Set: `git diff 2b836c9d..dev -- src/` (16 Produktiv-Dateien, 540+/207-), plus SCA über den Gesamtbestand.
- 5 Finder-Dimensionen (DOM/XSS + UI-Injection, Write-Path-Integrität/Data-Loss, Concurrency/DoS/Races, Parser/Buffer + Bundle-Loader, SCA-Delta) als parallele Agents mit Baseline-Report-Abgleich; danach 9 adversariale Verifier (einer pro Finding, Auftrag REFUTE). Ergebnis: 9/9 Confirmed (2 davon herabgestuft), 0 Refuted.
- SCA: `npm audit --json`, `npm ls`, git-diff-Beweis der Dependency-Stabilität, Grep-Bundle-Reality-Check gegen main.js/office-bundle.js/mcp-server-worker.js (Token-Analyse statt naivem Substring-Grep; genau so wurde der Baseline-False-Negative bei fast-uri gefunden).

## Positive Findings (Auswahl)

- Q&A-Streaming-Render nutzt ausschließlich Obsidian MarkdownRenderer + setText, kein innerHTML/insertAdjacentHTML; LLM-Text bleibt im selben Sanitizer-Pfad wie die Baseline.
- PdfParser-Kopie (FIX-01-12-03) liegt hinter allen Caller-seitigen Size-Gates (200/500 MB vor dem Read geprüft), Output-Caps (2000 Seiten / 50 MB) unverändert; kein Amplification-Vektor.
- Shared sql.js-Compile (Issue #32) ohne Promise-Poisoning; Vector-Store-Writes der 6 parallelen Enrichment-Worker effektiv serialisiert (synchrone sql.js-Statements, save() erst nach Drain).
- Empty-Guard in postTaskReviewIO ist fail-closed; SandboxBridge-Konvertierung erweitert das Capability-Set NICHT (nur Atomicität nachgerüstet).

## Vorbestehende Beobachtungen (keine Delta-Findings, zur Kenntnis)

- Infinite-Refetch-Schleife in runBackgroundEnrichment bei dauerhaft nicht anreicherbaren Chunks (Struktur identisch zur Baseline); Follow-up-Kandidat: Fortschritts-Guard.
- Vault-interne PDF-Parse-Pfade ohne MAX_DOCUMENT_FILE_SIZE-Gate (SemanticIndexService:1684, PdfMarkdownMirror:88, SourceReader:44, AttachmentHandler.addVaultFile) lesen ganze Dateien; slice(0) hebt den transienten Peak dort auf 2x (linear, vault-lokal, pre-existing).
- dbSizeWarning läuft nur auf dem Primär-Ladepfad, nicht nach Backup-Recovery (rein advisorisch).

## Re-Audit Delta

Fix-Loop 2026-07-07 (User-Entscheid: alle 9 fixen). Re-Audit als adversarialer 4-Gruppen-Workflow (ATW, SEM, POOL/PTR/DOM, SCA), alle Gruppen resolved.

```
=== Re-Audit Delta ===

Before: 0 P1, 1 P2, 8 P3
After:  0 P1, 0 P2, 0 P3 offen (9/9 Resolved)
Resolved: ATW-1, ATW-2, PTR-1, PTR-2, SEM-1, SEM-2, SCA-0707-L1, DOM-D1, POOL-1
New (im Re-Audit gefunden, im selben Loop gefixt):
- Duplikat-Key "fast-uri" in package.json overrides (der neue >=4.0.1-Pin war
  durch einen vorbestehenden >=3.1.2-Eintrag wirkungslos, JSON last-key-wins)
  -> Alt-Eintrag entfernt, effektiver Override jetzt >=4.0.1, installiert 4.1.0.
- 4 ESLint-Errors in den neuen Testdateien (bind-Monkey-Patch, require-yield)
  -> refactored (Flag im FakeAdapter) bzw. eslint-disable mit Begruendung.
- /cancelled/i-Silent-Return konnte Permanent-Errors mit "cancelled" im Text
  vor dem BUG-016-Disable schlucken -> Guard zusaetzlich an die Cancel-Flags
  gebunden.
- removeEventListener zielte auf die aktuellen statt der bei Registrierung
  gueltigen Controller-Signale -> Signale lokal gecaptured.
- 2 Zusatztests (In-Flight-Abort via enrichmentAbortController, BUG-016
  401-Erhalt).
```

**Umsetzungs-Abweichungen von der Remediation (gleichwertig, dokumentiert):**
- ATW-2: statt Startup-Orphan-Sweep + Rename-Retry wurde ein lazy Stale-Sweep
  (nach jedem erfolgreichen Write, 5-min-Altersschwelle) plus Direct-Stage-
  Rettungsanker implementiert. Residual akzeptiert: ein harter Crash exakt
  zwischen remove(target) und zweitem rename laesst Ziel fehlend + Orphan
  zurueck (Millisekunden-Fenster, existierte vor dem Delta identisch; im
  Code-Kommentar dokumentiert).
- PTR-2: Notice zeigt Pfade der guarded/failed-Decisions; die verworfenen
  finalContents werden nicht zusaetzlich persistiert (Modal-Reopen waere
  UI-Umbau, Kern des Findings war CWE-392 Missing Report).
- DOM-D1/PTR-2 bleiben ohne UI-Regressionstest (AgentSidebarView hat keinen
  Test-Harness; akzeptierte Projekt-Gap, Outcome-Buckets sind auf
  postTaskReviewIO-Ebene getestet).

**Verifikation:** Suite 4191+ passed / 1 expected fail, tsc clean, ESLint auf
allen geaenderten Dateien 0 Errors (ein vorbestehender Error
AgentSidebarView.ts:3760 require-await/importConversation stammt aus der
Community-Issues-Welle, via git stash als pre-existing verifiziert, nicht
Teil dieses Fix-Loops). Bundle-Beweis: main.js enthaelt uniqueTmpPath/Guard/
Sweep und das fast-uri-4.1.0-Symbol normalizeQueryFragmentEncoding.

**Nebenbefund Tooling:** npm-Optional-Deps-Bug (npm/cli#4828): jedes
npm install entfernte @rollup/rollup-darwin-arm64 (vitest-Startup-Error);
Workaround gezielter --no-save-Reinstall.

---

## Nachtrag: Per-Item-Delta-Audit FIX-41-03-01 + FIX-01-01-02 (2026-07-07, Abend)

Scope: `git diff 25e1abf7..HEAD` auf `fix/fix-41-03-01-completion-result` (6 Produktiv-Dateien, 1 Testdatei, 9 i18n-Dateien). Dependencies unverändert (git-diff-Beweis), SCA übersprungen. 2 Finder-Dimensionen (Loop-State-Integrität, UI-Guard/Availability) + adversarialer Verifier pro Finding: 3 distinkte Findings, alle Confirmed, 0 Refuted. **Delta-Rating: Low / GREEN.**

### Findings

- **DELTA-0707B-L1** - Low / CWE-367 / `src/ui/AgentSidebarView.ts:3692,3696,3712-3713` + `:3854,3860-3869` - Risk: Der refuseWhileTaskRuns-Guard prüft nur am Methodenanfang; loadConversation (await store.load) und deleteConversation (await Memory-Cascade + store.delete, längstes Fenster) reassignen die Arrays NACH awaits ohne Re-Check. Ein im Fenster gestarteter Task (Composer-Enter setzt currentAbortController) reproduziert exakt die Mid-Task-Entkopplung, die der Fix schließen soll. Selbst-Race in Millisekunden-Fenster, kein Angreifer-Vektor. - Remediation: Guard nach dem letzten await erneut prüfen (Refusal: geladene Daten verwerfen). - Effort: S - Status: Resolved
- **GUARD-L1** - Low / CWE-362 / `src/ui/AgentSidebarView.ts:3212-3214` + `:2875-2903` - Risk: handleStop nullt den Controller synchron, die abgebrochene Loop drained aber bis zum nächsten Abort-Checkpoint (laufender Tool-Call, Approval-Wait: Sekunden bis Minuten) und ruft danach onComplete. Stop + Schnellwechsel: die späte onComplete-Closure pusht den Text des gestoppten Tasks in die NEUE Konversation und persistiert ihn dort (History-Kontamination). Vorbestehendes Verhalten, aber Restloch im Kontrakt des neuen Guards. - Remediation: draining-Flag (Stop setzt es, refuseWhileTaskRuns prüft es mit, onComplete/onError räumen es; Timeout-Fallback gegen Wedge) oder Generation-/conversationId-Check in der onComplete-Closure. - Effort: S - Status: Resolved
- **GUARD-I1** - Info / CWE-684 / `src/ui/AgentSidebarView.ts:3784` + `InlineToSidebarTransferService.ts:139-148` - Risk: Ein refused Import resolved als void; transfer() meldet ok:true und schließt das Inline-Panel. Heute toter Pfad (isBusy-Check mit identischem Prädikat direkt davor, kein await dazwischen; Inline-Conversation bleibt persistiert), latenter Contract-Hazard für FEAT-33-13 Parallel-Sessions. - Remediation: Outcome-Return oder typed throw statt silent void. - Effort: S - Status: Resolved

### Positivbefunde (Auswahl)

- Kein neuer Rendering-Sink: attempt_completion.result fließt durch denselben onText/MarkdownRenderer-Pfad wie gestreamter Text (identisches Trust-Level, keine Sanitization umgangen).
- Der Resume-Reset SCHLIESST einen Baseline-Ära-Tampering-Vektor: ein manipulierter Inflight-Snapshot mit gesetztem completionResult konnte vor dem Delta beim Resume attacker-controlled Markdown als Assistant-Message rendern lassen; jetzt wird das Feld beim Resume-Init unconditional genullt.
- M-1-Härtung deckt streamedTextChars korrekt (NUMERIC_STATE_KEYS: Missing->0, Non-Number->Snapshot-Reject, Clamp >= 0); kein NaN-Pfad.
- Kein Lockout: handleStop nullt synchron ohne Task-Kooperation; auch bei gewedgtem Task genügt ein Stop-Klick (kein Plugin-Reload nötig). Löschen nicht-aktiver Conversations bleibt frei.
- Guard-Abdeckung vollständig: alle vier user-erreichbaren Reassignment-Stellen guarded; Background-/Subtasks halten eigene History-Arrays und sind korrekt außen vor.

### Delta-Verdict und Re-Audit

0 P1, 0 P2, 2 P3 (Low) + 1 Info -- ALLE 3 im selben Zug Resolved (User-Entscheid "alle fixen"):

- **DELTA-0707B-L1 Resolved:** refuseWhileTaskRuns wird in loadConversation nach dem store.load-await und in deleteConversation im active-Branch nach den awaits erneut geprüft; bei Refusal werden die geladenen Daten verworfen bzw. bleiben die In-Memory-Arrays unter der laufenden Loop (der nächste Save legt die Conversation-Datei neu an).
- **GUARD-L1 Resolved:** taskDraining-Flag: handleStop setzt es (nur wenn ein Task lief), refuseWhileTaskRuns hält den Switch-Guard auch während des Drains, onComplete/onError räumen es; 30-s-Timeout-Fallback verhindert einen Lockout bei gewedgtem Task (dokumentiertes Restfenster nach Ablauf).
- **GUARD-I1 Resolved:** importConversation liefert Promise<boolean> (false = refused); SidebarHandshake-Contract angepasst, InlineToSidebarTransferService mappt Refusal auf { ok: false, reason: 'sidebar-busy' } und schließt das Panel NICHT. Neuer Contract-Test (RED-GREEN) in InlineToSidebarTransferService.test.ts.

Verifikation Re-Audit: Suite 4198 passed + 1 expected fail, tsc clean, geänderte Dateien lint-clean, Build + Deploy. **Delta-Rating bleibt Low / GREEN, jetzt mit 0 offenen Findings.**
