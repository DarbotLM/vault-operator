# FIX-44-38: Post-Task-Review: Esc/X/Backdrop-Dismiss wirkt identisch wie "Revert all"

**Status:** Built (2026-07-14)
**Prio:** P1
**Quelle:** Adversariales Multi-Agent-Review 2026-07-14 (CONFIRMED)
**Refs:** EPIC-44, FIX-44-16, FIX-44-14, ADR-153

## Problem

Wer das Post-Task-Review-Modal nur wegklickt (Esc, X-Button, Backdrop-Klick), verliert ALLE Agent-Änderungen des Runs, ohne je "Revert all" gedrückt zu haben.

**Kette:**
1. `EditReviewModal.onClose` (src/ui/edit-review/EditReviewModal.ts:148) settelt bei JEDER Schließung über `opts.onDiscard` (FIX-44-14 wollte damit nur den Gate-Deadlock verhindern).
2. `showEditReviewModal` verdrahtet `onDiscard` auf `resolve({ decisions: null })` (EditReviewModal.ts:56). Explizites Discard und stiller Dismiss sind damit byte-identisch.
3. `AgentSidebarView.showPostTaskReview` behandelt `decisions === null` unconditional als "alles zurückrollen" und ruft `revertReviewedFiles` (AgentSidebarView.ts:6102, seit FIX-44-16).

**Root Cause:** `decisions: null` ist überladen. Für das PRE-Write-Gate ist "Dismiss = Ablehnung" korrekt (nichts wird geschrieben). Für das POST-Task-Review ist dieselbe Antwort destruktiv (bereits gelandete Arbeit wird zerstört).

## Fix

1. **Ergebnis-Typ trägt die Unterscheidung:** `EditReviewResult` bekommt ein Pflichtfeld `outcome: 'applied' | 'discarded' | 'dismissed'`. `decisions: null` bleibt für beide Nicht-Apply-Fälle erhalten (Gate-Aufrufer unverändert korrekt: beides ist dort "nein").
2. **Modal unterscheidet die Pfade:** neues optionales `onDismiss` in den Modal-Optionen. Der explizite Discard-Button ruft `onDiscard`; `onClose` ohne Button-Antwort ruft `onDismiss` (Fallback auf `onDiscard`, damit der FIX-44-14-Kontrakt "ein Gate antwortet immer" für Alt-Aufrufer bestehen bleibt).
3. **Post-Task-Review:** `outcome === 'dismissed'` ist ein No-op (alle Dateien bleiben, Modal zu). Nur `outcome === 'discarded'` (expliziter "Undo all changes"-Button) rollt zurück, und zwar erst nach einem Confirm-Schritt (`confirmModal`, destructive), weil der Revert Agent-Arbeit zerstört.

## Nicht betroffen

- `showEditApprovalGate` (AgentSidebarView.ts:5226): prüft weiter `decisions`; Dismiss bleibt Ablehnung (Gate-Semantik, korrekt).
- `InlineChatOrchestrator.openReview`: prüft weiter `decisions === null`; Dismiss bleibt "nicht anwenden" (Pre-Write, korrekt).
- `gateNeverHangs.test.ts`: Kontrakt unverändert (jeder Exit settelt genau einmal).

## Akzeptanzkriterien

- [x] Esc/X/Backdrop auf dem Post-Task-Review lässt alle Dateien unangetastet.
- [x] "Undo all changes" fragt per Confirm-Modal nach, bevor revertiert wird.
- [x] Confirm abgelehnt: keine Datei angefasst.
- [x] Gate-Aufrufer verhalten sich unverändert (Dismiss = Rejection).
- [x] Neue i18n-Keys in en.ts und allen 8 Packs.

## Tests

`src/ui/edit-review/__tests__/dismissVsDiscard.test.ts` (TDD, RED vor Implementierung):
- Dismiss (onClose ohne Button) liefert `outcome: 'dismissed'` und ruft `onDiscard` nicht.
- Expliziter Discard-Button liefert `outcome: 'discarded'`.
- Apply liefert `outcome: 'applied'` mit Decisions.
- Ohne `onDismiss`-Option fällt onClose auf `onDiscard` zurück (Gate-Kontrakt).

## Key Files

- `src/ui/edit-review/EditReviewModal.ts` (Result-Typ, onDismiss-Pfad)
- `src/ui/AgentSidebarView.ts` (showPostTaskReview: outcome-Weiche + Confirm)
- `src/i18n/locales/en.ts` + `src/i18n/locales/packs/*.json` (Confirm-Texte)
