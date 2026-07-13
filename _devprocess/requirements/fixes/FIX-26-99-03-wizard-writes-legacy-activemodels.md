# FIX-26-99-03: First-Run-Wizard "Add model" schreibt Legacy-activeModels[] und triggert den Migrations-Hinweis

> **Item**: FIX-26-99-03
> **Epic**: EPIC-26
> **Feature**: FEAT-26-04 (Migration und Backwards-Compat)
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Created**: 2026-07-07

## Symptom

Eine frische Installation, die ihr erstes Modell über den "Add model"-Button des First-Run-Wizards anlegt, sieht beim nächsten Plugin-Load einmalig das MigrationNotificationModal ("Setup migrated to the new provider format"). Für den User wirkt das direkt nach dem Erstsetup verwirrend (Community-Issue #48, Punkt 1, Reporter fleps).

## Root Cause

[FirstRunWizardModal.ts:468-473](src/ui/modals/FirstRunWizardModal.ts#L468-L473) pusht das neue Modell in das Legacy-Array `settings.activeModels[]`, ohne `schemaVersion` zu setzen. Die One-Shot-Migration `activeModelsToProviders` (Guard: schemaVersion unset + providerConfigs leer + activeModels nicht leer) läuft dadurch beim nächsten Load und zeigt das Migrations-Modal. Der Sidebar-Onboarding-Pfad ist seit FIX-26-99-01 sauber (Teil-Fix 99-02 im Bundle: OnboardingFlow routet zu Settings > Providers statt activeModels[] zu schreiben); der Wizard-Pfad wurde damals nicht mitgezogen.

Kette: Wizard "Add model" → activeModels[]-Write ohne schemaVersion → shouldMigrate=true beim nächsten Load → Migration + MigrationNotificationModal.

## Fix (Vorschlag)

Wizard-Pfad auf providerConfigs[] umstellen (analog OnboardingFlow nach FIX-26-99-02) oder alternativ direkt migriert schreiben und `schemaVersion` setzen, so dass shouldMigrate für Wizard-Installs nie anspringt.

## Regression test

Frische Settings (schemaVersion unset, providerConfigs leer), Modell via Wizard-Pfad anlegen: providerConfigs[] enthält das Modell, activeModels[] bleibt leer, shouldMigrate liefert false.

## Kontext

Gefunden bei der Verifikation der Issue-#48-Antwort am 2026-07-07 (Release 3.2.1). Im öffentlichen Kommentar zu Issue #48 wurde zugesagt, dass der Rest-Fall getrackt ist und in einem kommenden Release bereinigt wird.

## Umsetzung (2026-07-13, Built)

Variante "providerConfigs[] direkt" umgesetzt (statt Redirect zu Settings, damit der Wizard-Flow erhalten bleibt): neuer purer Helper `applyWizardModelToProviderConfigs` in `src/ui/modals/wizardAddModel.ts`, gespiegelt an den Konvertierungsregeln von `activeModelsToProviders.ts` (Tier-Klassifikation via classifyModelTier, Custom-Endpoints unklassifiziert, Instance-ID `{type}-main`). Der Wizard-Callback schreibt nicht mehr in `activeModels[]`/`activeModelKey`, sondern ruft den Helper: Provider-Config anlegen oder mergen (dedupe per Modell-ID), `activeProviderId` setzen falls leer, `schemaVersion` stempeln, so dass shouldMigrate nie anspringt. Der Modell-Zaehler im Wizard-Status liest bereits providerConfigs (REF-08) und greift damit direkt. Nebeneffekt: das file-level eslint-disable in FirstRunWizardModal.ts wurde damit unused und ist entfernt.

Tests: `src/ui/modals/__tests__/wizardAddModel.test.ts` (8 Faelle, TDD RED zuerst): Canonical-Store-Write, activeModels bleibt leer, shouldMigrate false, Tier-Slot, Merge/Dedupe, Zweit-Provider, aktive Auswahl bleibt.
