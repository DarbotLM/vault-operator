# FIX-55-04: ChatGPT-OAuth Fetch-Status-Singleton kann durch parallelen Refresh überschrieben werden (Notice-Fehlklassifikation)

> **Item**: FIX-55-04
> **Epic**: EPIC-26
> **Feature**: FEAT-26-02 (Model Discovery)
> **Status**: siehe BACKLOG.md
> **Prio**: P3
> **Created**: 2026-07-13

## Symptom

Nach einem manuellen Refresh im ProviderDetailModal kann die Notice den falschen Ausgang melden: "Fallback" obwohl der manuelle Refresh live war, oder umgekehrt. Selten und rein kosmetisch (die persistierte Modell-Liste selbst ist korrekt).

## Root Cause

`lastModelFetchStatus` in `src/api/providers/chatgpt-oauth.ts` ist ein Modul-Singleton. `handleRefresh` (ProviderDetailModal.ts, um Zeile 1031) liest ihn per `getLastChatGptOAuthModelFetch()` erst NACH dem `await` von `discovery.refreshProvider(...)`. Läuft dazwischen ein zweiter `fetchChatGptOAuthModels` (refreshOnStartup beim Boot, maybeAutoRefresh nach Credential-Save, zweites offenes Modal), gewinnt dessen Ergebnis den Singleton und die Notice klassifiziert den manuellen Refresh falsch.

Kette: manueller Refresh startet Fetch A → paralleler Fetch B startet → A endet (markiert Status) → B endet (überschreibt Status) → handleRefresh liest Status von B → Notice meldet B statt A.

## Fix (Vorschlag)

Ein Timestamp-Vergleich (`status.at >= refreshStartMs`) reicht NICHT: beide konkurrierenden Fetches laufen nach dem Start des manuellen Refresh, der Vergleich kann sie nicht unterscheiden. Sauber ist ein Rückgabekontrakt: `fetchChatGptOAuthModels` liefert den Status pro Aufruf zurück (z.B. `{ models, fetch: ChatGptOAuthModelFetchStatus }`), `ModelDiscoveryService.refreshProvider` reicht ihn provider-spezifisch durch, `handleRefresh` liest den Status seines eigenen Aufrufs statt des Getters. Der Getter kann für Boot-Diagnose bestehen bleiben.

## Regression test

Zwei überlappende `fetchChatGptOAuthModels`-Aufrufe (einer live, einer Fallback): der Rückgabewert jedes Aufrufs trägt seinen eigenen Status, unabhängig von der Reihenfolge der Completion.

## Kontext

Adversarial-Review-Fund (Low) auf dem Branch fix/issue-55 (2026-07-13), Follow-up zu FIX-55-03. Bewusst nicht im selben Branch gefixt: der Rückgabekontrakt zieht durch den generischen Discovery-Pfad (ModelDiscoveryService ist provider-agnostisch) und ist den kosmetischen Effekt in dieser Welle nicht wert.
