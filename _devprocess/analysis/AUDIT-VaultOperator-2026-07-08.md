<!-- See skills/security-audit/SKILL.md for how to fill -->

# Security Audit Report -- VaultOperator (Delta)

## Reasoned exception

113 Zeilen gegen Cap 65 (audit). Die Überschreitung stammt überwiegend aus der vollständigen Findings-Tabelle (H/M/L). Die Skill-Konvention (skills/project-conventions/SKILL.md#canonical-specs) nennt Findingtabellen explizit von der Cap ausgenommen; die aktuelle Script-Implementierung (tools/consistency-check.py, anders als beim backlog-header- oder plan-Key) setzt diese Ausnahme für den audit-Key nicht um.

| Field | Value |
|-------|-------|
| Project | VaultOperator |
| Date | 2026-07-08 |
| Branch | feature/set-block-anchors (agent-loop levers) |
| Scan Scope | Partial -- Branch-Delta (Agent-Loop-Levers) vs. 2026-07-07 Low/GREEN-Baseline; SAST + OWASP + OWASP-LLM + Zero-Trust + SCA-Delta |
| Baseline | 2026-07-07 Low/GREEN (AUDIT-VaultOperator-2026-07-07-delta2) |
| Risk Rating | **Medium (pre-fix) -> Low/GREEN (post-fix)** |

---

## Re-Audit Delta (Fix-Loop, 2026-07-08)

```
=== Re-Audit Delta ===
Before: 0 P1 | 1 P2 (M-1) | 1 P3 (L-1)
After:  0 P1 | 0 P2 | 0 P3
Resolved: M-1, L-1
New: none
Post-fix Overall Risk: LOW / GREEN
```

- **M-1 Resolved**: `sync-public.yml` now rebuilds the bundle without `pro-skills/` after the strip (`node esbuild.config.mjs production`, vault-deploy self-skips in CI) and re-commits the clean `main.js`, plus a fail-closed guard that aborts the public sync if the premium phrase is still present. Proven locally: rebuild without `pro-skills/` -> `grep -Fc 'Compact summary of a transcript' main.js` == 0; with it -> 1.
- **L-1 Resolved**: `blockAnchorMatcher` short-circuits a `find` over `MAX_FIND_CHARS` (2000) to `missed` before the alignment DP; `SetBlockAnchorsTool` rejects a batch over `MAX_ANCHORS` (500) fail-closed. 4118 tests green.

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, Zero-Trust, Quality) | 0 | 0 | 1 | 1 | 0 |
| SCA (Dependencies, Delta) | 0 | 0 | 0 | 0 | 0 |
| License Compliance | 0 | 0 | 0 | 0 | 0 |
| **Total (dedupliziert)** | **0** | **0** | **1** | **1** | **0** |

Das Delta bleibt in der Sache nahe an der Low/GREEN-Baseline, hebt sich aber durch einen bestätigten Medium-Befund auf ein Gesamtrating von **Medium**. Der Medium-Befund ist keine angreiferausnutzbare Schwachstelle der Nutzer-Runtime, sondern ein Confidentiality-Leak: die monetarisierten Pro-Skills werden neu in das git-getrackte `main.js` inlined, und die Public-Sync-Pipeline entfernt nur das Quellverzeichnis `pro-skills/`, ohne das Bundle vor dem Force-Push neu zu bauen. Alle übrigen geänderten I/O-Pfade (set_block_anchors, find_notes_by_type, Read-File-Budget, Search-Files-Clamp, Frontmatter-Echo, Busy-Gate) sind fail-closed und halten die bestehende `formatUntrustedContent`-Boundary sowie die Vault-Path-Containment-Regeln ein.

---

## Findings (nach Priorität)

### P1: Must Fix (Critical + High)

Keine.

### P2: Should Fix (Medium)

**M-1** - Medium / CWE-538, CWE-200 / `esbuild.config.mjs:149`, `.github/workflows/sync-public.yml:30/58`, getracktes `main.js` (auch `scripts/promote-to-test.sh:28`) - Risk: `esbuild.config.mjs` inlined das Verzeichnis `pro-skills/` in das git-getrackte `main.js`, und `sync-public.yml` entfernt vor dem `git push --force HEAD:main` nur das Quellverzeichnis (kein Rebuild, kein `rm main.js`), sodass der kompilierte Premium-Prompt-Text (verifiziert: "Compact summary of a transcript", "Strictly on the transcript, no interpretations", humanizer-/presentation-design-Phrasen; am Merge-Base `cfd17a0f` 0 Treffer, auf dem Branch verbatim vorhanden) im öffentlichen GitHub-Mirror landet. - Remediation: In `sync-public.yml` (und `promote-to-test.sh`) nach dem Strippen von `pro-skills/` das Bundle ohne Pro-Skills neu bauen (`npm ci && npm run build`) und committen, oder `main.js` aus dem Public-Push nehmen und im Public-Repo via `release.yml` sauber bauen. Verifikation: `git show vault-operator/main:main.js | grep -Fc 'Compact summary of a transcript'` == 0. - Effort: S - Status: **Resolved** (rebuild-after-strip + fail-closed guard in sync-public.yml)

### P3: Consider (Low + Info)

**L-1** - Low / CWE-400 / `src/core/tools/vault/blockAnchorMatcher.ts:196-211` (alignWindow-DP), erreicht via `resolveAnchor:311-313` / `bestMatches:275` / `applyAnchors:356`; Eintrittspunkt `SetBlockAnchorsTool.ts:84` (nur `Array.isArray` + `length>0`) - Risk: `set_block_anchors` prüft die Eingabegröße nicht: keine Obergrenze auf `anchors.length`, keine Längengrenze pro `find`. Ein nicht-exakt matchender (modellgenerierter bzw. vom untrusted ASR-Transkript beeinflusster) `find` treibt `alignWindow` in eine O(n·w)-DP mit zwei (n+1)×(w+1)-Matrizen, bis zu `MAX_CANDIDATE_POSTINGS=200` mal pro Anchor, synchron auf dem Electron-Renderer-Thread -- kann die UI einfrieren oder OOM auslösen. Der Exact-Match-Short-Circuit (`blockAnchorMatcher.ts:304-309`) neutralisiert das nicht (eine um ein Zeichen geänderte grosse Passage umgeht ihn). Blast-Radius auf eine Datei und CPU begrenzt (kein Vault-Escape, kein RCE), Gesamtgröße durch das Output-Token-Budget des Modells gedeckelt -- daher Low. - Remediation: Am Eintrittspunkt (`SetBlockAnchorsTool.ts:84`) fail-closed auf Größe prüfen: `anchors.length` ablehnen ab z.B. >500 und jeden `find` >2000 Zeichen ablehnen/truncaten (analog zu den `SearchFiles`-MAX-Caps). - Effort: S - Status: **Resolved** (MAX_FIND_CHARS=2000 short-circuit im Matcher + MAX_ANCHORS=500 Entry-Cap im Tool)

---

## SCA: Vulnerable Dependencies (Delta)

SCA-Delta = **0**. Keine neuen Runtime-Dependencies eingeführt; `blockAnchorMatcher` ist dependency-frei (reine String-/Regex-Logik). Die bestehende Baseline von 318 npm-Findings (2 critical, 6 high, 310 low) bleibt unverändert und ist laut den vorangegangenen Audits nicht runtime-exploitable (Bundle-Reality: Findings in Dev-/Build-Deps ohne Pfad in den ausgelieferten Renderer-Code). Kein Handlungsbedarf im Delta.

---

## Pro-Skills `source: pro` Trust-Boundary-Verdikt

**Die Trust-Boundary ist sicher (integritätsseitig unbedenklich); der offene Punkt ist reine Confidentiality, kein Trust-Boundary-Bruch.**

Der `source: pro`-Trust (Auto-Approval für Premium-Skills) existierte bereits vor diesem Branch (Merge-Base `cfd17a0f`, samt SECURITY-CONTRACT-Kommentar in `InvokeSkillTool.ts`). Dieser Branch fasst weder `InvokeSkillTool` noch das Pipeline-Trust-Set an. Der Pro-Skill-Prompt-Text ist first-party (herstellerautorisiert, zur Build-Zeit gebündelt), nicht aus dem Vault, aus User-Input oder aus untrusted Tool-Output abgeleitet -- `source: pro` als trusted zu behandeln ist damit korrekt und entspricht dem Contract ("nur von einem verifizierten Installer geschrieben"; der Build ist der Installer). Es entsteht kein neuer Integritäts- oder Injection-Pfad (untrusted Inhalte bleiben in `formatUntrustedContent` gekapselt). M-1 ist orthogonal: nicht, dass trusted-markierter Inhalt ausgeführt wird, sondern dass derselbe (korrekt trusted) Inhalt über das getrackte Bundle in den Public-Mirror gelangt und damit die Vertraulichkeit des Premium-Contents verletzt.

---

## Positive Findings

1. **Path-Containment vor jedem Zugriff**: `SetBlockAnchorsTool.ts:89` ruft `validateVaultRelativePath` und lehnt Traversal ab, bevor der erste `adapter.exists/read` oder `getAbstractFileByPath` läuft (Parity mit EditFileTool, AUDIT-034 H-1); Dot-/Hidden-Pfade über `atomicAdapterWrite`, indexierte Dateien über `vault.modify`, Auflösung via `found instanceof TFile` (:102) statt as-Cast.
2. **Untrusted-Content-Boundary intakt**: `SearchFilesTool` (per-line `clampMatchLine`) und `UpdateFrontmatterTool` (Re-Read-Echo) halten ihre Ausgabe weiter in `formatUntrustedContent('vault-search' / 'vault', ...)`, sodass geclampte Treffer und zurückgelesene Frontmatter-Werte innerhalb der System-Prompt-Sicherheitsgrenze bleiben (A03 korrekt, AUDIT-034 H-7 unverändert).
3. **Beschränkte Ressourcen ausser L-1**: `computeReadBudgetChars` clampt das Read-Budget auf [50k, 400k] und weiter auf `Math.min(start+budget, originalLength)`; `readAwareOutputCap` hält den flachen 60k-HARD-Cap für alle übrigen Tools inkl. MCP; `agentBusyGate.ts:43` hat eine erzwungene finite `maxWaitMs` (Default 90s) plus Cancel-Short-Circuit (CWE-835 clear); `src/_generated/` ist gitignored (`.gitignore:54`), der Leak ist auf das committete `main.js` begrenzt.

---

## Scope and Tools

- Tools: custom CWE-Pattern-Analyse, `npm audit --json`, `git diff` gegen Merge-Base `cfd17a0f`, Multi-Agent-Audit mit adversarialer Verifikation pro Finding.
- Files analyzed: 4 neue (`SetBlockAnchorsTool`, `blockAnchorMatcher`, `FindNotesByTypeTool`, `agentBusyGate`) + ~14 modifizierte (Read/Write-Tools, Pipeline, Materializer, esbuild, Prompt-Sections, bedrockConverse, MicroCompactor, SemanticIndexService, model-registry).
- Excluded: pre-existing Baseline-Code (in vorherigen Audits abgedeckt), `src/ui/settings/EmbeddingsTab.ts` (Parallel-Session-WIP, nicht sicherheitsrelevant), volle npm-Baseline (unverändert, SCA-Delta = 0).

---

## Audit Summary Block

```
=== Security Audit Result ===
Project:        VaultOperator
Date:           2026-07-08
Scope:          Partial -- branch delta (agent-loop levers) vs 2026-07-07 Low/GREEN baseline
Dimensions:     SAST | OWASP Top 10 | OWASP-LLM Top 10 | Zero-Trust | SCA-delta

Findings:       Critical 0 | High 0 | Medium 1 | Low 1 | Info 0
  M-1  CWE-538/200  pro-skills prompt text leaks to public mirror via tracked main.js  [Open]
  L-1  CWE-400      set_block_anchors O(n^2) fuzzy-match DoS, no size cap              [Open]

SCA delta:      0 (no new runtime deps; blockAnchorMatcher dependency-free)
                318-npm baseline unchanged, not runtime-exploitable
Trust boundary: source:'pro' = SAFE (first-party, integrity OK); M-1 is confidentiality, not a breach

Overall Risk:   MEDIUM
Verdict:        Near-baseline delta; one Medium IP-confidentiality leak in the public-sync
                pipeline raises the rating. No user-runtime exploit, no RCE, no vault escape.
                Fix M-1 in sync-public.yml before next public push; L-1 hardening low urgency.
=== End Security Audit Result ===
```
