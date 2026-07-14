# FIX-54-11: 401-Scope-Fehler wurde als "Invalid API key" angezeigt

Status: Built | Prio: P2 | Datum: 2026-07-14 | Issue-Kontext: Feldbefund gpt-5.6-sol

## Problem
OpenAI-Project-Keys mit Modell-Beschränkung antworten mit 401 "You have insufficient permissions for this operation." Der Key ist dabei gültig. Die Chat-UI titelte jeden 401 als "Invalid API key. Check the agent settings." und schickte den Nutzer zur falschen Fehlersuche (Feldbefund: gpt-5.6-sol lief in Turn 1 durch und 401te in Turn 2, waehrend ein Key-Problem gesucht wurde; tatsaechlich serverseitige Zugriffsdurchsetzung auf ein Limited-Access-Modell).

## Root Cause
Kette: AgentSidebarView.getErrorTitle -> Branch `status === 401 -> ui.error.invalidKey` ohne Unterscheidung zwischen Auth-Fehler (Key falsch) und Authorisierungs-Fehler (Key gueltig, Scope/Modellzugriff fehlt).

## Fix
Neuer pure Classifier `isInsufficientPermissionsAuthError` (src/ui/errorTitleClassifier.ts, unit-getestet, 6 Cases) matcht Scope-/Permission-Wortlaut auf 401/403 (oder ohne Status bei eindeutigem Wortlaut) VOR dem invalidKey-Branch. Neuer i18n-Key ui.error.insufficientPermissions (en + 8 Packs). Reine Anzeige-Schicht, kein Provider-Wire betroffen.
