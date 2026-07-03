# FIX-40-02-01: Bedrock-Test-Mocks tot seit der Lazy-SDK-Umstellung

> **Item**: FIX-40-02-01
> **Feature**: IMP-40-02-01 (EPIC-40 Welle 2, FIX-PERF-13)
> **Epic**: EPIC-40
> **Priorität**: P2 (Test-Infrastruktur; verdeckte aber wochenlang echte Regressions-Sicht)
> **Status**: siehe BACKLOG.md
> **Entdeckt**: 2026-07-03 (EPIC-41 Session 4, beim Bau der Bedrock-Golden-Fixtures)

## Problem

Seit Ende Juni liefen 11 Bedrock-Tests dauerhaft rot (`bedrock-reasoning-effort.test.ts` 10x, `bedrock-gateway.test.ts` 1x) und wurden in jedem Handoff als "pre-existing, ohne Diff-Bezug" mitgeschleppt. Jede Welle musste die 11 Failures mental ausfiltern; eine ECHTE Bedrock-Regression wäre darin unsichtbar gewesen.

## Root Cause

FIX-PERF-13 (EPIC-40 Welle 2) stellte den BedrockProvider auf lazy SDK-Load um: der Client entsteht seitdem erst in `getClient()` und wird in `clientPromise` gecached. Die Tests mockten aber weiter das ALTE Instanzfeld `provider.client`, das seitdem nie mehr gelesen wird:

- `bedrock-reasoning-effort.test.ts` setzte `provider.client = { send }` — der Mock griff nie; der echte dynamic import lief und die Assertions sahen nie einen Request.
- `bedrock-gateway.test.ts` las `provider.client.middlewareStack` — undefined, TypeError.

Der Provider-CODE war die ganze Zeit korrekt; alle 22 Assertions bestehen mit korrektem Mock unverändert.

## Fix

- Effort-Tests: Mock auf `provider.clientPromise = Promise.resolve({ send })` umgestellt.
- Gateway-Test: Client via `await provider.getClient()` auflösen, dann `middlewareStack.identify()` prüfen.

## Verifikation

Suite komplett grün: 361/361 Testdateien, 3888 passed, 0 failed (erstmals seit der FIX-PERF-13-Welle).

## Lehre

Mocks auf private Felder driften stumm, wenn das Feld wegrefaktoriert wird — der Mock schlägt nicht fehl, er greift einfach nie. Die EPIC-41-Golden-File-Suite (IMP-41-03-03) mockt deshalb den Dispatch-PUNKT (clientPromise/stream-Methode), nicht Konstruktions-Interna, und schlägt bei Drift sichtbar fehl statt still zu missen.
