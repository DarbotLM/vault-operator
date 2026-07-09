# FIX-54-01: Ctrl/Cmd+Enter sendet nicht zuverlaessig (send-with-enter off, Windows 11)

- **Status:** Done / Built
- **Prioritaet:** P1
- **Refs:** EPIC-01, FEAT-01-02
- **Source:** BUG (GitHub Issue #54.1, Felipe Spengler)
- **Branch:** fix/issue-54
- **Datum:** 2026-07-09

## Problem

Bei ausgeschaltetem "send with enter" (Enter macht Zeilenumbruch) sendet Ctrl+Enter
die Nachricht nicht. Nur der Button funktioniert. Gemeldet auf Windows 11.

## Root Cause

Der Haupt-Sende-Pfad der Sidebar ist bereits Windows-bewusst (`e.ctrlKey || e.metaKey`
in [AgentSidebarView.ts](../../../src/ui/AgentSidebarView.ts)), der gemeldete
Totalausfall ist aus dem Sidebar-Code allein nicht reproduzierbar. Drei reale Luecken:

1. **Autocomplete schluckt Enter.** [AutocompleteHandler.ts:172](../../../src/ui/sidebar/AutocompleteHandler.ts)
   konsumiert jedes Tab/Enter bei offenem Dropdown ohne Modifier-Check. Bei offenem
   `/`-, `@`- oder Workflow-Dropdown waehlt Ctrl+Enter einen Vorschlag statt zu senden.
2. **Inline-Panel ohne Ctrl+Enter-Pfad.** [InlineChatPanel.ts](../../../src/core/inline/chat/InlineChatPanel.ts)
   sendet nur bei nacktem Enter und ignoriert `sendWithEnter` komplett.
3. **Ctrl+Enter No-Op bei send-with-enter=on**, und der Sidebar-Handler hatte keinen
   `isComposing`-Guard (IME-Paritaet fehlte gegenueber dem Inline-Panel).

## Fix

- Pure, testbare Sende-Entscheidung [composerKeymap.ts](../../../src/ui/sidebar/composerKeymap.ts):
  `shouldSendOnEnter(e, sendWithEnter)`. Ctrl/Cmd+Enter ist ein universeller
  Send-Accelerator (unabhaengig vom Setting), nacktes Enter sendet nur bei
  `sendWithEnter=on`, Shift+Enter und IME-Composition senden nie.
- AutocompleteHandler laesst Modifier+Enter durchfallen (`&& !e.ctrlKey && !e.metaKey`).
- Sidebar-Composer und Inline-Panel nutzen die gemeinsame Entscheidung; die Sidebar
  schliesst nach dem Modifier-Send ein offenes Dropdown (`autocomplete.hide()`).

## Tests

`composerKeymap.test.ts` (8 Cases): Matrix aus Enter/Shift+Enter/Ctrl+Enter/Cmd+Enter
x sendWithEnter on/off x isComposing.

## Files

- NEU `src/ui/sidebar/composerKeymap.ts` + `__tests__/composerKeymap.test.ts`
- `src/ui/sidebar/AutocompleteHandler.ts`
- `src/ui/AgentSidebarView.ts`
- `src/core/inline/chat/InlineChatPanel.ts`

## Offen

Rueckfrage an den Reporter (im Issue-Kommentar gestellt): welche Oberflaeche
(Sidebar vs Inline-Panel) und ob ein Autocomplete-Dropdown offen war.
