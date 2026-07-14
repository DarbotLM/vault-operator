<!-- See skills/security-audit/SKILL.md for how to fill -->

# Security Audit Report

## Reasoned exception

75 Zeilen gegen Cap 65 (audit). Die Überschreitung stammt überwiegend aus der vollständigen Findings-Tabelle (H/M/L). Die Skill-Konvention (skills/project-conventions/SKILL.md#canonical-specs) nennt Findingtabellen explizit von der Cap ausgenommen; die aktuelle Script-Implementierung (tools/consistency-check.py, anders als beim backlog-header- oder plan-Key) setzt diese Ausnahme für den audit-Key nicht um.

| Field | Value |
|-------|-------|
| Project | Vault Operator (obsidian-agent) |
| Date | 2026-07-02 |
| Scan Scope | Per-item, Branch-Delta `git diff dev...HEAD` von `fix/token-cost-audit` (SAST, OWASP, OWASP LLM, Zero Trust/Quality; SCA delta null, keine Dependency-Aenderungen) |
| Risk Rating | Low |

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, Zero Trust, Quality) | 0 | 0 | 0 | 3 | 2 |
| SCA (Dependencies) | 0 | 0 | 0 | 0 | 0 |
| License Compliance | 0 | 0 | 0 | 0 | 0 |
| Total | 0 | 0 | 0 | 3 | 2 |

Der Branch fuegt Token-Kosten-Fixes, zwei Boot-Race-Fixes und den Live-Preiskatalog (OpenRouter) hinzu. Es gibt keine Critical/High/Medium-Findings. Die neue externe Flaeche (OpenRouter-Fetch + JSON-Parse + Persistenz) traegt die drei Low-Findings; alle mit display-only bzw. lokalem Blast-Radius, keines unter dem realistischen Angreifermodell (Electron-Plugin, kein Server, kein unauthentifizierter Caller) eskalierbar. Analyse per Multi-Agent-Workflow mit adversarialer Verifikation plus manueller Prototype-Pollution-Probe. SCA-Delta ist null (package.json unveraendert), Baseline bleibt AUDIT-040.

---

## Findings (nach Prioritaet)

Inline-Format: `**{ID}** - Severity / CWE-{n} / path:LineNN - Risk: {1 Satz} - Remediation: {1 Satz} - Effort: S/M/L - Status`

### P1: Must Fix (Critical + High)

Keine.

### P2: Should Fix (Medium)

Keine.

### P3: Consider (Low + Info)

- **L-1** - Low / CWE-20 (auch CWE-807/CWE-345) / `src/core/pricing/PriceCatalogService.ts:50-53,96-100` - Risk: `perMillion` prueft nur `Number.isFinite`, sodass ein kompromittierter OpenRouter-Endpoint (oder eine manipulierte `price-catalog.json`) negative oder absurde Preise einschleusen kann; `load()` re-validiert persistierte Eintraege nicht. Bestaetigt display-only (der Live-Katalog speist NUR `getModelPrice -> computeCost`, NICHT den Tier-Classifier). - Remediation: nicht-positive und unplausibel grosse Per-Token-Preise in `perMillion` verwerfen/clampen und Eintragsanzahl begrenzen; Eintrags-Shape in `load()` validieren. - Effort: S - Status: Resolved
- **L-2** - Low / CWE-362 / `src/ui/AgentSidebarView.ts:saveCurrentConversation` - Risk: Der Boot-Race-Save liest im `.then` das Live-`this.conversationHistory`/`this.uiMessages`; laedt der User waehrend des in-flight `create` eine andere Konversation, wird deren Inhalt unter der Phantom-ID gespeichert (lokale Daten-Integritaet, nicht angreifbar). - Remediation: beide Arrays zum Aufrufzeitpunkt snapshotten und die Snapshots speichern. - Effort: S - Status: Resolved
- **L-3** - Low / CWE-200 / `src/main.ts` (Wiring) + `src/core/pricing/PriceCatalogService.ts:24,78-80` - Risk: Der Katalog-Fetch feuert bei jedem Plugin-Start gegen `https://openrouter.ai/api/v1/models`, auch fuer User, die OpenRouter nie konfiguriert haben (IP/Timing/Plugin-Praesenz an Dritte; KEINE Prompts/PII/Keys, reiner GET). - Remediation: Fetch hinter einen Settings-Opt-out haengen. - Effort: S - Status: Confirmed (Deferred to backlog -- Produktentscheidung, siehe Notes)
- **I-1** - Info / CWE-400 / `src/core/pricing/PriceCatalogService.ts:55,79` - Risk: Unbegrenzte Response-Groesse/Eintragszahl; ein hostiler Endpoint koennte den Renderer einfrieren. Setzt vollstaendige Kompromittierung von openrouter.ai voraus (URL hardcoded), Impact lokal + neustartbar. - Remediation: durch die L-1-Eintragsgrenze mitigiert. - Effort: S - Status: Resolved (via L-1)
- **I-2** - Info / CWE-1321 / `src/core/pricing/PriceCatalogService.ts:58,68` - Risk: Ein `__proto__`/`constructor`-Modell-Id im Katalog. Manuell UND per Verifier geprueft: kein globaler Prototype-Pollution-Sink (flache Einzelzuweisung, kein rekursiver Merge, `Object.prototype` unberuehrt), worst case falscher Preis. - Remediation: Defense-in-Depth Skiplist fuer `__proto__`/`constructor`/`prototype` in `normalizeCatalogKey`. - Effort: S - Status: Resolved (Defense-in-Depth)

---

## SCA: Vulnerable Dependencies

Keine Dependency-Aenderungen auf dem Branch (`package.json`/`package-lock.json` unveraendert). SCA-Delta gegenueber AUDIT-040 (2026-06-30) ist null; die dort dokumentierte Baseline (4 critical + 3 high upstream-fix-blocked, quartalsweise Monitoring) gilt unveraendert.

## License Compliance

Keine neuen Dependencies, keine Lizenzaenderung.

---

## Scope and Tools

Multi-Agent-Workflow (Opus 4.8): vier Finder-Dimensionen (SAST/Injection, OWASP Top 10, OWASP LLM Top 10 + Privacy, Zero Trust/Quality) plus adversariale Verifier pro Finding. Drei Dimensionen wurden nach degenerierter Erstausgabe mit fokussierten Agenten wiederholt. Zusaetzlich manuelle Prototype-Pollution-Probe (vitest, `Object.prototype` nach hostilem Katalog unveraendert). Angreifermodell: Electron-Plugin, kein Server, kein unauthentifizierter Caller; Threats sind hostiler Remote-Endpoint, untrusted Vault-Content, untrusted LLM-Output.

---

## Re-Audit Delta

```
=== Re-Audit Delta ===

Before: 0 P1, 0 P2, 3 P3 (3 Low + 2 Info)
After:  0 P1, 0 P2, 1 P3 (1 Low deferred + 4 resolved)
Resolved: L-1 (Preiswert-Validierung + Persistenz-Revalidierung), L-2 (Boot-Race-Save Snapshot), I-1 (Response-Cap), I-2 (__proto__-Skiplist)
Deferred: L-3 (OpenRouter-Beacon Opt-out) -> SEC-20260702-L3 (Produktentscheidung)
New: keine (Fixes fuehrten keine neuen Findings ein; 7 neue Regression-Tests, Suite 3693 gruen, tsc + Build clean)
```
