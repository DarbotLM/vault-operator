# FEAT-44-07: Kill-Switch (Default-Deny-Reset + Paranoid-Mode)

> Status/Phase im BACKLOG. Epic: EPIC-44. Basis: ADR-153, FIX-44-25 (Presets),
> FEAT-44-21/FEAT-44-02a (Run-/Session-Grants).

## Anforderung

Es gab keinen Rueckweg aus einer permissiven Konfiguration ausser dem manuellen
Zurueckdrehen jedes einzelnen Toggles, und keinen Modus, der unabhaengig von der
Konfiguration jede Aktion fragen laesst. Zwei Teile:

### Teil (a): "Reset to default-deny" im Permissions-Tab

Ein Button, der nach einem Confirm-Modal:

1. das `restrictive`-Preset anwendet (`PRESETS.restrictive` aus UpdateSettingsTool,
   dieselbe Maschinerie wie `apply_preset`; Master aus, jede Kategorie aus),
2. alle Session-Grants leert (`plugin.sessionApprovedGrants.clear()`),
3. alle Run-Grants widerruft: die Run-Sets leben per Task in den Pipelines, der
   Settings-Tab erreicht sie nicht direkt. Loesung: In-Memory-Epoch-Zaehler
   `plugin.approvalRevocationEpoch`; jede Pipeline merkt sich den bei der letzten
   Pruefung gesehenen Stand und leert ihr (geteiltes) Run-Set lazy beim naechsten
   `checkApproval`, wenn der Zaehler gewandert ist.

### Teil (b): "Always ask (paranoid mode)"

Ein Laufzeit-Override: solange aktiv, fragt `checkApproval` fuer JEDEN Effekt ausser
`read`/`ui`, unabhaengig von Config, Presets und Run-/Session-Grants. Der Check laeuft
als ERSTES in `checkApproval` (direkt nach der Effekt-Aufloesung; unbekannte Tools
fragen ohnehin fail-closed).

**Persistenz-Entscheidung:** persistiert als einfaches Top-Level-Setting
`paranoidMode: boolean` (Default `false`), NICHT in `autoApproval`. Begruendung:

- Ueberlebt den Reload. Ein Schutzschalter, der beim Neustart still abfaellt, waere
  eine Falle; genau das Szenario (misstrauischer Nutzer inspiziert einen fremden
  Skill ueber mehrere Sessions) braucht Persistenz.
- Ausserhalb von `autoApproval`, damit der Drift-Vertrag
  (`autoApprovalConfigDrift.test.ts`) unberuehrt bleibt: der Override ist bewusst
  KEINE Kategorie (kein EFFECT_POLICY-Key, kein Preset-Feld), sondern eine Klammer
  um alle Kategorien.

**UI-Ehrlichkeit:** solange Paranoid aktiv ist, blendet die Approval-Karte die Buttons
"Allow for this run" / "Allow this session" / "Always allow" aus und das Edit-Review
bietet keine Scope-Buttons an; ein Button, dessen Grant nicht wirkt, waere eine Luege
(gleiche Regel wie bei effectToPermKey/alwaysAsk). Zusaetzlich ignoriert `askOrDeny`
Grant-Flags defensiv, falls sie doch ankommen.

## Akzeptanzkriterien

- Paranoid an: `write_file` fragt trotz Master an + noteEdits an; `web_fetch` fragt
  trotz Run- und Session-Grant; `read_file`/`attempt_completion` laufen weiter auto.
- Paranoid an: `rememberForRun`/`rememberForSession` schreiben keine Grants.
- Reset-Button: `autoApproval` entspricht exakt `PRESETS.restrictive`, Session-Set leer,
  bestehende Run-Grants wirken nicht mehr (Epoch-Widerruf), Confirm-Modal davor.
- Drift-Test unveraendert gruen (paranoidMode ist kein Kategorie-Key).
- i18n en + 8 Packs.

## Key Files

- `src/types/settings.ts` (paranoidMode + Default)
- `src/main.ts` (approvalRevocationEpoch)
- `src/core/tool-execution/ToolExecutionPipeline.ts` (Paranoid-Check, Epoch-Widerruf)
- `src/ui/settings/PermissionsTab.ts` (Kill-Switch-Sektion)
- `src/ui/AgentSidebarView.ts` (Karten-Buttons unter Paranoid ausblenden)
- `docs/guides/safety-control.md` (Kill-Switch-Abschnitt)
