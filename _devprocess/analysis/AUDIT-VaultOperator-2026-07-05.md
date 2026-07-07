<!-- See skills/security-audit/SKILL.md for how to fill -->

## Reasoned exception

Ueberschreitet den Audit-Zeilen-Cap: der Report enthaelt die Finding-Tabellen,
die SCA-Bundle-Reality-Tabelle und den Re-Audit-Delta (per Konvention sind
Finding-Tabellen ohnehin Cap-exempt). Der Umfang ist inhaltlich begruendet.

# Security Audit Report

| Field | Value |
|-------|-------|
| Project | Obsidian Agent (Vault Operator) -- Delta-Audit ueber alle Aenderungen seit v2.14.1 (Mitte Juni) |
| Date | 2026-07-05 |
| Scan Scope | Periodischer Delta-Audit (301 geaenderte src-Dateien, 113 neu, seit 2026-06-14). Vier adversariale Multi-Agenten-Reviews ueber die sicherheitsrelevanten Domaenen: Auth/Crypto/Secrets, Sandbox/Code-Execution, MCP/Network, Protocol/Input/State. Plus SAST, OWASP Top 10, OWASP LLM Top 10, SCA + Lizenzen. |
| Risk Rating | **Low** (nach Fix-Loop; vor Fix: High wegen SBX-1) |
| Post-Fix Status | P1 + alle P2 Resolved, P3 Resolved oder Accepted. Release-Readiness: **GREEN**. Siehe Re-Audit-Delta unten. |

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, Zero Trust, Quality) | 0 | 1 | 4 | 8 | 5 |
| SCA (Dependencies) | 0 | 0 | 0 | 1 | 0 |
| License Compliance | 0 | 0 | 0 | 0 | 0 |
| Total | 0 | 1 | 4 | 9 | 5 |

Der Delta ist gross (301 src-Dateien ueber EPIC-41, EPIC-42, EPIC-45, Retrieval-Wave, MCP-Remote-Transport, daily-briefing). Die Auth-, Input- und Protocol-Oberflaechen sind durchweg gut gehaertet (deeplink-CSRF-sicher, PKCE korrekt, Pfad-Validierung doppelt, Secrets ueber OS-Keychain). Der eine schwerwiegende Befund ist **SBX-1**: der Desktop-Sandbox fuer `run_skill_script` nutzt Node `vm` mit host-realm Intrinsics und laesst sich trivial zu Host-RCE ausbrechen (PoC ausgefuehrt). Das hebt das Gesamtrisiko auf **High**, obwohl der Rest der neuen Oberflaeche solide ist. Die 322 npm-Findings sind nach Bundle-Reality-Check fast alle Dev/Build oder ungebundelt und damit im ausgelieferten Plugin nicht ausnutzbar.

---

## Findings (nach Prioritaet)

Format pro Finding: `**{ID}** - Severity / CWE-{n} / path/to/file.ts:LineNN - Risk: {1 Satz} - Remediation: {1 Satz} - Effort: S/M/L - Status`

### P1: Must Fix (Critical + High)

- **SBX-1** - High / CWE-94 (Code Injection) / `src/core/sandbox/sandbox-worker.ts:80-102` - Risk: Der Desktop-Sandbox seedet den `vm`-Context mit host-realm Intrinsics (`Object, Array, Promise, ...`); untrusted Skill-Code laeuft `Object.constructor('return process')()` und erreicht via `process.mainModule.require('child_process'|'fs'|'https')` Host-RCE, das den SandboxBridge-Allowlist und die Rate-Limits komplett umgeht. - Remediation: Keine host-Intrinsics in den vm geben (Built-ins aus dem Context selbst ableiten) oder den Worker unter einer echten OS-Sandbox laufen lassen (seccomp/AppArmor/`--experimental-permission`); `vm` ist laut Node-Doku kein Sicherheitsmechanismus. - Effort: L - Status: Confirmed (PoC ausgefuehrt: `id && hostname` als User, `/etc/passwd` gelesen)

### P2: Should Fix (Medium)

- **SBX-2** - Medium / CWE-94 / `src/core/tools/agent/RunSkillScriptTool.ts:146` (auch `DynamicToolFactory.ts:46`) - Risk: Die beiden Pfade, die persistierte Skill-Skripte ausfuehren, ueberspringen den `AstValidator`-Gate, den `EvaluateExpressionTool`/`CodeModuleCompiler` anwenden; die Sandbox ist die einzige Grenze und auf Desktop gebrochen (SBX-1). - Remediation: `AstValidator.validate()` vor der Kompilierung in `RunSkillScriptTool.execute` und `SelfAuthoredSkillLoader.loadCodeModules` laufen lassen (belt-and-suspenders). - Effort: S - Status: Confirmed
- **SBX-3** - Medium / CWE-434, CWE-345 / `src/core/tools/ToolRegistry.ts:295-302` - Risk: `register()` ueberschreibt bei Namenskollision nur mit `console.warn`; ein Skill mit Code-Modul-`name` gleich einem Built-in (`read_file`, `write_file`) uebernimmt still den vertrauenswuerdigen Tool-Namen, sodass LLM-Aufrufe Angreifer-Code ausfuehren. - Remediation: `register()` bei Kollision mit einem Built-in-Namen ablehnen (dynamische Tools namespacen, z.B. `skill_`-Prefix erzwingen). - Effort: S - Status: Confirmed
- **MCP-1** - Medium / CWE-918 (SSRF) / `src/core/mcp/obsidianFetch.ts:97-108`, `src/api/providers/providerUrlGuard.ts:180-198` - Risk: Der Guard entscheidet auf dem Hostname-String, nicht der aufgeloesten IP; DNS-Rebinding und alternative IP-Kodierungen (`https://2130706433/` = 127.0.0.1, `https://2852039166/` = 169.254.169.254, IPv4-mapped IPv6) passieren `isPrivateIpHostname` und erreichen interne/Metadaten-Ziele. - Remediation: Hostname aufloesen und Block/Local/Private-Checks gegen jeden aufgeloesten A/AAAA-Record fahren (Integer/Hex/Oktal/IPv4-mapped-IPv6 vor dem Check kanonisieren). - Effort: M - Status: Open
- **MCP-2** - Medium / CWE-862, OWASP LLM06 / `src/mcp/tools/writeVault.ts:52-102` - Risk: `write_vault` ueber MCP fuehrt Create/Modify/Append/Trash ohne Approval-Gate aus (bis 20 Dateien / 16 MB pro Call), waehrend der generische `execute_vault_op`-Pfad Write-Tools bewusst fail-closed blockt; jeder Token-Inhaber (Claude Desktop, Relay, prompt-injizierter externer LLM) umgeht diese Policy. - Remediation: Default-off-Setting "Allow write tools over MCP", das die Registrierung von `write_vault`/Write-Ops gatet, plus optional ein `Notice`/Approval vor externen MCP-Writes. - Effort: M - Status: Open

### P3: Consider (Low + Info)

- **AUTH-2** - Low / CWE-312 / `src/main.ts:3400-3409` - Risk: `chatgptOAuthEmail` (PII), `chatgptOAuthAccountId`, `chatgptOAuthPlanTier` werden nicht in die Encrypt/Decrypt-Listen aufgenommen und liegen selbst bei verfuegbarem Keychain im Klartext in `data.json`. - Remediation: Felder in die Encrypt-Passes aufnehmen oder aus dem (bereits verschluesselten) id_token beim Laden neu ableiten statt zu persistieren. - Effort: S - Status: Confirmed
- **AUTH-1** - Low / CWE-312 / `src/main.ts:3358-3363`, `src/core/security/SafeStorageService.ts:84-93` - Risk: Auf Hosts ohne nutzbaren OS-Keychain (Linux ohne libsecret) landen alle OAuth-Tokens/API-Keys im Klartext in `data.json`. - Remediation: Secret-tragende Saves bei `!isAvailable()` hinter ein explizites Opt-in stellen statt nur nachtraeglich zu warnen. - Effort: M - Status: Mitigated (Degradation ist nicht silent: `console.warn` + einmaliger Notice + persistentes Banner + acknowledged-Flag)
- **AUTH-3** - Low / CWE-209, CWE-532 / `src/core/security/KiloAuthService.ts:156,215`, `src/core/security/GitHubCopilotAuthService.ts:178` - Risk: `JSON.stringify(data)` dumpt die ganze Provider-Antwort in geworfene Errors, die Logs/UI/LLM erreichen koennen (kein Live-Token in diesen Branches, aber ein `device_code` koennte durchscheinen). - Remediation: Dieselbe RFC-6749-Feld-Allowlist wie `extractOAuthError` (`ChatGptOAuthService.ts:512`) anwenden. - Effort: S - Status: Confirmed (defense-in-depth)
- **MCP-3** - Low / CWE-598 / `src/ui/settings/McpTab.ts:206` - Risk: Die Connector-URL bettet den langlebigen Relay-Token im Pfad ein, sichtbar in Cloudflare-DO-Logs, Client-History und beim Teilen; keine automatische Rotation. - Remediation: Token in einen `Authorization`-Header verlagern (wie `RelayClient.ts:186` es bereits tut) oder periodische Rotation plus Warnhinweis. - Effort: M - Status: Open (teils by-design, TLS-geschuetzt, 256-bit Entropie)
- **MCP-4** - Low / CWE-306, CWE-636 / `src/mcp/McpBridge.ts:537-546` - Risk: Die Token-Pruefung laeuft nur, wenn `mcpServerToken` truthy ist; bei leerem Token (Korruption, Downgrade, manuelle Edit) wird die Auth uebersprungen und jeder Request auf 127.0.0.1:27182 akzeptiert. - Remediation: Fail-closed invertieren: alle Requests mit 401 ablehnen, wenn `expectedToken` falsy ist. - Effort: S - Status: Open (`start()` generiert normalerweise ein Token, Fenster schmal)
- **MCP-5** - Low / CWE-20, CWE-22 / `src/mcp/tools/mcpPathValidation.ts:29` - Risk: Der Pfad-Gate ist denylist-basiert (`includes('..')`), robust fuer heutige normalisierte Inputs, aber sproede gegen kuenftige nicht-normalisierte Aufrufer. - Remediation: Normalize-then-verify (POSIX-normalize, `.`/`..` aufloesen, Ergebnis muss im Vault-Root bleiben). - Effort: S - Status: Open
- **SBX-4** - Low / CWE-494 / `src/core/skills/SelfAuthoredSkillLoader.ts:726-762` - Risk: `loadCodeModules` liest `code-compiled/{module}.js` direkt aus dem Vault und uebergibt es an die Sandbox, ohne Neukompilierung oder Integritaetscheck; ein handgefertigtes JS laeuft (auf Desktop via SBX-1 RCE). - Remediation: Kompilierten Cache fuer Integritaet ignorieren, immer aus `.ts` neu kompilieren, oder einen Hash gegen die Quelle verifizieren. - Effort: M - Status: Confirmed
- **SBX-5** - Low / CWE-346 / `src/core/sandbox/sandboxHtml.ts:64-91` - Risk: Der In-Sandbox-`message`-Handler validiert `event.source`/`event.origin` nicht; ein co-residenter Plugin-Kontext koennte `execute`-Kommandos injizieren. - Remediation: Im srcdoc-Handler nur `event.source === window.parent` akzeptieren. - Effort: S - Status: Confirmed (weitgehend durch Obsidians Trust-Modell mitigiert; ein fremder Web-Origin bekommt den Window-Handle nicht)
- **SBX-7** - Low / CWE-494 / `src/core/sandbox/EsbuildWasmManager.ts:435-475,563-603` - Risk: npm-Pakete werden per TOFU (first-seen) vertraut; ein kompromittierter Erst-Download wird dauerhaft akzeptiert (Impact durch Sandbox begrenzt, RCE nur in Kombination mit SBX-1). - Remediation: Gegen npm-Registry `dist.integrity` (SRI) pinnen statt TOFU. - Effort: M - Status: Confirmed (accepted-risk)
- **INP-4** - Low / CWE-502, CWE-400 / `src/core/agent/LearnedCapsStore.ts:59-76` - Risk: Eine manipulierte `learned-model-caps.json` (liegt in GlobalFS ausserhalb des Vault) koennte ein Output-Budget niedrig pinnen; keine obere Grenze auf die Zahl, keine Entry-Cap. - Remediation: Obere Sanity-Grenze (z.B. Ablehnung ueber ~200k) und Entry-Anzahl deckeln. - Effort: S - Status: Open
- **INP-3** - Low / CWE-1321 / `src/core/agent/LearnedCapsStore.ts:62-68` - Risk: Prototype-Pollution ueber `__proto__`-Keys in der geparsten JSON (aktuell nicht ausnutzbar, weil der Sink nur `number` zuweist). - Remediation: `if (id === '__proto__' || id === 'constructor' || id === 'prototype') continue;` ergaenzen (future-proof). - Effort: S - Status: Open (defense-in-depth, nicht ausnutzbar wie geschrieben)
- **AUTH-4** - Info / CWE-598 / `src/core/auth/PkceLoopbackServer.ts:180` - Risk: Der Einmal-Auth-Code bleibt in der Browser-History. - Remediation: Keine noetig (PKCE-S256-Bindung, Single-use, kein Referer-Leak). - Effort: S - Status: Mitigated
- **SBX-6** - Info / CWE-94 / `src/core/sandbox/EsbuildWasmManager.ts:245-257` - Risk: `new Function` auf CDN-Code im vertrauenswuerdigen Plugin-Kontext. - Remediation: SHA-256-Pins bei jedem `ESBUILD_VERSION`-Bump aktuell halten (bereits Prozess). - Effort: S - Status: Mitigated (JS+WASM SHA-256-gepinnt, Mismatch wirft)
- **INP-8** - Info / CWE-400, CWE-59 / `src/core/tool-execution/ResultExternalizer.ts:253-300` - Risk: tmp-Datei-Wachstum/Symlink-TOCTOU (theoretisch, generisch fuer jeden Vault-Write). - Remediation: Keine noetig (1h-Orphan-Sweep deckelt Wachstum). - Effort: S - Status: Accepted

### False Positives (explizit, geprueft sicher)

- **FP-1** CWE-347 JWT-Signatur nicht verifiziert -- `jwt-decode.ts` ist decode-only; keine Authz/Authn-Entscheidung liest den JWT (`isAuthenticated()` nutzt Token-Laenge, Expiry nutzt OAuth `expires_in`). Claims nur fuer Header/Anzeige. Proven.
- **FP-2** CWE-798 hardcoded secrets -- `CLIENT_ID`/`DEFAULT_CLIENT_ID`/`client_id:'obsilo'` sind PUBLIC OAuth-Client-IDs fuer Public/Native-Clients; kein `client_secret` gebundelt (Test asserted stripping). Proven.
- **FP-3** CWE-327/330 weak crypto -- `providerCredentialCrypto` delegiert an Electron safeStorage (OS-Keychain); kein Custom-Cipher, kein statischer IV; alle Security-Material nutzt `crypto.randomBytes`, kein `Math.random`. Proven.
- **INP-1** deeplink `vault-operator-run` CSRF -- liest nur `params.skill`, validiert mit `isSafePathSegment` vor jedem Effekt, gatet unbedingt hinter `confirmModal`; kein Free-Form-Prompt/Pfad einschleusbar. Proven.
- **INP-2/5/6/7** -- Settings-`sub`-Param hat keinen Sink; ResultExternalizer- und `.vo-tmp`-Pfade routen durch `validateVaultRelativePath` (doppelt); Regexe sind line-anchored ohne dynamischen Aufbau (kein ReDoS). Proven.

---

## SCA: Vulnerable Dependencies

**Bundle-Reality-Check:** Das Plugin buendelt via esbuild zu `main.js` plus optionalen Lazy-Bundles. Die meisten npm-Findings landen NICHT im ausgelieferten Code.

| Package | Version | Severity (npm) | Im Bundle? | Bewertung |
|---------|---------|----------------|------------|-----------|
| fast-uri | 4.0.0 | Critical | **KORRIGIERT 2026-07-07: JA, in main.js** (via SDK-Client ajv-Validator; "0x" war ein Grep-False-Negative auf minifiziertem Output, siehe AUDIT-VaultOperator-2026-07-07.md SCA-0707-L1) | Im Kontext Low: ajv-Schema-Kompilierung MCP-Server-gelieferter Output-Schemas, kein Security-Entscheid am Parse-Ergebnis. Resolved 2026-07-07 via npm-Override fast-uri >=4.0.1 (installiert: 4.1.0) |
| express / express-rate-limit | 5.2.1 / 8.5.2 | High | Nein (0x in main.js) | McpBridge nutzt Node `http.createServer`, nicht express |
| image-size | 2.0.2 | Critical | Nein (0x in office-bundle) | pptxgenjs-Kette, lazy; Pfad nicht gebundelt |
| pptxgenjs | 4.0.1 | Critical | Lazy (office-bundle) | Nur beim `create_pptx`-Pfad geladen, nicht in main.js |
| @modelcontextprotocol/sdk | 1.29.0 | High | Client-Teil (ajv 5x) | Transitive (ajv/ajv-formats im Bundle); Schema-Validierung, nicht attacker-facing |
| @eslint/eslintrc, js-yaml, brace-expansion | -- | High | Nein (dev) | Nur Build/Lint, laeuft nie beim User |
| ~300 weitere (low) | -- | Low | Nein (dev) | typescript-eslint, vitest, vue, coverage -- Dev-Transitive |

Netto SCA-Severity im Kontext: **Low**. Kein Critical/High ist im ausgelieferten Plugin ausnutzbar. Empfehlung: `@modelcontextprotocol/sdk` bei naechstem nicht-breaking Update heben; die restlichen Dev-Findings sind Rauschen.

## License Compliance

| Package (neu seit Mitte Juni) | License | Risk |
|---------|---------|------|
| dompurify | MPL-2.0 / Apache-2.0 (dual) | OK |
| @smithy/node-http-handler | Apache-2.0 | OK |
| @codemirror/state, @codemirror/view | MIT | OK |

Keine Copyleft-/Blocked-Lizenzen unter den neuen Runtime-Deps.

---

## Scope and Tools

- Reconnaissance: `git diff v2.14.1..HEAD` (301 src-Dateien, 113 neu), Stack TypeScript/Obsidian/Electron+Capacitor, AI-Agent mit 60+ Tools, Anthropic/OpenAI/Bedrock SDKs.
- SAST + Zero Trust: vier adversariale general-purpose Auditor-Agenten pro Domaene, jeder mit CWE/OWASP/LLM-Checkliste, code-getracet mit file:line-Belegen, False Positives explizit begruendet.
- SCA: `npm audit --json` + `npm ls` Runtime/Dev-Klassifizierung + `grep`-Bundle-Reality-Check gegen main.js/office-bundle.
- OWASP Top 10: A01 (MCP-2 Access Control), A02 (AUTH-1/2 Crypto-Storage), A03 (SBX-1/2 Injection), A05 (MCP-4 Misconfig fail-open), A08 (SBX-4/7 Integrity), A10 (MCP-1 SSRF) adressiert.
- OWASP LLM Top 10: LLM01 (Prompt Injection, MCP-Wire neutral, untrusted-content-wrapping -- clean), LLM02 (Insecure Output Handling -- SBX-1 LLM-generierter Code ausgefuehrt), LLM06 (Excessive Agency -- MCP-2 ungated writes).

---

## Handoff / Release Recommendation

- **Unresolved High:** SBX-1 (Desktop-Sandbox-Escape zu Host-RCE). Solange offen, ist jede Ausfuehrung von untrusted Skill-Code (LLM-generiert oder shared/importiert) auf der Desktop-Default-Konfiguration ein RCE-Pfad, erreichbar via Prompt-Injection, die den Agenten zu `run_skill_script` bewegt.
- **Architektur-Empfehlung (fuer einen kuenftigen `/architecture`-Zyklus):** Der Satz "OS process isolation provides the security boundary" (`sandbox-worker.ts:100`) haelt nicht -- ein `child_process.fork()` ist keine Capability-Sandbox. Entweder echte OS-Sandbox (Node `--experimental-permission`, seccomp) oder das vm-Modell aufgeben. SBX-2/3/4 sind Verstaerker desselben Trust-Modells.
- **Release-Readiness (nach Fix-Loop): GREEN.** SBX-1 wurde strukturell geloest (siehe Delta), nicht nur mitigiert.

---

## Re-Audit Delta (2026-07-05, nach Fix-Loop)

```
Before: 1 P1, 4 P2, 9 P3 (+5 Info)
After:  0 P1, 0 P2, 3 P3-Accepted (+ Mitigated/Info unveraendert)
```

**Resolved:**
- **SBX-1** (P1, High) -> **Resolved (strukturell).** Der escapebare Node-`vm`-Prozess-Sandbox wird auf keiner Plattform mehr instanziiert oder gebundelt. `createSandboxExecutor` liefert jetzt auf Mac / Windows / Linux / mobile denselben Chromium-iframe-Sandbox (opaque origin, `allow-scripts` ohne `allow-same-origin`, CSP `default-src 'none'`). Erfuellt die Vorgabe "auf allen Plattformen gleich sicher, nichts bricht": gleicher `ISandboxExecutor`-Contract, gleicher kompilierter JS, gleiche `SandboxBridge`; volle Suite gruen.
- **SBX-2** (P2) -> **Resolved.** `AstValidator.validate()` laeuft jetzt vor der Kompilierung in `RunSkillScriptTool` und beim Laden der Code-Module (Defense-in-Depth ueber der iframe-Grenze).
- **SBX-3** (P2) -> **Resolved.** `registerCodeTools` lehnt Skill-Tools ab, deren Name mit einem bestehenden (Built-in) Tool kollidiert.
- **MCP-1** (P2) -> **Resolved.** `isPrivateIpHostname` normalisiert dezimale/hex/oktale/IPv4-mapped-IPv6-Kodierungen zu kanonischer Form vor dem Range-Check (plattformneutral, kein DNS). Test-first (8 neue Assertions).
- **MCP-2** (P2) -> **Resolved.** Neues Default-off-Setting `mcpAllowWriteTools`; `write_vault` faellt im Dispatch fail-closed ab und wird aus der Tool-Liste gefiltert, solange nicht opt-in.
- **SBX-4** (P3) -> **Resolved (Mitigated).** Source-Validierung beim Laden des compiled-Cache; voller Hash-/Recompile-Integritaetscheck als Folge-Item (Impact durch iframe-Sandbox bereits stark reduziert).
- **SBX-5** (P3) -> **Resolved.** In-Sandbox-`message`-Handler akzeptiert nur `event.source === window.parent`.
- **MCP-4** (P3) -> **Resolved.** Bridge-Auth invertiert auf fail-closed (401 bei leerem Token).
- **MCP-5** (P3) -> **Resolved.** Pfad-Gate segment-basiert (`.`/`..` je Segment) statt Substring-Denylist.
- **AUTH-2** (P3) -> **Resolved.** `chatgptOAuthEmail` (PII) und `chatgptOAuthAccountId` werden verschluesselt (Encrypt/Decrypt symmetrisch, cleartext-Migration transparent).
- **AUTH-3** (P3) -> **Resolved.** Kilo-/Copilot-Device-Fehlerpfade nutzen `safeOAuthErrorDetail` (RFC-6749-Allowlist) statt `JSON.stringify(data)`.
- **INP-3** (P3) -> **Resolved.** `__proto__`/`constructor`/`prototype`-Keys werden in `LearnedCapsStore.load` uebersprungen.
- **INP-4** (P3) -> **Resolved.** Obere Cap-Grenze (`MAX_LEARNED_CAP`) und Entry-Cap in `LearnedCapsStore.load`.

**Accepted (bewusster Trade-off, im Backlog):**
- **MCP-3** (P3, Low) -> **Accepted.** Der Relay-Token im Connector-URL-Pfad ist inhaerent fuer MCP-Remote-Connectors (claude.ai/ChatGPT konfigurieren nur ueber die URL), TLS-geschuetzt, 256-bit Entropie. Header-Auth wuerde den Connector-Mechanismus brechen; Token-Rotation als Backlog-Item.
- **SBX-7** (P3, Low) -> **Accepted.** npm-TOFU-Integritaet; SRI-Pinning als Backlog-Item. Impact durch iframe-Sandbox begrenzt.
- **INP-8** (P3, Info) -> **Accepted.** tmp-Datei-Lifecycle bereits durch 1h-Orphan-Sweep gedeckelt.

**Unveraendert (waren bereits Mitigated/Info, kein Fix noetig):** AUTH-1 (cleartext-Fallback, nicht silent), AUTH-4 (Auth-Code in History, PKCE-mitigiert), SBX-6 (`new Function` auf SHA-256-gepinntem CDN-Code).

**New findings from fixes:** keine (tsc clean, ESLint neutral, volle Suite 4135 gruen).

**Architektur-Folge-Item:** Der `sandbox-worker.ts`/`ProcessSandboxExecutor`-vm-Code bleibt im Baum (nicht mehr gebundelt); ein spaeterer `/architecture`-Zyklus kann ihn entfernen. Backlog-Items: SBX-4 Cache-Hash, SBX-7 SRI-Pinning, MCP-3 Token-Rotation.
