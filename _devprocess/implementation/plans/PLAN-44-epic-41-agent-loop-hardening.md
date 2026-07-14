# PLAN-44: EPIC-41 Agent Loop & Harness Hardening

## Reasoned exception

56 Zeilen gegen Cap 50 (plan). Dieser Implementierungsplan entstand vor der DIA-3.6.0-Cap-Kalibrierung und dokumentiert Wellen, Datei-Anker und Akzeptanzkriterien, die während /coding als Fortschrittsnachweis dienten.

> **Status**: Done (2026-07-04)
> **Erstellt**: 2026-07-02
> **Branch**: feature/epic-41-agent-loop-hardening
> **Input**: plan-context-epic-41.md, ADR-145..151, IMP-41-Specs
> **Modus**: TDD durchgehend (RED -> GREEN -> REFACTOR), Build nach jedem Task, Suite-Lauf nach jedem Task

## Kontext

Härtungswelle aus der Agent-Loop-Vollanalyse 2026-07-02. Drei Wellen, 16 Items. Verhaltens-Parität ist das oberste Gate: bestehende ~3693 Tests bleiben grün (11 pre-existing Bedrock-Failures bekannt).

## Task-Breakdown

### Welle 1 (P0)

| Task | Item | Inhalt | Test-First |
|---|---|---|---|
| T1 | IMP-41-01-01 | `src/api/retry.ts`: classifyProviderError + executeWithRetry (Retry-After, Backoff+Jitter, abort-aware) | retry.test.ts: Klassifikation je Fehlerform, Backoff-Sequenz, Abort |
| T2 | IMP-41-01-01 | AgentTask: Regex-Ersatz an :2157/:2188 durch Klassifikation; Provider-Error-Enrichment | Bestehende Emergency-Condense-Tests + neue Klassen-Trigger-Tests |
| T3 | IMP-41-01-03 | sectionCaps.ts + Assembly-Kappung in systemPrompt.ts | sectionCaps.test.ts: Kappung, Zeilengrenze, Prefix unberührt |
| T4 | IMP-41-01-04 | TokenEstimator (EMA-Kalibrierung) + Verdrahtung Condensing-Trigger/OutputBudget | TokenEstimator.test.ts: Konvergenz, Clamps, Default-Parität |
| T5 | IMP-41-01-04 | count_tokens-Seed im Anthropic-Provider (requestUrl-Fallback per D-02) | Provider-Test: Seed-Call-Bedingungen, Fehler-Stille |
| T6 | IMP-41-01-02 | Approval-Timeout: showApprovalCard-Timer + Abort-Kopplung + Setting | UI-Test (jsdom): Timeout-Resolve, Abort-Resolve, Timer-Cleanup |
| T7 | IMP-41-01-05 | Signed-Thinking: signature_delta-Capture, ContentBlock.signature, convertMessages-Passback | Wire-Format-Tests: Passback letzter tool_use-Turn, Strip unsignierter |

### Welle 2 (P1)

| Task | Item | Inhalt | Test-First |
|---|---|---|---|
| T8 | IMP-41-02-04 | modelCapabilities.ts Registry + Delegates + Paritäts-Invariantentest | Paritäts-Test über komplette Modell-Tabelle |
| T9 | IMP-41-02-03 | RequestRateLimiter (Token-Bucket) + ApiHandler-Wrapper + rateLimitMs-Mapping | Bucket-Timing (fake timers), Abort, 429-Adaption |
| T10 | IMP-41-02-05 | FastPath-Trust: trust-Option, Gate-Durchlauf für learned, Filter-Logging | Pipeline-Tests: learned vs user am Mode-Gate |
| T11 | IMP-41-02-02 | Batch-Splitter: paralleler Präfix + sequenzieller Rest, Result-Order | Timing-Test, Order-Test, Mistake-Parität |
| T12 | IMP-41-02-01a | LoopState.ts: State-Objekt ersetzt Closure-Variablen (in-place in run()) | Serialisierbarkeits-Test; volle Suite als Paritäts-Gate |
| T13 | IMP-41-02-01b | AgentLoopEngine-Extraktion (Loop-Kern mit Ports, AgentTask delegiert) | Engine-Tests mit Fake-Ports (4 Szenarien aus SC-1) |
| T14 | IMP-41-02-01c | Interceptors: FastPath, PowerSteering, Advisor, Stigmergy, RouterEscalation, TodoAnchor einzeln migrieren | Pro Interceptor eigener Test + Suite-Gate |

### Welle 3 (P2)

| Task | Item | Inhalt | Test-First |
|---|---|---|---|
| T15 | IMP-41-03-04 | MessageLog (append/commit/rewrite, 3 Generationen) + Engine-Umstellung + Sidebar-Kopie | Log-Tests, Aliasing-Test, Format-Kompatibilität |
| T16 | IMP-41-03-01 | InflightStore + Snapshot-Hook + Boot-Banner + Resume-Flow | Snapshot/Resume/Discard/Sweeper-Tests |
| T17 | IMP-41-03-02 | ProviderHealth (Breaker) + optionale Tier-Fallback-Kette | Breaker-Zustandsmaschine, Fallback-Routing, auth-Ausnahme |
| T18 | IMP-41-03-03 | Wire-Adapter: Golden-Files erzeugen, dann 4 Adapter extrahieren, Provider-Rückbau | Golden-File-Parität je Provider |
| T19 | IMP-41-03-06 | FileDossier + Zwei-Ebenen-Condense-Summary + reReadAfterCondense-Telemetrie | Dossier-Determinismus, Budget, Condense-Integration |
| T20 | IMP-41-03-05 | BackgroundTaskRunner + run_in_background-Tool + Status-Kachel | Parallel-Lauf, Write-Gate, Stop-Isolation |

## Verifikation (pro Task)

1. `npx vitest run <neue Tests>` RED vor Implementation, GREEN danach.
2. `npx tsc --noEmit` clean.
3. `npx vitest run` volle Suite (Bedrock-11 bekannt).
4. `npm run build` clean.

## Change Log

- 2026-07-02: Plan angelegt (Status Active), Artefakt-Phase abgeschlossen (EPIC-41, 16 IMP-Specs, ADR-145..151, plan-context).
- 2026-07-03: Implementierungs-Session 1 abgeschlossen. **W1 komplett** (T1-T7: retry.ts+loopErrorPolicy, sectionCaps, TokenEstimator+countTokens, Approval-Timeout, Signed-Thinking). **W2 komplett** (T8-T14: modelCapabilities, RequestRateLimiter+withRateLimit, FastPath-Trust, splitToolBatch, LoopState mit 20 ersetzten Closure-Vars, AgentLoopEngine Stage 1 Stream-Consume, Interceptor-Kontrakt + TodoAnchor/PowerSteering). **W3 teilweise**: T15 MessageLog-Fundament (Integration braucht Engine-Stage 3), T16 InflightStore-Fundament (Boot-Banner/Resume braucht Engine-Stage 2), T17 Circuit-Breaker komplett (Tier-Fallback als Routing-Folgeschritt). **Offen: T18 Wire-Adapter, T19 FileDossier, T20 Multi-Task-Background** plus Engine-Stages 2+3 mit den restlichen Interceptor-Migrationen (FastPath/Advisor/Stigmergy/Router). Mid-Course-Bug: FIX-04-03-12 (Claude-5-Generation temperature/thinking, P0 Live-Incident, gefixt+deployed). Suite 3857 passed (Baseline 3693 + 164 neue Tests, 11 bekannte Bedrock-Failures unveraendert), tsc clean, jeder Task einzeln committed und deploybar.

- 2026-07-03 (Session 2, Branch feature/epic-41-wave3-completion nach Safe-Merge von Session 1 nach dev): **T19 KOMPLETT** (FileDossier deterministische per-File-Dossiers, MicroCompactor-Feed beim Prunen, Zwei-Ebenen-Condense-Summary mit angepasster Summarizer-Instruktion). **T16 Integration KOMPLETT bis auf Resume-UI** (Turn-Boundary-Snapshot fire-and-forget, clear-on-clean-exit im finally, failed-Runs behalten Snapshot als Forensik, main.ts-Boot-Sweep mit Notice, Runner-Option inflightStore, Sidebar-Wiring). Suite 3865 passed. **Session 3 offen:** T18 Wire-Adapter (BINDEND: Golden-File-Snapshots VOR der Extraktion erzeugen), T20 Multi-Task-Background, Engine-Stage 2 (Preamble/Exit-Checks -> Engine, dann Resume-UI mit Loop-Re-Entry) + Stage 3 (Tool-Batch + Condense-Trigger -> Engine, dann MessageLog-Umstellung), restliche Interceptor-Migrationen (FastPath/Advisor/Stigmergy/RouterEscalation).

- 2026-07-03 (Session 3, gleicher Branch): **T16/IMP-41-03-01 KOMPLETT inkl. Resume-UI.** Re-Triage: Engine-Stage 2 war fuer Resume NICHT noetig -- Snapshots liegen an Turn-Grenzen, also genuegt initLoopStateForRun (iteration+1, Budgets fortgeschrieben, Stream-Flags reset) + RunConfig.resumeState + Boot-Banner (Resume laedt Conversation, armt pendingResume one-shot, sendet Resume-Note durch den normalen Send-Pfad; Discard cleart). **T18a: Golden-File-Suite** fuer anthropic + openai-shape (8 Snapshots) als bindende Extraktions-Vorbedingung committed. **Session 4 offen:** T18b Adapter-Extraktion (zuerst bedrock-converse + openai-responses Fixtures ergaenzen, dann provider-weise extrahieren), T20 Multi-Task-Background, Engine-Stages 2+3 (jetzt reine Architektur-Verbesserung ohne Feature-Blocker) + Interceptor-Migrationen + MessageLog-Umstellung.

- 2026-07-03 (Session 4): **ALLE Feature-Items geliefert.** T20/IMP-41-03-05 KOMPLETT (BackgroundTaskRunner Single-Slot, run_in_background approval-gated mit voller Wiring inkl. Coverage-Test-Klassifikation, headless Executor auf research-Profil + Helper-Model, Report als neue Conversation + Notice, Sidebar-Kachel). T18a abgeschlossen: Golden-Suite deckt jetzt ALLE 4 Wire-Formate (14 Snapshots; bedrock mockt clientPromise, oauth mockt streamRequest -- Dispatch-Punkte, nie Konstruktions-Interna). **Mid-Course FIX-40-02-01:** die 11 seit FIX-PERF-13 dauerhaft roten Bedrock-Tests waren tote Mocks auf dem entfernten Feld provider.client; Provider-Code war korrekt; Suite ERSTMALS komplett gruen (362/362 Files, 3900 passed, 0 failed). **Verbleibend (Session 5, reine Architektur ohne Feature-Blocker):** T18b Adapter-Extraktion gegen die Golden-Suite, Engine-Stages 2+3, Interceptor-Migrationen (FastPath/Advisor/Stigmergy/Router), MessageLog-Umstellung. Prozess: /testing + /security-audit fuer die EPIC-41-Wellen sind jetzt der naechste V-Model-Schritt.

- 2026-07-03 (Session 5, Worktree worktree-epic-41-session5 wegen paralleler EPIC-42-Session im Haupt-Tree): **T18b KOMPLETT** -- alle 4 Wire-Adapter extrahiert (anthropicBlocks inkl. Stream-Parser, openaiChat dedupliziert 3 Provider-Kopien, bedrockConverse inkl. FIX-04-03-06/cachePoint/Reasoning-Passthrough, openaiResponses inkl. GPT-5-Floor); Golden-Suite blieb ueber alle Extraktionen byte-identisch. **Engine-Stage 2 DONE** (runIterationPreamble: Abort->Interceptors->SoftLimit->Steering; transformRequestHistory generisch; AdvisorReminderInterceptor). **IMP-41-03-04 Forensik** (recordGeneration vor jedem Condense-Splice, getCondenseTimeline). **Mid-Course-Fixes aus Live-Log:** FIX-18-01-01 (Bedrock global.-Prefix fehlte in Cache-Tabelle -> hitRate 0%, segmentweises Pattern *anthropic.claude-*), FIX-24-03-04 (Externalizer unlink auf Verzeichnisse -> rmdir). **Verbleibend (reine Politur, kein Feature/kein Blocker):** Engine-Stage 3 (Tool-Batch + Condense-Trigger in die Engine), danach FastPath/Stigmergy/RouterEscalation als Interceptors + volle MessageLog-Ownership. **Merge-Reihenfolge:** feature/epic-42-localization -> dev zuerst, dann worktree-epic-41-session5 -> dev.

- 2026-07-04 (Session 6, Branch feature/epic-41-engine-stage3 von dev nach beiden Safe-Merges epic-42 + worktree-epic-41-session5): **PLAN-44 KOMPLETT.** **Engine-Stage 3 DONE** in zwei Schritten: 3a executeToolBatch (tool_error-Blöcke, Parallel-Präfix mit Model-Order-FIFO, Abort-Grenze + Completion-Break im sequenziellen Tail, Mistake-Zählung mit beiden byte-identischen Breaker-Messages, Result-Push, Inflight-Snapshot inkl. Phase-Quirk; runTool bleibt als executeTool-Port in der Facade) und 3b Condense-Trigger (maybeCondenseAtTextFinal mit FIX-PERF-20-Defer-Band, maybeCondenseAfterToolBatch mit RollingSummary-Else, der verbatim-doppelte FIX-COMPACT-06-Retry-Block dedupliziert zu condenseWithRetries; Ports pro Iteration, Ledger lazy pro Call). **Interceptor-Kontrakt v2** (onRunStart facade-positioniert, onToolResult engine-dispatcht NUR für executed Tools, onRunEnd im finally) und **alle drei Rest-Interceptors migriert**: RouterEscalation (Klassifikations-Matrix + >=2-Eskalation), FastPath (Gates + Entry-Collection; Executor-Mechanik bleibt im executeRecipe-Port, dynamischer Import jetzt erst hinter den Gates), Stigmergy (Vier-Flächen-Enumeration mit 1500ms-Ceiling, Registrierung, beginTurn mit Kandidaten-Superset, descOf, pathGuidance; onRunEnd end->accept/abandon; Grading/Precedence/Snapshot/Episode bleiben Facade). **IMP-41-03-04 Safe Subset**: Post-Condense-Generation-Recording (Timeline zeigt Vorher/Nachher-Paare) + engine-coupling.guard.test.ts (kein AgentTask/obsidian-Import in src/core/agent/, Runner exempt; Interceptors ohne Pipeline-Value-Import). **Volle MessageLog-Ownership DEFERRED** (User-Entscheid 2026-07-04): 4 Blocker dokumentiert im AgentTask-Header (Sidebar-Alias als einziger Rückkanal, onClose-mid-run-Save, MicroCompactor-in-place-Mutation, Interceptor-Kontrakt history-live); Vorbedingungen Sidebar-Boundary (PLAN-42 PR-1.2) + run()-Rückkanal + MicroCompactor-Log-API, dann Attached-Live-Modus als Brücke. **Tier-Fallback-Kette (T17-Rest) bleibt DEFERRED** als Opt-in-Routing-Folgeschritt. AgentTask.ts 2741 -> 2420 Zeilen. 6 Commits, jeder TDD (RED->GREEN), Suite nach Session 4085 passed / 0 failed (+51 neue Tests), tsc clean, Build+Deploy clean. **Status: Done. Nächster V-Model-Schritt: /testing + /security-audit über EPIC-41 gesamt, dann Release.**
