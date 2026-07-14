# IMP-41-02-01: AgentLoopEngine-Extraktion mit expliziter State-Machine

## Reasoned exception

46 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-02-01
> **Epic**: EPIC-41
> **Welle**: 2 (P1)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-145

## Kontext (diagnostisch)

`AgentTask.run()` ist eine ~1800-Zeilen-Funktion (Datei gesamt 2689 Zeilen). Der eigentliche Loop-Kern (Stream -> Klassifizieren -> Tools -> Results -> Exit-Check) ist ~300 Zeilen; der Rest sind Cross-Cutting-Concerns, die inline gewachsen sind:

- FastPath-Gate (`AgentTask.ts:773-883`), TaskRouter-Escalation (`:726-771`), Advisor-Budget (`:1350`), Stigmergy-Emission (`:544-629, 2254`), Prompt-Cache-Rebuild (`:1153-1288`), Power-Steering (`:1428`), Rate-Limit-Sleep (`:1423`), Todo-Anchor (`:1327`), Microcompaction (`:1923`), Condensing-Checks (`:1643, 1927`).
- Loop-Zustand liegt in ~15 Closure-Variablen (completionResult, pendingModeSwitch, consecutiveMistakes, hasStreamedText, emergencyRetried, cacheInvalidated, advisorCallsUsed, stigmergyOutcome, ...). Kein zentraler Ort, an dem "der Zustand des Agenten" ablesbar ist.
- `taskCallbacks.onTodoUpdate` wird mid-run überschrieben (`:1330`), eine versteckte Mutation des Caller-Objekts.
- Folgen: (a) der Kern ist nicht isoliert testbar, (b) jede neue Concern landet zwangsläufig in derselben Datei, (c) Task-Resume (IMP-41-03-01) ist unmöglich, weil es keinen serialisierbaren Zustand gibt.

## Anforderungen

1. **Expliziter Loop-State:** Neues `src/core/agent/LoopState.ts` mit einem Interface `AgentLoopState` (phase: `preamble | streaming | executing-tools | condensing | completing | done | aborted | failed`, iteration, consecutiveMistakes, completionResult, pendingModeSwitch, retryBudgets, flags). Ein einziges mutierbares State-Objekt pro Run ersetzt die Closure-Variablen.
2. **Engine-Extraktion:** Neues `src/core/agent/AgentLoopEngine.ts`. Die Engine besitzt den inneren `for`-Loop und den Stream-Consume; sie kennt KEINE Obsidian-Typen. Abhängigkeiten (api, pipeline, prompt-builder, condenser) kommen als Konstruktor-Ports.
3. **Interceptor-Kontrakt:** Interface `LoopInterceptor` mit optionalen Hooks `onIterationStart(state)`, `onStreamComplete(state, assistantContent)`, `onToolsExecuted(state, results)`, `onExit(state)`. FastPath, Power-Steering, Advisor-Reminder, Stigmergy, TaskRouter-Escalation und Todo-Anchor werden als Interceptors registriert. Reihenfolge deterministisch (Array-Order).
4. **AgentTask wird Fassade:** behält den öffentlichen Vertrag (`run(config)`, Konstruktor-Signatur via AgentTaskRunner) und komponiert Engine plus Interceptors. Ziel: AgentTask.ts unter 800 Zeilen.
5. **Verhaltens-Parität:** Alle bestehenden AgentTask-Tests laufen unverändert grün. Migration in Schritten (erst State-Objekt, dann Engine, dann Interceptors einzeln), jeder Schritt einzeln grün.
6. Die onTodoUpdate-Mutation wird durch einen Interceptor ersetzt; das Caller-Callback-Objekt wird nie mehr mutiert.

## Akzeptanzkriterien

- SC-1: `AgentLoopEngine` ist ohne Obsidian-Mocks instanziierbar und mit Fake-Ports testbar (mindestens: ein Turn ohne Tools, ein Turn mit Tools, Abort mid-stream, Mistake-Limit-Throw).
- SC-2: Der komplette bestehende Test-Suite-Stand bleibt grün.
- SC-3: `AgentLoopState` ist JSON-serialisierbar (Vorbereitung IMP-41-03-01).
- SC-4: Kein Interceptor greift auf Closure-Variablen zu; ausschließlich State-Objekt.
- SC-5: AgentTask.ts hat nach Abschluss unter 800 Zeilen.

## Key Files

- `src/core/agent/AgentLoopEngine.ts` (neu)
- `src/core/agent/LoopState.ts` (neu)
- `src/core/agent/interceptors/` (neu, ein File pro Interceptor)
- `src/core/AgentTask.ts` (Rückbau zur Fassade)

## Abgrenzung

- Kein Verhaltens-Delta: gleiche Prompts, gleiche Reihenfolge, gleiche Telemetrie.
- ToolExecutionPipeline bleibt unangetastet (eigene Schicht).
- Kein SDK-Umstieg (EPIC-Abgrenzung).
