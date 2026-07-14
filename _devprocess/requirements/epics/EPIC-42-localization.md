# EPIC-42: UI Localization (9 Sprachen)

## Reasoned exception

69 Zeilen gegen Cap 40 (epic). Dieses Epic entstand vor der DIA-3.6.0-Cap-Kalibrierung und bündelt Feature-Liste, Wellenplanung und Kontext für ein mehrwöchiges Vorhaben. Kürzung würde die Wellenplanung-Nachvollziehbarkeit verlieren.

> Status und Phase leben im BACKLOG (`_devprocess/context/BACKLOG.md`), nicht hier.

## Kontext

Das Plugin-UI ist Englisch mit deutschen Leaks (GitHub-Issue pssah4/vault-operator#48).
Ziel: vollständige UI-Lokalisierung (Settings, Dialoge, Chat-UI, Buttons, Notices)
in 9 Sprachen, plus Beseitigung aller Deutsch-Leaks für englischsprachige User.

Evidenzbasis: Deep-Research 2026-07-03 (99 Agenten, 24 verifizierte Claims).
Ergebnis: en, de, zh, zh-TW, ja, ko, es, fr, ru lohnen sich. Hindi gestrichen
(Obsidian-eigene Übersetzung nur 31 % fertig, keinerlei Plugin-Praxis), Thai
gestrichen (vollständige App-Übersetzung, aber keine Community-Signale).
Russisch aufgenommen (4,5 % Traffic, größte real gepflegte Locale-Datei bei
Excalidraw UND Kanban). Details: memory project_localization_wave.md.

## Entscheidungen

1. Sprachwahl strikt via `getLanguage()` aus 'obsidian'. Fallback `en`.
   KEIN eigenes Sprach-Setting im Plugin. (User-Entscheidung 2026-07-03)
2. Obsidian-Locale-Codes sind führend: `zh` = vereinfacht, `zh-TW` = traditionell.
3. LLM-facing Strings (System-Prompts `src/core/prompts/`, Tool-Descriptions
   `src/core/tools/`) bleiben Englisch. MCP-Wire bleibt neutral.
4. Eigene leichte t()-Schicht bleibt (kein i18next): kein Laufzeit-Sprachwechsel
   nötig (Obsidian-Reload), kein Lazy-Loading möglich (single-file main.js).
5. Graph-Expansion-Default-Werte folgen dem OKF-Standard (type, description,
   related, moc), NICHT der UI-Sprache. Property-Namen sind Vault-Schema.
   (User-Entscheidung 2026-07-03, Vault bereits auf OKF umgestellt)

## Scope

| Item | Inhalt |
|---|---|
| FEAT-42-01 | i18n-Kern Multi-Locale: Registry, resolveLocale, initI18n, TranslationKey-Typ, Paritätstests, en.ts-Cleanup (Em-Dashes, tote Keys, toter DiffReviewModal) |
| FIX-42-01-01 | OKF-Defaults: Graph-Expansion-Settings auf OKF (type/description/related/moc), Fallback-Zentralisierung, Reset-Button, TaskNoteCreator |
| FIX-42-01-02 | Issue-48 Deutsch-Leaks: Soul-Template, Wizard, Onboarding, EditReviewPanel, InlineChat, Notices, LLM-Instruktions-Neutralisierung |
| FEAT-42-04 | String-Sweep: ~250-400 hartcodierte UI-Strings nach t(), Inventar-Skript, Codemod, ESLint-Guard |
| FEAT-42-05 | Übersetzungen der 8 Sprachen als on-demand Language Packs (JSON-Assets, hash-gepinnt, en gebündelt); Tooling (export-chunks, assemble-locale, fill-missing) |
| FEAT-42-06 | Doku: docs Languages-Seite, Release Notes, Pflegeprozess |

## Abgrenzung (out of scope)

- Übersetzung der bundled Skills und Templates (deferred).
- Plural-Grammatik-Engine (ru/pl-Pluralformen; bestehende {{count}}-neutrale Sätze reichen).
- Muttersprachler-QA-Pass (deferred, Community-Feedback-Kanal via docs).
- Issue-48-Punkte 3 (Raw-Stream-Anzeige) und 5 (Provider-Quick-Switcher): eigene Backlog-Items, nicht Teil dieses EPICs.

## Akzeptanzkriterien (EPIC-Ebene)

1. Obsidian auf Deutsch -> Plugin-UI komplett deutsch; Obsidian auf en/zh/zh-TW/ja/ko/es/fr/ru -> jeweilige Sprache; unbekannte Locale -> Englisch.
2. Frischinstallation unter Obsidian-en zeigt nirgends deutsche Strings (Issue-48-Punkte 1, 2, 4 behoben).
3. Key-Parität aller 9 Locales Test-erzwungen (Packs gegen en); {{var}}-Platzhalter identisch; keine Em-Dashes, keine Emojis.
4. Bestands-Settings (data.json) bleiben unangetastet; OKF gilt nur für Neuinstallationen plus explizitem Reset-Button.
5. main.js bleibt unter der Obsidian-Sync-5-MB-Schwelle NICHT gesprengt DURCH die Lokalisierung: en gebündelt, 8 Sprachen on-demand. Ergebnis 5.14 MB (Lokalisierung trägt faktisch nichts bei). Strikt unter 5.0 MB = Folge-Item FIX-42-06-01.
6. Suite grün, tsc clean, Review-Bot clean.

## Architektur-Entscheidung (Nachtrag 2026-07-03)

Ursprünglich als gebündelte `.ts`-Locales geplant. Messung: 9 Sprachen
gebündelt = 7.83 MB (CJK/kyrillisch 3 Byte/Zeichen). Umgestellt auf
on-demand Language Packs (Muster der Optional Assets): Englisch gebündelt,
8 Sprachen als hash-gepinnte JSON-Release-Assets, on-demand geladen. Details
in FEAT-42-05.

## Plan

Implementierungsplan: `~/.claude/plans/buzzing-baking-boole.md` (Session 2026-07-03).
Phasen P1-P5, jede Phase unabhängig deploybar, Build+Deploy je Schritt.
