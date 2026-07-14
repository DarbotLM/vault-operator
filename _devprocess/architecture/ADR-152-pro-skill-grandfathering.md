# ADR-152: Grandfathering fuer Pro-Skills bei Early Adoptern

## Reasoned exception

88 Zeilen gegen Cap 60 (adr). Dieses ADR entstand vor der DIA-3.6.0-Cap-Kalibrierung und dokumentiert Kontext, Alternativen und Konsequenzen einer realen Architekturentscheidung im vollen MADR-Format (globale CLAUDE.md Abschnitt F). Kürzung würde die Entscheidungsbegründung für künftige Wartung verlieren.

**Status:** `ACCEPTED`
**Datum:** 2026-07-10
**Kontext:** Skill-Monetarisierung (Free/Pro-Grenze), siehe `memory/project_skill_monetization.md`

---

## Kontext

Elf zuvor kostenlos gebuendelte Skills (humanizer, ingest, ingest-deep,
knowledge-ingest/-batch-ingest/-rename, meeting-summary, office-workflow,
presentation-design, skill-translator, skill-creator-pro) sind ab dem
naechsten Release Pro-Skills. Sie liegen unter `pro-skills/` und werden vom
Public-Build gestrippt (`sync-public.yml`, `promote-to-test.sh`), landen also
nicht mehr im oeffentlich ausgelieferten `main.js`.

Zentrale Frage: Was passiert mit Nutzern, die diese Skills bereits installiert
haben (Early Adopter), wenn sie das erste Release nach dem Split einspielen?
Sie sollen nicht bestraft werden. Der bereits installierte Stand soll erhalten
bleiben, kuenftige (paid) Updates aber nicht mehr ankommen. Analog dazu, wie
selbst erstellte User-Skills ein Update ueberleben.

Relevante Ist-Mechanik:

- `BuiltinSkillMaterializer.materializeAll()` schreibt die gebuendelten Skills
  bei jedem Plugin-Onload nach `.vault-operator/data/skills/{name}/`.
- Die Schleife iteriert ausschliesslich ueber `Object.entries(bundle)`. Es gibt
  keinen Pfad, der on-disk Skills loescht, die nicht (mehr) im Bundle stehen.
  Der Wipe-and-rewrite trifft nur Skills, die noch im Bundle sind.
- Auch der `VaultDNAScanner`-Cleanup raeumt nur Legacy-Layouts und
  `source: <plugin-id>`-Skills, keine `source: builtin` oder `source: pro`.
- Die `source: pro`-Umklassifizierung (Commit f3f3e3e7) haengt nur an `dev`,
  war nie public. Bis inkl. 3.2.2 lagen alle elf Skills als `source: bundled`
  vor und wurden vom Materializer zu `source: builtin` normalisiert. Bei jedem
  bestehenden Nutzer liegen sie also als `source: builtin` auf der Platte.

## Entscheidung

Das Grandfathering wird ueber den bestehenden Mechanismus realisiert, ohne
neuen Runtime-Code: Ein Skill, der aus dem gebuendelten `BUNDLED_SKILLS`
verschwindet, wird nicht mehr iteriert und seine on-disk Kopie bleibt
unveraendert erhalten (kein Update, keine Loeschung).

Dieses Verhalten wird als bewusste Garantie festgeschrieben:

1. **Regressions-Test** (`BuiltinSkillMaterializer.test.ts`, describe
   "Pro-skill grandfathering"): belegt, dass ein aus dem Bundle entfernter
   Skill (source builtin und source pro) erhalten bleibt, auch ueber mehrere
   Update-Zyklen.
2. **Code-Kontrakt**: Der Klassen-Header und die Iterations-Schleife in
   `BuiltinSkillMaterializer.ts` dokumentieren das Verhalten und verbieten
   explizit ein "Orphan-Cleanup", das nicht-gebuendelte Skills loescht.

Es wird **kein** License-Gate und **keine** explizite lifetime-Markierung
eingefuehrt. Die vorhandenen Kopien sind `source: builtin` und damit ohnehin
"trusted"; ein spaeteres hartes Gate auf `source: pro` wuerde sie automatisch
durchlassen. Sollte ein License-Server realistisch werden, ist eine
Einmal-Migration (Kopien als `entitlement: grandfathered` taggen) der
Anschluss-ADR.

## Alternativen

- **Aktive Loeschung entfernter Skills (Orphan-Cleanup):** verworfen. Wuerde
  Early Adoptern gekaufte/installierte Skills wegnehmen. Genau das soll nicht
  passieren. Das Fehlen dieses Cleanups ist hier ein Feature, kein Bug.
- **Explizite lifetime-Markierung jetzt:** verworfen als Over-Engineering,
  solange kein License-System existiert. Die `source: builtin`-Eigenschaft der
  Alt-Kopien liefert die gleiche Grandfathering-Wirkung ohne Zusatzcode.
- **Nichts dokumentieren, auf den Nebeneffekt verlassen:** verworfen. Das
  Nicht-Loeschen waere ein impliziter Seiteneffekt, den ein spaeteres
  Refactoring unbemerkt brechen koennte.

## Konsequenzen

- Early Adopter behalten die elf Skills 1:1, ohne kuenftige Updates. Ziel
  erreicht, ohne neuen Runtime-Code.
- Ein aus dem Bundle entferntes Skill bleibt als Orphan auf der Platte liegen.
  Das ist ab jetzt gewolltes, getestetes Verhalten.
- `skill-creator` bleibt im Free-Bundle und wird beim Update mit der Lite-
  Version ueberschrieben (Namenskonflikt mit der neuen Pro-Variante
  `skill-creator-pro`). Da die aufgewertete Variante nie public war, verliert
  kein Early Adopter etwas Vorhandenes. Die Aufwertung gibt es nur ueber
  `skill-creator-pro`, das public nicht ausgeliefert wird.
- Wer die Pro-Skills nach dem Split frisch installiert (leerer Vault), bekommt
  sie nicht. Grandfathering gilt nur fuer bereits installierte Kopien.
- Neuer Provider-/Materializer-Code muss diese Garantie respektieren: kein
  Loeschen von on-disk Skills, die nicht im Bundle stehen.
