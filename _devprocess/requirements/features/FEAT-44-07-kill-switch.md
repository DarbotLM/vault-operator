# FEAT-44-07: Kill-Switch (Default-Deny-Reset + Paranoid-Mode)

## Reasoned exception

78 Zeilen gegen Cap 65 (feature). Diese Feature-Spec entstand vor der DIA-3.6.0-Cap-Kalibrierung und trägt Success-Criteria, NFRs und Architecture-Considerations, die die Architektur-Phase und der Coding-Handoff brauchten. Kürzung würde Nachvollziehbarkeit für den Implementierungsstand verlieren.

> Status/Phase im BACKLOG. Epic: EPIC-44. Basis: ADR-153, FIX-44-25 (Presets),
> FEAT-44-21/FEAT-44-02a (Run-/Session-Grants).

## Anforderung

Es gab keinen Rückweg aus einer permissiven Konfiguration außer dem manuellen
Zurückdrehen jedes einzelnen Toggles, und keinen Modus, der unabhängig von der
Konfiguration jede Aktion fragen lässt. Zwei Teile:

### Teil (a): "Reset to default-deny" im Permissions-Tab

Ein Button, der nach einem Confirm-Modal:

1. das `restrictive`-Preset anwendet (`PRESETS.restrictive` aus UpdateSettingsTool,
   dieselbe Maschinerie wie `apply_preset`; Master aus, jede Kategorie aus),
2. alle Session-Grants leert (`plugin.sessionApprovedGrants.clear()`),
3. alle Run-Grants widerruft: die Run-Sets leben per Task in den Pipelines, der
   Settings-Tab erreicht sie nicht direkt. Lösung: In-Memory-Epoch-Zähler
   `plugin.approvalRevocationEpoch`; jede Pipeline merkt sich den bei der letzten
   Prüfung gesehenen Stand und leert ihr (geteiltes) Run-Set lazy beim nächsten
   `checkApproval`, wenn der Zähler gewandert ist.

### Teil (b): "Always ask (paranoid mode)"

Ein Laufzeit-Override: solange aktiv, fragt `checkApproval` für JEDEN Effekt außer
`read`/`ui`, unabhängig von Config, Presets und Run-/Session-Grants. Der Check läuft
als ERSTES in `checkApproval` (direkt nach der Effekt-Auflösung; unbekannte Tools
fragen ohnehin fail-closed).

**Persistenz-Entscheidung:** persistiert als einfaches Top-Level-Setting
`paranoidMode: boolean` (Default `false`), NICHT in `autoApproval`. Begründung:

- Überlebt den Reload. Ein Schutzschalter, der beim Neustart still abfällt, wäre
  eine Falle; genau das Szenario (misstrauischer Nutzer inspiziert einen fremden
  Skill über mehrere Sessions) braucht Persistenz.
- Außerhalb von `autoApproval`, damit der Drift-Vertrag
  (`autoApprovalConfigDrift.test.ts`) unberührt bleibt: der Override ist bewusst
  KEINE Kategorie (kein EFFECT_POLICY-Key, kein Preset-Feld), sondern eine Klammer
  um alle Kategorien.

**UI-Ehrlichkeit:** solange Paranoid aktiv ist, blendet die Approval-Karte die Buttons
"Allow for this run" / "Allow this session" / "Always allow" aus und das Edit-Review
bietet keine Scope-Buttons an; ein Button, dessen Grant nicht wirkt, wäre eine Lüge
(gleiche Regel wie bei effectToPermKey/alwaysAsk). Zusätzlich ignoriert `askOrDeny`
Grant-Flags defensiv, falls sie doch ankommen.

## Akzeptanzkriterien

- Paranoid an: `write_file` fragt trotz Master an + noteEdits an; `web_fetch` fragt
  trotz Run- und Session-Grant; `read_file`/`attempt_completion` laufen weiter auto.
- Paranoid an: `rememberForRun`/`rememberForSession` schreiben keine Grants.
- Reset-Button: `autoApproval` entspricht exakt `PRESETS.restrictive`, Session-Set leer,
  bestehende Run-Grants wirken nicht mehr (Epoch-Widerruf), Confirm-Modal davor.
- Drift-Test unverändert grün (paranoidMode ist kein Kategorie-Key).
- i18n en + 8 Packs.

## Key Files

- `src/types/settings.ts` (paranoidMode + Default)
- `src/main.ts` (approvalRevocationEpoch)
- `src/core/tool-execution/ToolExecutionPipeline.ts` (Paranoid-Check, Epoch-Widerruf)
- `src/ui/settings/PermissionsTab.ts` (Kill-Switch-Sektion)
- `src/ui/AgentSidebarView.ts` (Karten-Buttons unter Paranoid ausblenden)
- `docs/guides/safety-control.md` (Kill-Switch-Abschnitt)

## Review-Nachschärfung (adversarial Review 2026-07-14)

Der Review bestätigte die Epoch-Mechanik als korrekt, fand aber die design-
tragende Invariante ungepinnt: `RunGrantStore = {keys, epoch}` existiert genau
deshalb, weil eine per-Pipeline-Epoch von einer NACH dem Reset gebauten Subtask-
Pipeline frisch gestempelt würde und die vom Parent geerbten Grants am Widerruf
vorbeischmuggeln könnte. Kein Test baute dieses Szenario nach; ein späteres
Refactoring (Epoch zurück auf die Pipeline) wäre grün geblieben. Fix 2026-07-14:
neuer Test in `killSwitch.test.ts` (Parent grantet note-edit für den Run, Epoch
wird gebumpt, Child-Pipeline wird DANACH gebaut und adoptiert den Store via
`setRunApprovedEffects`, Assertion: der nächste `write_file` im Child fragt).
