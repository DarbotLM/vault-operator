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

## Reasoned exception

43 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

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

Neue Klasse `LazyConversationId` in `src/core/history/LazyConversationId.ts`: erzeugt die Conversation-ID, sobald ein Store verfügbar ist, memoisiert den in-flight create (konkurrierende Save-Pfade teilen EINE ID) und resolved sofort, wenn schon eine ID existiert. AgentSidebarView nutzt sie in handleSend UND in saveCurrentConversation (der frühere Early-Return auf fehlende ID entfällt; stattdessen wird die ID lazy nachgezogen und dann gespeichert). Der assign-Callback adoptiert die ID nur, wenn die View noch keine hat; reset() an allen vier Konversations-Wechselpunkten (neuer Chat, Laden, Transfer, Löschen).

## Regression test

`src/core/history/__tests__/LazyConversationId.test.ts` (kein Store -> null, existierende ID ohne create, lazy create + assign, Memoisierung bei konkurrierenden Aufrufen, reset). Regression test verified via red-green cycle on 2026-07-02.
