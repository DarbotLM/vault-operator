# FIX-55-03: gpt-5.6 fehlt in der ChatGPT-OAuth-Discovery; stiller Static-Fallback maskiert Fehlschlaege

> **Item**: FIX-55-03
> **Epic**: EPIC-26
> **Feature**: FEAT-26-02 (Model Discovery)
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-13

## Symptom

Nutzer mit ChatGPT-Subscription sehen die neuen GPT-5.6-Modelle nicht in der Modell-Liste, obwohl der offizielle Codex-Client sie anbietet. Ein fehlgeschlagener Live-Fetch faellt kommentarlos auf die statische 3-Modell-Liste zurueck; der User sieht "Refresh done" und haelt die veraltete Liste fuer vollstaendig (GitHub Issue #55, Reporter fleps).

## Root Cause

Drei Ursachen in `src/api/providers/chatgpt-oauth.ts`:

1. Der Codex-Backend keyed die ausgelieferte Modell-Palette auf die client_version im User-Agent. `CODEX_CLIENT_VERSION` war auf `0.140.0` gepinnt (Juni-2026-Lineup); eine veraltete Version bekommt das alte Modell-Set ohne gpt-5.6 serviert.
2. `KNOWN_MODELS` (statischer Fallback) endete bei gpt-5.5; gpt-5.6 fehlte.
3. `fetchChatGptOAuthModels` schluckt jeden Fehler in einem nackten `catch {}` und liefert stumm den Fallback; weder Log noch UI-Signal. Dazu cached ModelDiscoveryService das Ergebnis 24h, ein einmaliger stiller Fehlschlag haelt also einen Tag.

Kette: gepinnte alte client_version → Backend liefert altes Lineup (bzw. Fetch schlaegt fehl) → bare catch verschluckt den Fehler → statischer 3-Modell-Fallback wird persistiert → 24h-Cache → User sieht dauerhaft eine veraltete Liste ohne Hinweis.

## Fix

1. `CODEX_CLIENT_VERSION` auf `0.144.3` (verifiziert 2026-07-13 gegen https://registry.npmjs.org/@openai/codex/latest, version-Feld).
2. `gpt-5.6` in `KNOWN_MODELS` + MODEL_SUGGESTIONS (constants.ts). Nur die Reporter-bestaetigte ID; die API-Doku (developers.openai.com/api/docs/models/all, abgerufen 2026-07-13) listet `gpt-5.6-sol`/`-terra`/`-luna` als Platform-API-IDs, die gegen den Codex-Backend nicht verifiziert sind und deshalb NICHT in den Codex-Fallback aufgenommen werden.
3. Fallback sichtbar machen: `catch` loggt per `console.debug`; Modul exportiert `getLastChatGptOAuthModelFetch()` (source: live/fallback + reason). Der Refresh-Flow im ProviderDetailModal zeigt bei Fallback eine i18n-Notice (`settings.providers.refreshCodexFallback`) statt des normalen "Refresh done".
4. Nebenfund im selben Pfad: `pickModelForTest` (ProviderDetailModal) nutzte hart `gpt-5'` als Test-Connection-Fallback, eine vom Backend zurueckgezogene ID (400) → auf `CHATGPT_OAUTH_DEFAULT_TEST_MODEL` umgestellt.

## Regression test

`src/api/providers/__tests__/chatgptOAuthModelFetch.test.ts`: KNOWN_MODELS enthaelt gpt-5.6 und weiterhin gpt-5.5/5.4/5.4-mini; Live-Erfolg setzt source 'live'; Fetch-Fehler/kein Token setzen source 'fallback' mit reason und liefern die statische Liste. `chatgptOAuthSuggestions.test.ts`: Suggestions bieten gpt-5.6 an und bleiben Subset von KNOWN_MODELS.

## Kontext

GitHub Issue #55 (https://github.com/pssah4/vault-operator/issues/55). codex-cli-Version und Modell-IDs am 2026-07-13 per WebFetch verifiziert (npm registry + OpenAI-Doku).
