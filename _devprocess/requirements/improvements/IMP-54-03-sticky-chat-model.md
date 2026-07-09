# IMP-54-03: Zuletzt gewaehltes Chat-Modell persistiert (sticky)

- **Status:** Done / Built
- **Prioritaet:** P2
- **Refs:** EPIC-26, FEAT-26-05
- **Source:** USER (GitHub Issue #54.3, Felipe Spengler)
- **Branch:** fix/issue-54
- **Datum:** 2026-07-09

## Problem

Bei jedem Obsidian-Neustart oeffnet der Chat-Modell-Picker auf "Auto" statt auf dem
zuletzt gewaehlten Modell. Gewuenscht: Persistenz (optional).

## Root Cause

Die Modellwahl auf dem Provider-Pfad lebt nur im In-Memory-Feld `chatModelOverride`
([AgentSidebarView.ts](../../../src/ui/AgentSidebarView.ts)); es wird nie in data.json
geschrieben und es gibt kein Settings-Feld dafuer. Neustart -> neue View mit Default
`null` -> Label "Auto". Persistenz war bewusst nie implementiert (das Feld ist
per-Conversation, Reset bei Provider-Wechsel und Fresh-Chat). Der Legacy-Nicht-Provider-Pfad
persistiert dagegen bereits ueber `modeModelKeys`/`activeModelKey`.

## Fix (Produkt-Entscheidung: sticky)

- Zwei Settings-Felder: `lastChatModelByProvider: Record<providerId, modelId>` und
  `persistChatModel: boolean` (Default on). Per-Provider, weil eine gepinnte Modell-Id
  provider-spezifisch ist.
- Pure `resolveStickyChatModel(provider, savedMap, providerId, enabled)` in
  [chatModelDropdown.ts](../../../src/ui/sidebar/chatModelDropdown.ts), Guard gegen
  deprovisioned model id via `resolveOverrideModel`.
- Persist im Picker-`onSelect`, Restore bei View-Open, Provider-Switch und Fresh-Chat.
  Sticky-Verhalten (User-Entscheid): das Modell ueberlebt Neustart UND neue Chats; nur
  ein Provider-Wechsel laedt das gespeicherte Modell des neuen Providers (oder Auto).
- Toggle "Remember selected model" in Settings > Interface (Default on).
- i18n: zwei Keys in en + 8 Language Packs.

## Tests

`chatModelDropdown.test.ts` (5 neue Cases): gespeichertes gueltiges Modell zurueckgegeben;
deprovisioned id -> null; disabled -> null; kein Provider -> null; kein Map-Eintrag -> null.

## Files

- `src/types/settings.ts`, `src/ui/sidebar/chatModelDropdown.ts`,
  `src/ui/AgentSidebarView.ts`, `src/ui/settings/InterfaceTab.ts`,
  `src/i18n/locales/en.ts` + `src/i18n/locales/packs/*.json`

## Nicht betroffen

Inline-Chat-Surface (PluginWiring) spiegelt dasselbe Muster, bleibt aber bewusst
ausserhalb dieses Fixes (Report betraf die Sidebar).
