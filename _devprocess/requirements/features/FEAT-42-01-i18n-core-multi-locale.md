# FEAT-42-01: i18n-Kern Multi-Locale

> Status/Phase im BACKLOG. Epic: EPIC-42.

## Anforderung

Die bestehende t()-Schicht (`src/i18n/index.ts`, en-only, 1426 Keys) wird
multi-locale-fähig: Locale-Registry mit statischen Imports, Auflösung der
aktiven Sprache strikt über `getLanguage()` aus 'obsidian', Fallback-Kette
active -> en -> raw key. Kein eigenes Sprach-Setting.

## Umfang

1. `resolveLocale(obsidianLang)`: exakter Match ('zh-TW'), dann Basis-Sprache
   ('zh-HK' -> 'zh'), sonst 'en'. SUPPORTED_LOCALES = en, de, zh, zh-TW, ja,
   ko, es, fr, ru.
2. `initI18n()` früh in `onload()` (main.ts); Lazy-Fallback in t() für
   Modul-Level-Aufrufe und Tests. Kein Laufzeit-Sprachwechsel nötig
   (Obsidian-Sprachwechsel löst App-Reload aus).
3. Interpolations-Härtung: replaceAll mit Replacer-Funktion ($-Muster in Werten).
4. Type-Safety: en.ts auf `satisfies Translations`, `TranslationKey = keyof
   typeof en`; Locale-Dateien später als `Record<TranslationKey, string>`.
   t()-Signatur bleibt `key: string` (dynamische Keys existieren, z.B.
   ProviderDetailModal tier-Keys).
5. Tests (TDD): Resolver, Lookup-Kette, Interpolation, Paritätstest-Harness
   (Key-Sets, {{var}}-Multisets, kein Em-Dash, keine Emojis, keine leeren Werte).
6. Cleanup: 52 Em-Dashes in en.ts, tote Keys settings.language.* +
   settings.tab.language, toten src/ui/DiffReviewModal.ts löschen.
7. tests/stubs/obsidian.ts: getLanguage-Export.

## Akzeptanzkriterien

- npm test grün, tsc clean, Build clean, UI unverändert englisch.
- resolveLocale deckt exakt/Basis/unbekannt ab (Tests).
- Paritätstest läuft gegen alle registrierten Locales (P1: nur en).

## Key Files

- src/i18n/index.ts, src/i18n/types.ts, src/i18n/locales/en.ts
- src/i18n/__tests__/i18n.test.ts, localeParity.test.ts (neu)
- tests/stubs/obsidian.ts, src/main.ts (onload)
