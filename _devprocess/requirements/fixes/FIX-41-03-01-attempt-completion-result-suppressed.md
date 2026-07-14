# FIX-41-03-01: attempt_completion-Antwort wird verworfen (task-globales hasStreamedText-Gate)

## Reasoned exception

50 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: FIX-41-03-01
> **Epic**: EPIC-41
> **ADR**: ADR-145
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-07

## Symptom

User-Report 2026-07-07 (zwei Vorfälle): "Working"-Spinner scheint zu laufen, der Agent hat aber abgeschlossen, und es erscheint keine Response im Chat. Im ersten Vorfall fragte der User anschließend "wo wurde das ergebnis jetzt geschrieben?", weil die einzige sichtbare Ausgabe drei Narrationssätze waren.

## Root Cause (kausale Kette, 3-Lens-Trace 2026-07-07 mit Live-Vault-Forensik)

Problem: Die finale Antwort existiert nur im `result`-Parameter von attempt_completion und wird nie angezeigt.

Kette (belegt an task-1783433038307, Conversation 2026-07-07-f33fd84fa0c9.json):

1. Das Modell streamt früh im Task Narrations-Text -> `AgentLoopEngine.consumeStream` setzt `loopState.hasStreamedText = true` ([AgentLoopEngine.ts:234](src/core/agent/AgentLoopEngine.ts#L234)). Das Flag ist task-global und wird nie pro Iteration zurückgesetzt ([LoopState.ts:82](src/core/agent/LoopState.ts#L82)).
2. Am Task-Ende packt das Modell die vollständige Antwort in `attempt_completion.result` (hier: nur 325 Zeichen Narration gestreamt, volle deutsche Analyse im result). `AttemptCompletionTool.execute` ruft `signalCompletion(result)` und pusht `<completion_result>...` als normales tool_result ([AttemptCompletionTool.ts:58-64](src/core/tools/agent/AttemptCompletionTool.ts#L58-L64)) -- das tool_result-Paar in der History (API-msg #70/#71) ist DESIGN, kein Defekt.
3. Der Loop endet SAUBER: Engine-Break nach dem Completion-Tool (AgentLoopEngine.ts:369), Facade-Break AgentTask.ts:1708, Telemetrie 14:13:35.427 (outcome=completed), onComplete 14:13:35.434 (uiMessage-Push mit finalisiertem 57-Actions-Steps-HTML, setRunningState(false)).
4. Das Gate [AgentTask.ts:1710](src/core/AgentTask.ts#L1710) rendert `loopState.completionResult` nur bei `hasStreamedText === false`. Wegen Schritt 1 ist das Flag true -> die Antwort wird verworfen und erreicht keinen UI-Callback.
5. onComplete öffnet gleichzeitig synchron das Post-Task-EditReviewModal (AgentSidebarView.ts:2883) ÜBER der (dünnen) Antwort-Bubble -> verstärkt den Eindruck "hängt / keine Antwort". Die "[System] Post-task review"-Message (#72) entstand später beim Modal-Apply.

Der ursprüngliche Verdacht "Loop-Exit verloren / Engine-Hang" ist WIDERLEGT (kein EPIC-41-Regressionsfehler in der Terminierung; Stage-3-Diff ce513370 ist 1:1-Port). Der "fehlende" Telemetrie-Eintrag war ein forensischer False Negative -> FIX-41-03-02. Die "abgeschnittene" API-History ist ein separater Persistenz-Bug -> FIX-01-01-02.

## Fix (Vorschlag)

Primär: Suppression per-final-turn statt task-global. Entweder (a) `streamedTextThisTurn` pro Iteration zurücksetzen und das completionResult rendern, wenn der FINALE Assistant-Turn keinen Text streamte, oder (b) content-aware: Result rendern, wenn es substanziell länger ist als der gestreamte Text bzw. nicht in dessen Tail enthalten (Routing über taskCallbacks.onText vor dem Break).

Ergänzende Härtung (aus dem Trace, latente Löcher, nicht ausgelöst):
- AttemptCompletionTool no-op't still, wenn `context.signalCompletion` unverdrahtet ist (würde exakt den befürchteten push-and-continue erzeugen) -> Guard/Assert.
- tool_uses NACH attempt_completion im selben Batch bleiben ohne tool_results (Engine-Break :369) -> 400-Risiko im Folge-Turn; synthetische tool_results erzeugen.
- Post-Task-Review nicht synchron in onComplete über die frische Antwort legen (hinter Klick auf die Review-Bar verschieben).
- Abort-Fallthroughs: abort-at-preamble endet als outcome='completed' (AgentTask.ts:1798 unguarded), abort-during-retry-wait ruft onComplete ohne Telemetrie (:1961-1967).

## Umsetzung (2026-07-07)

- `LoopState`: neues serialisierbares Feld `streamedTextChars` (Engine akkumuliert Text-Chunk-Längen in consumeStream); im InflightStore-Schema als NUMERIC_STATE_KEY registriert (alte Snapshots ohne Feld fallen auf 0, ASR-41-05-konform).
- Gate in AgentTask: Result rendert, wenn kein Text gestreamt wurde ODER das Result mehr Zeichen trägt als alles im Run Gestreamte. Kurze Summary nach voll gestreamter Antwort bleibt still (kein Doppel-Render).
- Resume-Härtung: `initLoopStateForRun` setzt `completionResult`/`attemptCompletionFired`/`streamedTextChars` zurück (Snapshots werden nach dem Completion-Push gestempelt; ein Resume hätte sonst sofort completed).

## Regression test

`src/core/__tests__/AgentTask.completionResult.test.ts` (4 Tests, echtes Engine+Interceptor-Wiring wie loopIntegration): (1) Narration gestreamt + langes result -> onText(result) [Bug-Repro, RED vor Fix]; (2) volle Antwort gestreamt + kurzes Summary-result -> NICHT gerendert; (3) kein Text gestreamt -> result gerendert (Bestandsfallback); (4) Resume-Reset des Completion-States [RED vor Fix].

## How tested

RED-GREEN verifiziert am 2026-07-07 (Tests 1+4 RED vor dem Fix, alle 4 GREEN danach); volle Suite 4197 passed + 1 expected fail, tsc clean, geänderte Dateien lint-clean.
