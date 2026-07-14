# FIX-44-44: Post-Task-Review koppelt an tatsächlich ungeprüfte Writes statt an den Master-Toggle

**Status:** Built (2026-07-14)
**Prio:** P2
**Quelle:** Adversariales Multi-Agent-Review 2026-07-14 (CONFIRMED)
**Refs:** EPIC-44, FIX-44-16, FEAT-44-10, FEAT-44-02, FIX-44-38, ADR-153

## Problem

`showPostTaskReview` (AgentSidebarView.ts:6040) returnte, sobald `autoApproval.enabled !== true`. Die FIX-44-16-Begründung ("der User hat den Diff bereits am Gate gesehen") gilt aber nur für Tools mit `previewEdit`. Bei Master-Toggle OFF landeten ohne jede Diff-Fläche:

- Writes über CUD-Tools OHNE previewEdit (generate_canvas, create_base, extract_zip, ingest_*, Office-Creators, vault_health_check, ...): der User sah nur eine Namens-Karte, nie den Inhalt.
- Writes, die ein Run-Scope-Grant (FEAT-44-02 "Apply, and don't ask again this run") auto-approved hat: erster Write mit Diff, alle folgenden ohne.

## Fix (richtige Flughöhe: Pipeline weiß es)

Die Pipeline ist die einzige Stelle, die pro Tool-Call weiß, ob ein Write individuell diff-geprüft wurde:

1. `ApprovalResult.diffReviewed?: boolean`: von `askOrDeny` gesetzt, wenn ein `previewEdit`-Preview an die Karte ging UND der User explizit approved hat. Namens-Karten (kein Preview), Settings-Auto und Run-Scope-Auto setzen es nicht.
2. `ContextExtensions.onUnreviewedWrite?: (toolName) => void`: von `executeTool` nach erfolgreicher Ausführung eines `isWriteOperation`-Tools gefeuert, wenn `diffReviewed !== true`. Der finalContent-Pfad (User hat im Gate editiert) feuert nicht: dort wurde der Diff gesehen und der User-Inhalt geschrieben.
3. Wiring: `AgentTaskCallbacks.onUnreviewedWrite` durch AgentTask (beide executeTool-Sites) und den FastPath-Gate-Pick (FIX-44-33-Muster).
4. Sidebar: pro Task ein Flag `taskHadUnreviewedWrites`; das Post-Task-Review öffnet genau dann, unabhängig vom Master-Toggle. Waren ALLE Writes individuell diff-approved, bleibt es zu (kein zweites, schwächer aussehendes Approval, die FIX-44-16-Lehre).

Sicher erst durch FIX-44-38: das Review öfter zu zeigen ist harmlos, weil Dismiss jetzt ein No-op ist.

## Verhaltensmatrix

| Konstellation | Review? |
|---|---|
| Master OFF, alle Writes über previewEdit-Gate approved | nein |
| Master OFF, mind. ein Write über Namens-Karte (kein previewEdit) | ja |
| Master OFF, Run-Scope-Grant deckt Folge-Writes | ja |
| Master ON, Kategorie auto-approved | ja |
| Nur Reads/UI-Tools | nein (taskWriteCount 0) |

## Akzeptanzkriterien

- [x] Pipeline feuert onUnreviewedWrite für auto-approved Writes (Settings und Run-Scope).
- [x] Pipeline feuert onUnreviewedWrite für Namens-Karten-Approvals ohne Preview.
- [x] Pipeline feuert NICHT für previewEdit-Approvals, nicht für den finalContent-Pfad, nicht für Reads, nicht für Rejections.
- [x] Post-Task-Review öffnet bei Master OFF, wenn ungeprüfte Writes existieren.
- [x] Post-Task-Review bleibt zu, wenn jeder Write individuell diff-approved war.

## Tests

`src/core/tool-execution/__tests__/unreviewedWriteSignal.test.ts` (TDD): Matrix oben auf Pipeline-Ebene.

## Key Files

- `src/core/tool-execution/ToolExecutionPipeline.ts` (diffReviewed + Signal)
- `src/core/AgentTask.ts` (Callback-Kontrakt + Wiring)
- `src/core/FastPathExecutor.ts` (Gate-Pick)
- `src/ui/AgentSidebarView.ts` (Flag + neues Review-Gate)
