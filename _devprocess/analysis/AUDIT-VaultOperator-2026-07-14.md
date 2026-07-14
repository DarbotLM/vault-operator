# Security Audit Report

## Reasoned exception

Über dem audit-Cap (65 Zeilen) wegen der vollständigen Findings-Tabelle (H/M/L). Die Skill-Konvention (skills/project-conventions/SKILL.md#canonical-specs) nimmt Findingtabellen von der Cap aus; die Script-Implementierung setzt das für den audit-Key nicht um.

| Field | Value |
|-------|-------|
| Project | Vault Operator (obsidian-agent) |
| Date | 2026-07-14 |
| Scan Scope | Full (SAST, OWASP Top 10, OWASP LLM Top 10, SCA, Zero Trust). Delta seit AUDIT-2026-07-08: 143 Commits, 184 src-Dateien, +18.663 Zeilen. Schwerpunkt EPIC-44 Approval-Governance. |
| Risk Rating | **High (pre-fix) -> Low/GREEN (post-fix)** |
| Branch | dev (read-only Audit, keine Branch-Rotation wegen laufender Doku-Änderungen im Working Tree) |

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, LLM, Zero Trust) | 0 | 3 | 3 | 5 | 3 |
| SCA (Dependencies) | 0 | 0 | 0 | 0 | 0 |
| License Compliance | 0 | 0 | 0 | 0 | 0 |
| Total | 0 | 3 | 3 | 5 | 3 |

Das Approval-Governance-System aus EPIC-44 ist im Kern solide gebaut (fail-closed checkApproval, Effekt-Registry, Drift-Tests, Kill-Switch), hatte aber eine **Governance-Asymmetrie**: die Sandbox schützt die Config-Zone (configDir + Agent-Secrets) vollständig read+write, der normale Tool-Pipeline-Pfad und der MCP-Pfad taten das nicht. Zwei unabhängige Audit-Agenten (SAST + OWASP) konvergierten auf dieselbe Wurzel. Alle drei High-Findings und die drei Mediums sind gefixt und getestet; vier der fünf Lows ebenfalls, das fünfte (L-5) ist als Backlog-Row deferred (Remediation riskanter als das nicht agent-erreichbare Finding). SCA: 0 von 325 npm-Findings sind im ausgelieferten Bundle runtime-exploitable (empirisch gegen die Build-Artefakte belegt).

---

## Findings (nach Priorität)

### P1: Must Fix (Critical + High) -- alle Resolved

- **H-1** Resolved -- High / CWE-284 -> CWE-94 / `IgnoreService.ts:45`, `WriteFileTool.ts:191`, `ToolExecutionPipeline.ts:990` - Risk: `write_file`/`edit_file` konnten in `.obsidian/plugins/*/main.js` (RCE beim Reload) und die eigene `data.json` (autoApproval-Flags) schreiben, ohne durch das config/self-modify-Gate zu laufen. - Remediation: `isIgnored` blockt configDir jetzt komplett read+write; validatePaths und MCP erben das. - Effort: M
- **H-2** Resolved -- High / CWE-522 / `mcpPathValidation.ts:38`, `IgnoreService.ts:72`, `agentFolderGuard.ts` - Risk: `read_file`/`execute_vault_op` (remote via MCP) konnten `.vault-operator/data/settings.json` (Provider-apiKeys im safeStorage-Fallback, MCP-Auth-Header Klartext) und jede `plugins/*/data.json` lesen; der Schutz war write-only. - Remediation: neue `isAgentSecretPath` (config-zone minus tmp) read+write in `isIgnored`; MCP-configDir-Block auf read+write erweitert. - Effort: M
- **H-3** Resolved -- High / CWE-178 / `agentFolderGuard.ts:28`, `SandboxBridge.ts:457`, `IgnoreService.ts` - Risk: case-sensitiver Deny-Vergleich; `.Vault-Operator/...` bzw. `.Obsidian/...` umging die Zone auf macOS/APFS, Windows/NTFS, iOS -> Provenance-Manifest fälschbar (bricht Pro-Skill-Trust), data.json schreibbar. - Remediation: alle Deny-Vergleiche case-insensitiv (root-match toLowerCase, Ausnahmen case-sensitiv fail-closed). - Effort: S

### P2: Should Fix (Medium) -- alle Resolved

- **M-1** Resolved -- Medium / CWE-74 (LLM01) / `BaseTool.ts:139`, `McpBridge.ts:554`, `AttachmentHandler.ts:199` - Risk: `formatUntrustedContent` escapte nur Attribute; ein Body mit `</untrusted-content>` konnte die Trust-Boundary vorzeitig schließen und Instruktionen injizieren (Tool-Pfad ungeschützt, Inline-Pfad war es schon). - Remediation: zentrale `defangBoundaryTags` strippt literale Wrapper-Tags in allen Emittern. - Effort: S
- **M-2** Resolved -- Medium / CWE-74 (LLM01) / `WebSearchTool.ts:108`, `securityBoundary.ts:31` - Risk: `web_search`-Ergebnisse (Dritt-Webseiten-Snippets, SEO-poisonbar) lagen außerhalb der Wrapper-Enumeration und der starken Sentinel-Abwehr. - Remediation: `trust="user-data"`-Marker + Feld-Defang + `<web_search>` in die securityBoundary-Enum. - Effort: S
- **M-3** Resolved -- Medium / CWE-409 / `extractZip.ts:109` - Risk: Zip-Bomb-Guard summierte die angreiferdeklarierte Uncompressed-Size vor der Dekompression; ein `uncompressedSize=0`-Header passierte den Cap. Kein Entry-Count-Limit. - Remediation: reale Byte-Zählung während der Extraktion + MAX_ENTRIES=10000. - Effort: S

### P3: Consider (Low + Info)

- **L-1** Resolved -- Low / CWE-116 / `AttachmentHandler.ts:324` - Ordner-Mention-Pfadliste roh im `<attached_folder>`-Block; bösartiger Dateiname mit `</attached_folder>` konnte injizieren. Fix: Pfade via escapeXmlAttr. Effort: S
- **L-2** Resolved -- Low / CWE-918 / `providerUrlGuard.ts:111` - integer/hex-kodierte IMDS (`http://2852039166/`) umging BLOCKED_HOSTNAMES im custom-Provider-Zweig. Fix: normalizeIpv4Encoding vor der Denylist. Effort: S
- **L-3** Resolved -- Low / CWE-532 / `ReadAgentLogsTool.ts:106` - `read_agent_logs` gab den prozessweiten Console-Ring ungefiltert + auto-approved zurück. Fix: sanitizeErrorMessage-Redaction + untrusted-Boundary. Effort: S
- **L-4** Resolved -- Low / CWE-22 / `pathValidation.ts:22` - `validateVaultRelativePath` lehnte Drive-Letter/UNC nicht ab (Guard-Divergenz zu assertSafeVaultPath). Fix: Rejection gespiegelt. Effort: S
- **L-5** Deferred (SEC-20260714-L5) -- Low / CWE-284 / `main.ts:1662`, `Stufe3Hooks.ts:102` - zwei Plugin-Hintergrundjobs (BA-25 auto-triage, Stufe3 webUpdatePass) rufen `tool.execute()` direkt und umgehen die Pipeline. Nicht agent-/modell-steuerbar (autoTrigger default off), feste interne Pfade, web_search read-only. Der Pipeline-Umbau würde die Jobs durch checkApproval zwingen (auto-deny bei ihrem noButtonClicked-Callback) und sie brechen; Remediation riskanter als das Finding. Deferred mit Backlog-Row. Effort: M
- **I-1/I-2/I-3** Info -- console.debug mit Error-Objekten in Best-Effort-Token-Revocation, Redaction nur am Telemetry-Sink, Checkpoint-Restore-Snippet-Logging. Kein praktischer Leak (eigener Inhalt / Provider echoen keine Keys). Keine Aktion.

---

## SCA: Vulnerable Dependencies

**0 von 325 npm-Findings sind im ausgelieferten Plugin runtime-exploitable** (bestätigt gegen main.js, office-bundle.js, reranker-bundle.js, mcp-server-worker.js -- Unique-Lib-Strings = 0). Die "6 critical / 5 high" sind Policy-Tier-Inflation des EnBW-Nexus-Proxys (nexusiq.enbw.com remappt CVSS 7.5 High -> Tier critical); die 314 low tragen `Architecture-Quality` (Komponenten-Alter, kein CVE).

| Package | Sev (Nexus) | Runtime/Dev | Im Bundle | Verdict |
|---------|-------------|-------------|-----------|---------|
| adm-zip, image-size, protobufjs, js-yaml, brace-expansion, @eslint/eslintrc | critical/high | Dev bzw. transitiv unter tree-geshaktem Pfad | Nein | False Positive |
| express, express-rate-limit | high | transitiv (MCP-SDK Server-Hälfte) | Nein (Client-only) | False Positive |
| @modelcontextprotocol/sdk | high | direkt | nur Client-Transports | Mitigated |
| pptxgenjs, onnxruntime-web | critical | Optional-Asset | JS ja, verwundbares Dep tree-geshaked | Mitigated (Info-Hygiene L-6..L-8) |

## License Compliance

Alle 22 Runtime-Dependencies permissiv (MIT / Apache-2.0 / BSD-3). Einziger Dual-Fall jszip `(MIT OR GPL-3.0)`, unter MIT genutzt. Kein reines GPL/AGPL. Sauber für ein permissiv lizenziertes Plugin.

---

## Scope and Tools

- Tools: 5 parallele Audit-Agenten (SAST-Approval-Kern, OWASP Top 10 + Zero Trust, OWASP LLM Top 10, SCA Bundle-Reality, Delta-Review), custom CWE-Patterns, `npm audit --json`, adversariale Gegenverifikation der Fixes.
- Files analyzed: gesamter src/-Delta seit 2c89ec75 (184 Dateien), Fokus src/core/governance, src/core/tools, src/core/tool-execution, src/mcp, src/core/sandbox, src/api/providers.
- Excluded: Penetration-Testing, Compliance-Zertifizierung. Bekannt-akzeptiert: Relay-Token-in-URL für externe AI-Clients (SEC-20260705-L1, bewusster Design-Trade-off, AI-Clients unterstützen nur "Auth: None").

## Re-Audit-Nachtrag: Rest-Lücke im eigenen Fix (BYP-1)

Ein adversariales Re-Audit der drei High-Fixes fand, dass Fix A auf einer falschen Invariante ruhte ("alle Pfad-Tools laufen über validatePaths -> isIgnored"). `PATH_INPUT_KEYS` war unvollständig: 8 Tools (ingest_document, ingest_deep, ingest_triage, create_excalidraw/drawio/docx/xlsx/pptx) führen ihre Pfade unter source_path/output_path/source_uri statt `path` und umgingen die Governance komplett -- ein direkter, agent-erreichbarer Bypass der .obsidian-agentignore/.obsidian-agentprotected-Grenze und ein latentes Re-Opening von H-1/H-2. Ein zweiter, unabhängiger Treffer (semantic_search folder) kam beim Completeness-Test dazu.

- **BYP-1** Resolved -- High / CWE-284/CWE-22 / `ToolExecutionPipeline.ts:948` - Fix: 9 Tools in PATH_INPUT_KEYS registriert, vault://-Prefix-Stripping in validatePaths, plus `pathInputKeysCompleteness.test.ts` der jeden pfadartigen Schema-Key gegen die Liste pint (schließt die Drift-Klasse strukturell, die schon FIX-44-51 traf).
- **BYP-2** Resolved -- Low / CWE-23 / `IgnoreService.ts:74` - `normalize` kollabierte `..` nicht; isIgnored lehnt `..`-Segmente jetzt fail-closed ab.
- **BYP-4** Resolved -- Low / CWE-22 / `extractZip.ts:269` - `isDangerousPath` normalisiert Backslashes jetzt vor dem Segment-Split (Windows-Zip-Slip).
- **BYP-3** Accepted -- Low / CWE-59 - Symlink-Bypass ohne realpath-Auflösung; Precondition ist lokaler FS-Zugriff (außerhalb des agent-erreichbaren Threat-Models). Nicht gefixt.

## Verifikation

Volle Test-Suite 4722 passed + 1 expected fail (451 Files), +9 neue Regressionstests (Config-Zone read+write+case, Boundary-Defang, integer-IP-IMDS, PATH_INPUT_KEYS-Completeness). tsc clean. Zwei adversariale Re-Audit-Runden: die erste fand BYP-1, die zweite verifiziert die BYP-Fixes (Ergebnis im HANDOFFS-Eintrag).
