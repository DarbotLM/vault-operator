---
id: PLAN-43
title: Token-Kosten-Audit Fix-Welle (7 FIXes)
date: 2026-07-02
feature-refs: [FEAT-24-05, FEAT-24-07, FEAT-04-03, FEAT-21-02, FEAT-26-02]
adr-refs: [ADR-90, ADR-113, ADR-115, ADR-120, ADR-122]
bug-refs: [FIX-24-05-01, FIX-24-05-02, FIX-24-05-03, FIX-24-05-04, FIX-04-03-11, FIX-21-02-01, FIX-26-02-01]
pair-id:
status: Done
---

# PLAN-43: Token-Kosten-Audit Fix-Welle

## Reasoned exception

62 Zeilen gegen Cap 50 (plan). Dieser Implementierungsplan entstand vor der DIA-3.6.0-Cap-Kalibrierung und dokumentiert Wellen, Datei-Anker und Akzeptanzkriterien, die während /coding als Fortschrittsnachweis dienten.

Quelle: Kosten-Audit vom 2026-07-02 (Multi-Agent-Workflow, 14 Agents, alle
Findings adversarial gegen Code und offizielle Preislisten verifiziert).
Branch: `fix/token-cost-audit`. TDD-first (Bugfixes immer test-first).

## Tasks

1. **FIX-24-05-01 Preistabelle** -- `src/core/pricing/ModelPricing.ts`:
   Opus-Reihe auf 5/25 (cacheRead 0.50, cacheWrite 6.25), Einträge für
   claude-opus-4-8, claude-fable-5 (10/50), claude-sonnet-5 (3/15),
   o3 auf 2/8, gpt-5 auf 1.25/10, gemini-2.5-flash auf 0.30/2.50,
   cacheRead-Raten für alle OpenAI/Google-Einträge, PRICING_LAST_UPDATED
   auf 2026-07-02. Test: `src/core/pricing/__tests__/ModelPricing.test.ts`.
2. **FIX-24-05-02 actualModelId** -- `src/ui/AgentSidebarView.ts:2406`:
   modelId/routingMode-Parameter annehmen und an TaskMonitor.onUsage
   durchreichen; `src/ui/sidebar/TaskMonitor.ts`: onUsage-Signatur um
   modelId erweitern, modelIdForCost nutzt sie. Test: neuer Test in
   `src/ui/sidebar/__tests__/`.
3. **FIX-24-05-03 Grandchild-Doppelzählung** -- `src/core/AgentTask.ts:995-1012`:
   spawnSubtask-Callback akkumuliert nur noch (kein Forwarding der
   Subtask-Totals an Root), da Parent-Task am Ende die kumulierten Totals
   meldet. Test: Unit-Test auf Callback-Logik.
4. **FIX-24-05-04 Condensing-Usage** -- `src/core/AgentTask.ts:2473-2480`:
   usage-Chunks des Condensing-Streams in die Task-Totals übernehmen
   (FastPath-Pfad analog prüfen). Test: Unit-Test.
5. **FIX-04-03-11 Azure include_usage** -- `src/api/providers/openai.ts:364-366`:
   stream_options.include_usage auch für type 'azure' setzen.
   Test: `src/api/providers/__tests__/`.
6. **FIX-21-02-01 chatgpt-oauth cached_tokens** -- `src/api/providers/chatgpt-oauth.ts:705-709`:
   input_tokens_details.cached_tokens lesen, vom Input subtrahieren,
   als cacheReadTokens emittieren (Konvention IMP-18-01-02). Test analog.
7. **FIX-26-02-01 OpenRouter Unit-Mismatch** -- `src/ui/settings/testModelConnection.ts:543-558`:
   Per-Token-Werte bei Persistenz mit 1_000_000 multiplizieren (Feld-Doku
   in settings.ts stimmt dann wieder); Tests auf reale Per-Token-Inputs
   umstellen bzw. ergänzen. Kommentar in ModelTierClassifier.ts:185-187
   bleibt dann wahr. Test: `src/core/routing/__tests__/` + testModelConnection.

## Verifikation

- `npx vitest run` (volle Suite, keine neuen Failures)
- `npx tsc --noEmit`
- `npm run build` (Build + Deploy)
- Regression-Zyklus pro Fix: Test rot ohne Fix, grün mit Fix.

## Coverage Gate

Alle 7 Tasks mappen 1:1 auf die FIX-Specs (Symptom/Root-cause dort).
Keine FEATURE-SC-Änderungen. ADR-Alignment: keine ADR-Widersprüche;
ADR-90 (Kosten-Anzeige) wird durch Task 1 operationalisiert.

## Change Log

- 2026-07-02: Plan angelegt (Capture-Commit 3472af98).
- 2026-07-02: Alle 7 Tasks implementiert, Status auf Done.
- 2026-07-02 (trigger=bug): FIX-24-05-05 nachgezogen (User-Entscheidung,
  Thema abschliessen): per-Modell-Akkumulation `usageByModel` durch die
  ganze Kette AgentTask -> onUsage-Callback -> Sidebar -> TaskMonitor ->
  TaskTelemetry; Kosten als Summe der per-Modell-computeCost. Task 8,
  Status zurück auf In Progress bis Task 8 fertig.
- 2026-07-02: Task 8 (FIX-24-05-05) implementiert und verifiziert
  (10 neue Tests red-green, Suite 3662 passed, tsc clean, Build+Deploy
  clean). Status wieder Done. Attribution: Hauptloop/Hard-Limit zur
  Chunk-Zeit an this.api, Condensing an condensingModelId, FastPath an
  die interne API-ID, Subtasks via mergeUsageByModel; isSubscription
  bleibt bewusst am primaeren Modell aufgeloest (dokumentierte Grenze).

## Implementation Notes

- Alle 7 Fixes TDD red-green: Tests zuerst geschrieben und rot verifiziert,
  dann Fix, dann grün verifiziert.
- Task 1: zusätzlich zu den geplanten Einträgen auch gpt-5-mini/nano und
  o3-mini aufgenommen, weil der Substring-Fallback sie sonst auf die
  Full-Size-Preise routet. Legacy-Key `claude-opus-4` bewusst bei 15/75
  belassen (Opus 4.0/4.1), neue Generationen mit expliziten Einträgen.
- Task 2: TaskMonitor merkt sich zusätzlich `lastActualModelId` für die
  Telemetrie-Persistenz (der Plan sah nur den Callback-Passthrough vor).
- Task 3: als exportierter Helper `shouldForwardSubtaskUsage(depth)`
  umgesetzt (testbar), Forward nur bei depth === 0.
- Task 4: `auxUsage`-Instanzfeld + `drainAuxUsage()` an drei Report-Sites
  (Success, Abort, Error); FastPathExecutor bekam einen optionalen
  onUsage-Konstruktor-Parameter.
- Task 7: Konvertierung an der Wire-Boundary (`toUsdPerMillion`), bestehende
  Classifier-Tests blieben unverändert gültig (sie sprechen Per-1M).
- Verifikation: Suite 3651 passed + 1 expected fail; 11 Failures in
  bedrock-gateway/bedrock-reasoning-effort sind vorbestehend (via
  `git stash` gegen den Capture-Stand verifiziert, kein Diff-Bezug).
  tsc clean. Build + Deploy clean (main.js 5.0 MB).
- Tests: 20 neue Tests (ModelPricing +8, TaskMonitor 5, usageAccounting 3,
  azure-stream-usage 3, chatgpt-oauth-cached-tokens 2, openrouterPricingUnits 2).
