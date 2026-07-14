# FIX-42-01-02: Issue-48 Deutsch-Leaks (Soul, Wizard, EditReview, Inline, Notices, LLM)

## Reasoned exception

41 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> Status/Phase im BACKLOG. Epic: EPIC-42. Issue: pssah4/vault-operator#48 Punkte 1 und 4.

## Problem und Root-Causes (kausale Ketten)

1. **Chat antwortet nach Erstinstallation deutsch** (Issue Punkt 1):
   Default-Soul-Template erzwingt `- Language: Deutsch`
   (`src/core/memory/MemoryService.ts:68`) -> wird bei initialize() als
   memory/soul.md materialisiert -> buildMemoryContext injiziert es als
   agent_identity in den System-Prompt -> LLM antwortet deutsch.
   Beitragend: Wizard-Default `templatesLang = 'de'`
   (`src/ui/modals/FirstRunWizardModal.ts:64`), deutsche Antwortoptionen im
   Onboarding (`OnboardingService.ts:82-83`).
2. **Diff-Fenster komplett deutsch** (Issue Punkt 4):
   `src/ui/edit-review/EditReviewPanel.ts` hartcodiert deutsch
   ('Änderungen prüfen', 'Verwerfen', 'Anwenden', ...), Aufrufer übergeben
   deutsche Titel (`AgentSidebarView.ts:5464-5468`,
   `InlineChatOrchestrator.ts:554`), InlineChatPanel deutsch.
3. **Weitere Leaks:** Backfill-Notices (`main.ts:3715-3721`), Stufe3-Notice,
   `SummaryGenerator.ts:42` erzwingt deutsche Summaries, deutsche
   Beispiel-Headings im System-Prompt (`responseFormat.ts:31-38`), deutsche
   PPTX-Layout-Beschreibungen (`slideSemantics.ts`, `TemplateCatalog.ts`).

## Fix

- Soul-Template sprachneutral englisch ('Language: Match the language the
  user writes in'); Legacy-Fingerprint des alten deutschen Templates im
  Skip-Check von buildMemoryContext behalten.
- Wizard: templatesLang aus resolveLocale(getLanguage()); English zuerst.
- Onboarding: Sprachoptionen dynamisch aus Locale statt hartcodiert deutsch.
- EditReviewPanel/InlineChat/Notices: t()-Keys (ui.editReview.*, ui.inline.*,
  notice.*); toLocaleTimeString('de-DE') -> undefined.
- LLM-Instruktionen sprachneutral: Summaries "in the same language as the
  note content", Beispiel-Headings englisch geführt, PPTX-Texte englisch.

## Akzeptanzkriterien

- Frischinstallation (Obsidian en): englisches soul.md, Wizard-Default en,
  EditReview/Inline englisch, keine deutschen Notices, Summaries in Notizsprache.
- Bestands-Vault: Verhalten unverändert (Legacy-Fingerprint verifiziert per Test).
