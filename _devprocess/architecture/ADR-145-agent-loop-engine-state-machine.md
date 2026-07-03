# ADR-145: Agent-Loop-Engine mit expliziter State-Machine und Interceptor-Kontrakt

> **Status**: Proposed
> **Datum**: 2026-07-02
> **Epic**: EPIC-41
> **Items**: IMP-41-02-01, IMP-41-03-05
> **Bezug**: ADR-090 (Iteration-Limit), ADR-114 (Steering), ADR-138 (Sidebar-Independence)

## Kontext

`AgentTask.run()` hält den Loop-Kern (~300 Zeilen) und ~10 Cross-Cutting-Concerns (FastPath, TaskRouter-Escalation, Advisor-Budget, Stigmergy, Power-Steering, Prompt-Cache, Todo-Anchor, Microcompaction, Condensing-Trigger) in einer 1800-Zeilen-Funktion mit ~15 Closure-State-Variablen. Der Zustand ist nicht serialisierbar (blockiert Task-Resume), der Kern nicht isoliert testbar, und jede neue Concern wächst zwangsläufig in dieselbe Funktion. Das Kilo-Code-Erbe (rekursives `recursivelyMakeClineRequests`) wurde bereits zu einer flachen Schleife umgebaut; der nächste Schritt ist die Trennung von Kern und Concerns.

## Entscheidung

1. **Explizites State-Objekt** `AgentLoopState` (serialisierbar, JSON-kompatibel) ersetzt die Closure-Variablen. Phasen: `preamble -> streaming -> executing-tools -> condensing -> completing -> done | aborted | failed`. Übergänge passieren ausschließlich in der Engine.
2. **AgentLoopEngine** (neues Modul im agent-Verzeichnis, konkreter Pfad in IMP-41-02-01) besitzt den Iterations-Loop und den Stream-Consume. Sie kennt keine Obsidian-Typen; alle Abhängigkeiten sind Konstruktor-Ports (api, pipeline, promptBuilder, condenser, estimator).
3. **Interceptor-Kontrakt**: Cross-Cutting-Concerns implementieren `LoopInterceptor` mit Hooks (`onIterationStart`, `onStreamComplete`, `onToolsExecuted`, `onExit`). Registrierungs-Reihenfolge = Ausführungs-Reihenfolge. Interceptors lesen/schreiben ausschließlich das State-Objekt und ihre eigenen Ports.
4. **AgentTask bleibt Fassade** mit unverändertem öffentlichen Vertrag (Konstruktor via AgentTaskRunner, `run(config)`); sie komponiert Engine plus Interceptors.

## Alternativen

- **A: Status quo (wachsende Monolith-Funktion).** Pro: kein Migrationsrisiko. Contra: Resume unmöglich, Testbarkeit weiter degradiert, jede Erweiterung verschärft das Problem. Verworfen.
- **B: Umstieg auf Claude Agent SDK / externes Framework.** Pro: gewartete Loop-Semantik. Contra: bereits in RESEARCH-36 §7 verworfen (Obsidian-Spezifika: Pipeline-Gates, Stigmergy, FastPath, Vault-Governance nicht abbildbar). Bleibt verworfen.
- **C: Vollständige Event-Sourcing-Architektur (Redux-artig).** Pro: maximale Nachvollziehbarkeit. Contra: Overkill; der Loop ist sequenziell, ein mutables State-Objekt mit expliziten Phasen reicht für Resume und Tests. Verworfen.
- **D (gewählt): Engine + State + Interceptors.** Pro: Kern testbar, State serialisierbar, Concerns einzeln migrierbar, Verhaltens-Parität pro Schritt verifizierbar. Contra: Migrationsaufwand über mehrere Schritte; Interceptor-Reihenfolge muss dokumentiert sein.

## Konsequenzen

- Task-Resume (IMP-41-03-01) und Multi-Task (IMP-41-03-05) werden möglich; beide bauen auf Engine+State.
- Die Migration erfolgt in Stufen mit Paritäts-Gate: bestehende AgentTask-Tests bleiben nach jedem Schritt grün.
- Interceptor-Reihenfolge wird im Engine-Header dokumentiert und per Test gepinnt.
- Neue Concerns (künftige Governance-Gates) haben einen definierten Erweiterungspunkt statt AgentTask-Wachstum.
- Risiko: subtile Verhaltensabweichungen bei der Concern-Migration; Gegenmaßnahme sind Schritt-für-Schritt-Commits mit vollem Suite-Lauf.
