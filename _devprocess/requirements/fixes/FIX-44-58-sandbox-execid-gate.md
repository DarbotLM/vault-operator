# FIX-44-58: Sandbox-iframe akzeptiert Bridge-Nachrichten ohne aktive Execution-ID

> **Item**: FIX-44-58
> **Epic**: EPIC-44
> **Refs**: FIX-44-43, Codex-Audit 2026-07-14 M-5
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Schwere**: Low-Medium (Codex sagte Medium; Wirkung ueberzeichnet)
> **Created**: 2026-07-14

## Symptom

Der Sandbox-iframe wird nach normalem Abschluss oder Timeout nicht beendet (Warm-Singleton, Perf-Design). Verzoegerter Code (per `setTimeout`/Promise im Sandbox-Skript) laeuft danach weiter, und der Message-Handler bedient Bridge-Requests auch ohne aktive Execution-ID. Ein verzoegerter `vault-write` erhaelt dann keinen Checkpoint-Snapshot; ausserdem umgeht `vaultMkdir` das Write-Rate-Limit und den Snapshot generell.

## Root Cause

- `destroy()` (`IframeSandboxExecutor.ts:177`, das einzige mit `this.iframe.remove()`) laeuft nur bei Heap-Limit-Ueberschreitung und bei `onunload`. Der Erfolg-/Timeout-Pfad raeumt nur Tracking auf (`:110`, `:254`). Der iframe bleibt fuer die Plugin-Session aktiv, der `messageHandler` registriert.
- Der Handler loest `governanceTaskId` fuer eine bereits geloeschte `execGovernance`-Zuordnung auf `undefined` auf (`IframeSandboxExecutor.ts:275`). `snapshotBeforeWrite` returned bei `taskId===undefined` sofort (`SandboxBridge.ts:534`) -> verzoegerte Writes verlieren die Checkpoint-Zuordnung.
- `vaultMkdir` (`SandboxBridge.ts:196`) ruft weder `checkWriteRateLimit()` noch `snapshotBeforeWrite()`, anders als `vaultWrite` (`:170`).

## Warum die Wirkung ueberzeichnet ist

Verzoegerter Code gewinnt KEINE neue Faehigkeit. Es ist dieselbe Singleton-Bridge mit denselben Schranken: Deny-Zonen fuer `configDir` und Agent-Folder, `IgnoreService`, URL-Allowlist (4 CDNs, https-only), 10-MB-Write-Limit, Circuit-Breaker/Rate-Limit-Zaehler. Sandbox-Bridge-Writes laufen generell nicht durch die Approval-Pipeline, live wie verzoegert gleich. Realer Restschaden: (a) Writes aus Post-Completion-Code sind nicht per `restore_checkpoint` wiederherstellbar (fehlender Snapshot), (b) `vaultMkdir`-Ordner-Spam umgeht das Rate-Limit (mkdir erzeugt nur leere Ordner, idempotent, nichts zu ueberschreiben).

## Fix

1. Im `messageHandler` vor dem Bedienen eines Bridge-Requests pruefen, ob die ausstellende Execution noch aktiv ist: Requests verwerfen (drop oder Error-Response), deren `bridgeMsg.execId` nicht in `this.pending` liegt. Das begrenzt Bridge-Zugriff auf die Lebensdauer einer laufenden Execution und erhaelt den Warm-Singleton-Perf-Gewinn (kein iframe-Kill).
2. `vaultMkdir` durch `checkWriteRateLimit()` schicken (Paritaet zu `vaultWrite`); optional Snapshot fuer den Ordner-Parent, falls er relevant wird (Ordner-Neuanlage hat sonst nichts zu snapshotten).

Der iframe soll NICHT nach jedem Run zerstoert werden, das killt den Warm-Singleton; das `execId`-Gate erreicht dasselbe Sicherheitsziel ohne die Kosten.

## Regression tests

`src/core/sandbox/__tests__/iframeExecIdGate.test.ts`: eine Bridge-Nachricht mit abgelaufener/unbekannter `execId` wird verworfen (kein Vault-Write, kein Netzaufruf); eine Nachricht mit aktiver `execId` wird bedient. `SandboxBridge`-Test: `vaultMkdir` zaehlt gegen das Write-Rate-Limit.

## Kontext

Codex-Audit 2026-07-14 M-5, adversarialer Refute-Pruefer (PARTIALLY CONFIRMED). Verwandt: FIX-44-43 (sandbox governance taskId per execution), SEC-039-M1..M5 (SandboxBridge-Haertungen).
