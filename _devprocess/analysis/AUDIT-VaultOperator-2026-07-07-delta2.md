<!-- See skills/security-audit/SKILL.md for how to fill -->

# Security Audit Report (Delta 2)

## Reasoned exception

90 Zeilen gegen Cap 65 (audit). Die Überschreitung stammt überwiegend aus der vollständigen Findings-Tabelle (H/M/L). Die Skill-Konvention (skills/project-conventions/SKILL.md#canonical-specs) nennt Findingtabellen explizit von der Cap ausgenommen; die aktuelle Script-Implementierung (tools/consistency-check.py, anders als beim backlog-header- oder plan-Key) setzt diese Ausnahme für den audit-Key nicht um.

| Field | Value |
|-------|-------|
| Project | Vault Operator (Obsidian Agent) |
| Date | 2026-07-07 |
| Scan Scope | Delta-Audit: dev-Commits 3a1ee0ba..bdcc6352 (Review-Bot-Pass 08686a20, FIX-26-99-03-Capture acd29b9d, Fix-Merge 73380ede/bdcc6352) plus SCA-Abgleich. Phasen: SAST, OWASP Top 10 (delta-relevant), OWASP LLM Top 10 (delta-relevant), SCA, Zero Trust + Quality. |
| Risk Rating | Low |

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, Zero Trust, Quality) | 0 | 0 | 1 | 2 | 1 |
| SCA (Dependencies) | 0 | 0 | 0 | 0 | 0 (Delta) |
| License Compliance | 0 | 0 | 0 | 0 | 0 |
| Total | 0 | 0 | 1 | 2 | 1 |

Das Delta seit Release 3.2.1 besteht aus dem mechanischen Review-Bot-Pass
(46 Findings, überwiegend eslint-disable-Reduktion, window.setTimeout-
Typisierung, Typ-Verschärfungen), einem Backlog-Capture ohne Code und dem
heutigen Fix-Merge (FIX-05-02-04, IMP-01-04-01/02, IMP-19-31-02). Ein
Medium-Finding (fehlende untrusted-content-Boundary in read_document,
durch den neuen Plaintext-Fallback verschärft) und zwei Low-Findings
wurden im Fix-Loop direkt resolved. SCA-Delta ist 0 (package.json und
package-lock.json unverändert; die 321 vorbestehenden npm-Findings sind
in AUDIT-VaultOperator-2026-07-05.md mit Bundle-Reality-Bewertung
dokumentiert: 0 runtime-exploitable).

---

## Findings (nach Priorität)

### P1: Must Fix (Critical + High)

- Keine.

### P2: Should Fix (Medium)

- **M-1** - Medium / CWE-1427 (Improper Neutralization for LLM Prompting) / `src/core/tools/vault/ReadDocumentTool.ts:157` - Risk: read_document lieferte geparste Dokumente und (neu, IMP-01-04-02) rohe Vault-Markdown-Inhalte OHNE die untrusted-content-Boundary, die read_file seit AUDIT-034 L-15 setzt; eine präparierte Note konnte die Prompt-Injection-Grenze per Tool-Wahl umgehen - Remediation: execute() auf formatUntrustedContent umgestellt (source=vault für Pfad-Reads, source=attachment für Chat-Attachments; Ursprungsdatei wandert in das path-Attribut) - Effort: S - **Status: Resolved** (Test: ReadDocumentTool.plaintext.test.ts asserts Boundary-Tag)

### P3: Consider (Low + Info)

- **L-1** - Low / CWE-20 (Improper Input Validation) / `src/core/tools/vault/ReadFileTool.ts:157` - Risk: nicht-numerischer offset-Parameter (NaN) propagierte durch Math.max/slice und lieferte still einen leeren Inhalt statt eines Fehlers - Remediation: Number.isFinite-Guard mit actionable Error - Effort: S - **Status: Resolved** (Test: rejects non-numeric offsets)
- **L-2** - Low / CWE-1078 (Inappropriate Source Code Style) / `src/core/memory/EmbeddingService.ts:124` - Risk: rohes NUL-Byte (0x00) als LRU-Key-Separator machte die Datei für git binär; Diffs und Code-Reviews auf dieser Datei waren blind (der Review-Bot-Pass-Diff war als "Binary files differ" unreviewbar) - Remediation: rohes Byte durch Backslash-u0000-Escape ersetzt (semantisch identisch, Datei wieder ASCII) - Effort: S - **Status: Resolved**
- **I-1** - Info / -- / `src/util/scheduleRecurring.ts:47` - Risk: scheduleRecurring schluckt Tick-Exceptions by design; Fehler im Iframe-Heap-Sampler (FIX-05-02-04) wären unsichtbar, der Sampler läuft aber weiter und das 30s-Execution-Timeout bleibt als zweite Verteidigungslinie - Remediation: keine (akzeptiert, projektweites Muster; Defense-in-Depth vorhanden) - **Status: Confirmed (accepted)**

Positive findings:

1. Der Review-Bot-Pass entfernt File-Level-eslint-disables für no-unsafe-* in 6 Provider-Dateien und ersetzt sie durch gezielte Type-Guards (anthropic.ts countTokens-Guard) -- die statische Analysefähigkeit der Boundary-Files steigt.
2. FIX-05-02-04 fügt mit `src/__tests__/noIntervalLiterals.test.ts` einen Invarianten-Test hinzu, der die Klasse "Post-Build-Rename bricht Runtime-Call-Site" dauerhaft verhindert (fail-closed Quality Gate statt Konvention).
3. Die neuen Tool-Pfade (read_file offset, read_document Fallback) validieren Eingaben am Eintritt und bleiben hinter validateVaultRelativePath bzw. dem Vault-Index (kein adapter-Fallback im neuen Code, kein Traversal-Vektor).

---

## SCA: Vulnerable Dependencies

Delta: package.json und package-lock.json sind zwischen 3a1ee0ba und
bdcc6352 unverändert -- keine neuen, keine entfernten Advisories.

Bestand (unverändert, Referenz AUDIT-VaultOperator-2026-07-05.md):
321 npm-Findings (2 Critical, 6 High, 313 Low), davon 0 runtime-
exploitable nach Bundle-Reality-Analyse (dev-only Toolchain, nicht
gebundelte Pfade, optionale Office-Libs). Kein erneutes Listing hier;
Maßnahmenplan bleibt der Dependency-Housekeeping-Pass (DEBT-SCA).

| Package | Version | CVE | Severity | Fix Version |
|---------|---------|-----|----------|-------------|
| (Delta leer) | -- | -- | -- | -- |

## License Compliance

Keine Dependency-Änderungen im Delta, keine neuen Lizenzen. Status wie
AUDIT-VaultOperator-2026-07-05.md: OK.

| Package | License | Risk |
|---------|---------|------|
| (Delta leer) | -- | OK |

---

## Scope and Tools

- Tools: git diff/log (Delta-Bestimmung), grep-basierte CWE-Patterns auf den geänderten Dateien, npm audit --json (SCA-Abgleich), Python-Byte-Analyse (EmbeddingService-Binär-Befund), vitest (Regressionslauf 4208 passed).
- Files analyzed: 30 geänderte Dateien aus 3a1ee0ba..bdcc6352 (src/api/, src/core/agent/, src/core/sandbox/, src/core/skills/, src/core/storage/, src/core/tools/vault/, src/ui/, bundled-skills/meeting-summary/, esbuild.config.mjs-Kontext).
- Excluded: Nicht geänderte Codebasis (zuletzt vollständig auditiert in AUDIT-VaultOperator-2026-07-05.md); Penetration-Testing; forked-kilocode/ (Referenz, nicht gebundelt); _devprocess/ (Doku).
