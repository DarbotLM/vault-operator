# FIX-44-43 / FIX-44-45: Sandbox-Governance-TaskId pro Execution statt Bridge-Zustand

- **Status:** Built
- **Priorität:** FIX-44-43 P2, FIX-44-45 P1
- **Refs:** EPIC-44, FIX-44-04, ADR-153
- **Quelle:** Adversarial Multi-Agent-Review 2026-07-14 (beide CONFIRMED)
- **Owner:** sebastian-claude-fable-5 @ 2026-07-14

## Problem

FIX-44-04 hat Sandbox-Writes an die Checkpoint-Kette angebunden: vor der
Script-Ausführung binden `evaluate_expression` und `run_skill_script` die
`context.taskId` per `setGovernanceContext` an die SandboxBridge, damit
`snapshotBeforeWrite` jeden Bridge-Write unter dem richtigen Task snapshottet.
Zwei Defekte in dieser Mechanik:

### FIX-44-43 (P2): Last-writer-wins bei überlappenden Executions

`SandboxBridge.setGovernanceContext` (SandboxBridge.ts, vorher Zeile 71 ff.)
ref-zählt zwar die Tiefe, hält aber nur EINEN `governanceTaskId`-Slot ohne
Restore beim Release.

Kausale Kette:
1. Task A bindet `task-A`, startet Sandbox-Script (z. B. Background-Run).
2. Task B bindet `task-B` während A noch läuft (Sidebar-Run): Slot wird
   überschrieben, Depth = 2.
3. Writes von Task A werden jetzt unter `task-B` gesnapshottet.
4. `restore_checkpoint` für Task A findet As Writes nicht; nach Bs Release
   (Depth = 1, Slot bleibt `task-B`) sind auch As restliche Writes falsch
   attribuiert.

Root Cause: die Governance-Zuordnung lebt als mutabler Zustand auf der warm
geteilten Bridge-Singleton-Instanz statt an der einzelnen Execution.

### FIX-44-45 (P1): DynamicTool (custom_*) bindet gar keinen Kontext

`DynamicTool.execute` (DynamicToolFactory.ts, vorher Zeile 52) ruft
`sandboxExecutor.execute` OHNE Governance-Bindung auf. `snapshotBeforeWrite`
ist damit ein No-op: Sandbox-Writes aus custom_*-Skill-Tools laufen ohne
Checkpoint und sind unwiederherstellbar. Exakt die Verlustklasse, die
FIX-44-04 für evaluate_expression/run_skill_script geschlossen hat.

## Fix

Die taskId reist pro Execution statt als Bridge-Zustand:

1. `ISandboxExecutor.execute` bekommt einen optionalen dritten Parameter
   `options: SandboxExecutionOptions` mit `governanceTaskId`.
2. Beide Executors (Process, Iframe) merken sich pro Execution-Id die
   taskId (`Map<execId, taskId>`, aufgeräumt bei result/error/timeout/
   destroy/worker-exit).
3. Die Sandbox-Seite (sandbox-worker.ts, sandboxHtml.ts) erzeugt die
   vault-/requestUrl-Proxies PRO Execution und hängt die Execution-Id als
   `execId` an jede Bridge-Message. Die früheren globalen Proxies entfallen;
   Module-Code sieht die Proxies weiterhin über die Function-Parameter
   (`vault`, `requestUrl`) und über `ctx`.
4. Die Executors lösen beim Bridge-Write die `execId` zur taskId auf und
   reichen sie als Parameter an `SandboxBridge.vaultWrite` /
   `vaultWriteBinary` durch; `snapshotBeforeWrite(path, taskId)` nutzt den
   Parameter statt des Instanz-Slots.
5. `setGovernanceContext`, der Slot `governanceTaskId` und der Refcount
   `governanceDepth` sind gelöscht (Interface, beide Executors, Bridge,
   beide Tool-Callsites).
6. FIX-44-45: `DynamicTool.execute` übergibt `{ governanceTaskId:
   context.taskId }` genau wie EvaluateExpressionTool und
   RunSkillScriptTool (ToolExecutionContext.taskId ist Pflichtfeld,
   types.ts:224).

Single-Task-Verhalten bleibt byte-kompatibel: ein Task, ein Script, Writes
werden wie bisher unter dessen taskId gesnapshottet; ohne taskId (z. B.
CodeModuleCompiler-Validierungslauf, nackter Unit-Test) wird wie bisher
nicht gesnapshottet.

## Abgrenzung

- Kein neuer Approval-Gate-Pfad: die Effektklasse `sandbox` und das
  Approval selbst (ADR-153) sind unberührt, es geht nur um die
  Checkpoint-Attribution.
- Keine neuen Settings, keine i18n-Keys, keine UI.
- Writes, die ein Script nach dem Ende seiner Execution noch absetzt
  (fire-and-forget ohne await), verlieren die Zuordnung und werden nicht
  gesnapshottet; das entspricht dem bisherigen Verhalten nach dem
  finally-Release.

## Akzeptanzkriterien

1. Zwei überlappende Executions mit verschiedenen taskIds: jeder Write
   wird unter der taskId SEINER Execution gesnapshottet (Test:
   sandboxGovernanceTaskId.test.ts, RED gegen den alten Stand).
2. custom_*-Tool-Write triggert snapshotBeforeWrite mit der taskId aus dem
   ToolExecutionContext (Test: DynamicToolFactory.governance.test.ts, RED
   gegen den alten Stand).
3. Ohne governanceTaskId kein Snapshot (Pinning, unverändert).
4. Bestehende Governance-Tests (Deny-Zonen, IgnoreService, Checkpoint)
   bleiben grün; volle Suite grün; Build clean.

## Key Files

- `src/core/sandbox/ISandboxExecutor.ts` (SandboxExecutionOptions)
- `src/core/sandbox/ProcessSandboxExecutor.ts`, `IframeSandboxExecutor.ts`
  (execId-zu-taskId-Map, Durchreichen an die Bridge)
- `src/core/sandbox/sandbox-worker.ts`, `sandboxHtml.ts` (per-Execution-
  Proxies, execId in Bridge-Messages)
- `src/core/sandbox/SandboxBridge.ts` (vaultWrite/vaultWriteBinary mit
  taskId-Parameter, Slot und Refcount entfernt)
- `src/core/tools/agent/EvaluateExpressionTool.ts`, `RunSkillScriptTool.ts`
  (Options statt setGovernanceContext)
- `src/core/tools/dynamic/DynamicToolFactory.ts` (FIX-44-45-Bindung)
