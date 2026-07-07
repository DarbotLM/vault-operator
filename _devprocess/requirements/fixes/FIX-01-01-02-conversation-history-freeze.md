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

## Fix (Vorschlag)

Jede Reassignment-Stelle von `this.conversationHistory` auditieren; die History des laufenden Tasks als Single Source of Truth für Saves nutzen (Save über die Task-Referenz, oder Conversation-Switch/Load blockieren solange ein Task läuft). Ergänzend beim Laden orphaned tool_use-Tails reparieren (synthetisches tool_result), damit Alt-Conversations nicht 400en.

## Regression test

Task starten, mid-task eine Conversation-Operation auslösen (load/clear/resume), Task abschließen lassen -> persistierte messages MÜSSEN den kompletten Task-Verlauf inkl. finaler assistant-Message enthalten; uiMessages und messages dürfen nicht divergieren.
