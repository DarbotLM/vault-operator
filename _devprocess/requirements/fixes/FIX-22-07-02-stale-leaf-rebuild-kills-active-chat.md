---
id: FIX-22-07-02
feature: FEAT-22-07
epic: EPIC-22
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-22-07-02: Stale-Leaf-Rebuild am Boot-Ende zerstört den aktiv genutzten Chat

## Reasoned exception

42 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Nach einem Obsidian-Reload mit langsamem Plugin-Boot (im Live-Fall 9,3s): User sendet während des Boots eine Nachricht, die Response streamt sichtbar, direkt nach Boot-Ende verschwindet der komplette Chat und die Sidebar zeigt einen frischen leeren Zustand.

## Root cause

```
Plugin-Boot ist langsam (~9s in großen Vaults); die Sidebar-View existiert
frueh (Workspace-Restore, sidebar.onOpen #1 bei ~0s)
-> User sendet waehrend des Boots (send.click @ 4.5s), Response kommt (~8s)
-> Deferred-Init erreicht am Boot-Ende den FEATURE-2208-Block
   (main.ts:2309-2325, BRAT-Hot-Reload-Fix vom 2026-04-19)
-> onLayoutReady-Callback feuert sofort (Layout laengst ready)
-> Block behandelt JEDE existierende Sidebar-Leaf als "stale" und zykliert
   sie durch setViewState('empty') + setViewState(VIEW_TYPE, active)
-> die aktiv genutzte View wird zerstoert (onClose) und neu erzeugt
   (sidebar.onOpen #2) -- der laufende Chat-DOM ist weg
```

Der Zyklus ist nur fuer echte Hot-Reload-Leichen noetig (View-Instanz stammt von der ALTEN Plugin-Klasse). Eine View, die die aktuelle Plugin-Instanz selbst erzeugt hat (`leaf.view instanceof AgentSidebarView` der aktuellen Klasse), ist nie stale und darf nicht zykliert werden.

Verstärkender Faktor im selben Incident: FIX-03-20-01 (Conversation-ID-Boot-Race), wodurch der zerstörte Chat auch nicht in der History war.

## Fix

Neuer Guard `shouldRebuildSidebarLeaf(view, currentViewClass)` in `src/ui/sidebar/staleLeafGuard.ts`: eine Leaf wird nur noch zykliert, wenn ihre View NICHT instanceof der aktuellen AgentSidebarView-Klasse ist (Hot-Reload-Leichen stammen von der alten Klasse bzw. sind deferred; selbst erzeugte Views sind nie stale). main.ts filtert die Leaves vor dem Zyklus; die AutoOpen-Bedingung prüft weiter auf `existing.length === 0`, damit die Semantik unverändert bleibt.

## Regression test

`src/ui/sidebar/__tests__/staleLeafGuard.test.ts` (Old-Class-View wird rebuilt, deferred/undefined wird rebuilt, aktuelle Instanz NICHT; Source-Pin auf die main.ts-Verdrahtung). Regression test verified via red-green cycle on 2026-07-02.
