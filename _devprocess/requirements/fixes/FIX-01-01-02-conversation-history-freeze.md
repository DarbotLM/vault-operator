---
id: FIX-01-01-02
feature: FEAT-01-01
epic: EPIC-01
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-07
---

# FIX-01-01-02: Persistierte API-History friert mid-task ein, uiMessages wachsen weiter

## Symptom

Die in ConversationStore persistierte API-History (`messages`-Array) endet mitten im Task, teils mit einem orphaned assistant `tool_use` ohne tool_result, obwohl der Task nachweislich sauber abschloss und die finale Antwort in `uiMessages` steht. Beim Wieder-Laden einer solchen Conversation drohen 400er (orphaned tool_use) und stale Read-backs.

## Evidenz (aus dem FIX-41-03-01-Trace, 2 belegte Fälle)

- `2026-06-21-411f4128ee27.json` (Poolboy): API-History endet bei assistant edit_file tool_use (#31); der Edit lief laut Op-Log 10:54:43.651 erfolgreich, Telemetrie meldet completed 10:54:50.894, die volle finale Antwort existiert NUR in uiMessages[29] (ts 10:54:50.901).
- `2026-07-07-f33fd84fa0c9.json`: API-Tail stoppt mitten in task-1783435298635 (letzte assistant-Message #105, read_file ~14:42:33), während uiMessages[16] die fertige Antwort des Tasks trägt (14:43:20.984).

## Root-Cause-Hypothese

`ConversationStore.save` ([ConversationStore.ts:262-273](src/core/history/ConversationStore.ts#L262-L273)) überschreibt beide Arrays plain; die Divergenz muss also aus den Array-REFERENZEN der Sidebar stammen: `this.conversationHistory` wird während eines laufenden Tasks neu zugewiesen bzw. vom History-Array des Tasks entkoppelt (Kandidaten: loadConversation, clearConversation, pendingResume [AgentSidebarView.ts:3151-3155](src/ui/AgentSidebarView.ts#L3151-L3155)), sodass Saves einen stale API-Tail persistieren. Vermutlich die Wurzel der FIX-01-04-01-Signatur (stale read-back -> Agent erzeugt Duplikate).

## Fix (umgesetzt 2026-07-07)

Referenz-Audit ergab fünf Reassignment-Stellen von `this.conversationHistory` (pendingResume vor task.execute ist safe; loadConversation, clearConversation, importConversation, deleteConversation-active sind die Gefahrenstellen). Umsetzung: `refuseWhileTaskRuns()`-Guard, der die vier Operationen bei laufendem Task (`currentAbortController` gesetzt) mit einer Notice verweigert (neuer i18n-Key `ui.sidebar.taskRunningNoSwitch`, en + alle 8 Language Packs). Damit kann die Array-Referenz, in die der laufende Task schreibt, nie mehr mid-task entkoppelt werden. Alt-Conversations mit eingefrorenen orphaned-tool_use-Tails werden vom bestehenden BUG-017-Orphan-Cleanup im Send-Pfad (AgentTask.ts:1449) abgefangen (kein 400).

## Regression test

Guard-Verhalten ist UI-gebunden (AgentSidebarView hat keinen Test-Harness; akzeptierte Projekt-Gap analog EPIC-41-Testing). Live-Smoke: Task starten, während er läuft einen History-Eintrag anklicken bzw. New Chat ausführen -> Notice erscheint, Conversation bleibt; nach Task-Ende funktioniert der Wechsel. Die Persistenz-Invariante (messages enthält den kompletten Task-Verlauf) ist damit konstruktiv gesichert.
