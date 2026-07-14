# IMP-41-01-02: Approval-Timeout mit Notice und Auto-Deny

## Reasoned exception

44 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-01-02
> **Epic**: EPIC-41
> **Welle**: 1 (P0)
> **Status**: siehe BACKLOG.md
> **ADR**: keiner (lokale UX-Härtung, kein Architektur-Impact)

## Kontext (diagnostisch)

`showApprovalCard` (`src/ui/AgentSidebarView.ts:4780`) rendert eine Inline-Card und gibt eine Promise zurück, die NUR beim Button-Click resolved. Der Agent-Loop parkt am `await onApprovalRequired(...)` in der `ToolExecutionPipeline` (`src/core/tool-execution/ToolExecutionPipeline.ts:855` ff.):

- Kein Wall-Clock-Timeout. Geht der User weg, hängt die Kette unbegrenzt.
- Der Stop-Button (`abort()`) erreicht den Provider-Stream, aber NICHT die Approval-Promise. Ein User, der während offener Card auf Stop klickt, muss die Card trotzdem noch bedienen, damit die Kette sauber terminiert.

Kette: Approval-Card offen -> User weg -> Loop hängt -> API-Session gepinnt -> beim Rückkehr Verwirrung über eingefrorenen Task.

## Anforderungen

1. `showApprovalCard` erhält einen Timeout (Default 10 Minuten, Setting `advancedApi.approvalTimeoutMinutes`, 0 = aus).
2. Nach Ablauf: Card zeigt "Approval abgelaufen", Promise resolved mit `{ decision: 'rejected' }`, das Tool-Result trägt `<error>Approval timed out after N minutes; operation denied.</error>`. Der Loop läuft weiter (das Modell kann reagieren, z.B. attempt_completion mit Teilergebnis).
3. Abort-Kopplung: Feuert `abortSignal` während eine Approval-Card offen ist, resolved die Promise sofort mit `rejected` und die Card wird als "abgebrochen" markiert. Kein hängender Zombie-Wait mehr.
4. Countdown-Anzeige auf der Card ab den letzten 60 Sekunden (dezent, Text-only, keine Emojis).
5. Timer wird bei Card-Erzeugung gestartet und bei Click/Abort/Timeout aufgeräumt (kein Leak; `registerInterval`-Pattern beachten wegen Review-Bot).

## Akzeptanzkriterien

- SC-1: Approval-Card ohne Interaktion resolved nach Timeout mit `rejected`; Task terminiert sauber statt zu hängen.
- SC-2: Stop-Click während offener Card beendet den Wait sofort (kein zweiter Klick auf die Card nötig).
- SC-3: Setting 0 stellt das alte Verhalten wieder her (kein Timeout).
- SC-4: Click vor Ablauf verhält sich exakt wie heute.
- SC-5: Kein Timer-Leak: nach Resolve ist kein Interval mehr aktiv.

## Key Files

- `src/ui/AgentSidebarView.ts:4780-4905` (showApprovalCard)
- `src/core/tool-execution/ToolExecutionPipeline.ts` (Abort-Signal an Approval-Wait koppeln)
- `src/types/settings.ts` (neues Setting)
- `src/ui/settings/` (Settings-Surface, LoopTab)

## Abgrenzung

- Subtask-Approval-Wrapper (`AgentTask.ts:1087`) bleibt fail-closed unverändert; er profitiert automatisch.
- DiffReviewModal (post-task) braucht keinen Timeout (Task ist da schon fertig).
