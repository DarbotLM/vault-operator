---
id: FIX-03-20-01
feature: FEAT-03-20
epic: EPIC-03
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-03-20-01: Send vor ConversationStore-Init -- Chat wird nie in die History gespeichert

## Symptom

Eine Konversation, deren erste Nachricht während des Plugin-Boots gesendet wurde, taucht nie in der Chat-History auf, obwohl die Response vollständig ankam. Alle Save-Aufrufe (onComplete, onClose, Auto-Save) laufen still ins Leere.

## Root cause

```
Plugin-Boot ist langsam; ConversationStore wird erst spaet im Deferred-Init
erzeugt (main.ts:2142; im Live-Fall ~8s nach Boot-Start)
-> User sendet bei ~4.5s
-> handleSend: `if (!this.activeConversationId && this.plugin.conversationStore)`
   (AgentSidebarView.ts:1621) -- Store ist noch undefined, es wird KEINE
   Conversation-ID erzeugt
-> activeConversationId bleibt fuer die gesamte Konversation null
-> saveCurrentConversation (AgentSidebarView.ts:3114) guarded auf
   `!this.activeConversationId` und returned still -- bei onComplete,
   bei jedem Auto-Save UND bei onClose
-> Konversation wird nie persistiert, History-Eintrag fehlt
```

Die ID-Erzeugung passiert nur einmalig beim ersten Send; wird der Zeitpunkt verpasst, gibt es keinen Recovery-Pfad. Fix-Richtung: ID lazy nachziehen, sobald der Store verfügbar ist (z.B. in saveCurrentConversation: Store da + ID fehlt + Messages vorhanden -> ID erzeugen, dann speichern).

Im Live-Incident vom 2026-07-02 kombiniert mit FIX-22-07-02 (View-Zerstörung am Boot-Ende): Chat weg UND nicht in der History.

## Fix

{offen}

## Regression test

{offen}
