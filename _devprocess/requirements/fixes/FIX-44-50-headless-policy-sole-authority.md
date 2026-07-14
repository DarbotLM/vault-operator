# FIX-44-50: Agent-lokale autoApproval-Settings hebeln die Headless-MCP-Policy aus

> **Item**: FIX-44-50
> **Epic**: EPIC-44
> **Refs**: FIX-44-46, FIX-44-26, FIX-44-48, ADR-153
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-14

## Symptom

Mit "Allow write tools over MCP" AUS konnte ein Bearer-Token-Inhaber über `execute_vault_op` trotzdem schreiben und Web-Egress ausführen, sobald der User die entsprechenden In-App-Auto-Approval-Toggles (z. B. `autoApproval.noteEdits`, `autoApproval.web`) für seinen lokalen Agenten aktiviert hatte. Genau das Gegenteil dessen, was Spec, `governance.md` und der neue Connectors-Toggle ("Off by default: external clients can read but not write") versprechen.

Reproduziert per Probe-Test: `mcpAllowWriteTools=false`, `autoApproval.enabled=true` plus `noteEdits=true` liess `execute_vault_op{operation:'write_file'}` durch; `web=true` liess `web_fetch` durch (nicht in `AGENT_INTERNAL_TOOLS`, also erreichbar).

## Root Cause

Kette: FIX-44-46 band die `HeadlessApprovalPolicy` ausschliesslich in `askOrDeny` ein -> `askOrDeny` wird in `checkApproval` erst als letzter Schritt erreicht -> davor liegt der autoApproval-Kurzschluss (`cfg.enabled && isAutoApprovedBySettings` -> `{decision:'auto'}`) -> dieser liest `this.plugin.settings.autoApproval`, die Convenience-Toggles des LOKALEN Agenten -> für note-edit/vault-change/web/sandbox usw. fiel die Entscheidung damit BEVOR die Headless-Policy je lief.

Maskiert in `executeVaultOp.test.ts`: jeder Write/Deny-Fall pinnte `autoApproval.noteEdits=false`; kein Test schaltete einen agent-seitigen Auto-Approval-Toggle ein.

## Fix

Eine gebundene `headlessApprovalPolicy` ist die ALLEINIGE Autorität für alles jenseits von read/ui. Neue Reihenfolge in `checkApproval`:

1. unklassifiziert -> `askOrDeny` (fail-closed, unverändert)
2. `alwaysAsk` (config/self-modify) -> `askOrDeny` (unverändert; headless liefert dort die Policy-Ablehnung)
3. read/ui -> auto (vor die Run-Grants gezogen; verhaltensneutral, read/ui brauchen nie einen Grant)
4. **NEU:** `headlessApprovalPolicy` gebunden -> `decideHeadless` (vor Run-Grants und vor `cfg.enabled`)
5. Run-Grants (FEAT-44-02, nur Agent-Pfad)
6. `cfg.enabled && isAutoApprovedBySettings` (nur Agent-Pfad)
7. `askOrDeny`

Damit gelten agent-lokale autoApproval-Settings und "for the rest of this run"-Grants nie auf der Bearer-Token-Oberfläche. Der Agent-Pfad (ohne Policy) ist unverändert.

## Verifikation (TDD)

RED (5 Tests failten vor dem Fix, GREEN danach):

- `executeVaultOp.test.ts`: `write_file` mit Toggle aus + `noteEdits=true` -> deny, Meldung nennt "Allow write tools over MCP"; `web_fetch` mit `web=true` -> deny (headless), auch bei Toggle AN (web nie consented); Reads laufen weiter, selbst mit autoApproval komplett aus.
- `approvalGate.test.ts` (Pipeline-Ebene): Headless-Policy gebunden + autoApproval voll aufgedreht -> `write_file` deny ohne Consent, `web_fetch` deny immer, `write_file` läuft mit Consent, Reads bleiben auto.

## Key Files

- `src/core/tool-execution/ToolExecutionPipeline.ts` (checkApproval-Reihenfolge, Doku an Interface/Setter)
- `src/mcp/tools/executeVaultOp.ts` (Kontrakt-Kommentar)
- `src/mcp/tools/__tests__/executeVaultOp.test.ts`, `src/core/tool-execution/__tests__/approvalGate.test.ts`
- `docs/concepts/governance.md` (Satz zur Sole-Authority)

## Nebenbefund (FIX-44-47, doku-only)

Der Kommentar am Dispatcher-Gate (`src/mcp/tools/index.ts`) und der Drift-Test-Header behaupteten, ein unbekanntes Tool werde am Gate fail-closed als 'write' gegated. Tatsächlich weist der Handler-Lookup unbekannte Tools schon vorher ab; der 'write'-Fallback schützt nur den Restfall eines registrierten Handlers mit zur Laufzeit fehlender Deklaration (nur per Cast konstruierbar). Die echte Vollständigkeitsgarantie ist die Handler<->Definition-Paritäts-Assertion in `mcpToolEffects.test.ts`. Kommentare präzisiert, kein Code-Change nötig.
