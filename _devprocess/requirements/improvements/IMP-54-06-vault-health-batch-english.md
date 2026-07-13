# IMP-54-06: Bundled-Skill vault-health-batch auf Englisch übersetzen (bilingualer Trigger)

> **Item**: IMP-54-06
> **Epic**: EPIC-29
> **Feature**: FEAT-29-11 (Bundled-Skill-Materialisierung)
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Created**: 2026-07-13

## Symptom

GitHub-Issue #54 (Kommentar von ondreu): Deutsche Skill-Inhalte ziehen die Agent-Ausgabe für englischsprachige Nutzer ins Deutsche. 7 der ausgelieferten Skills waren vollständig deutsch geschrieben; nach dem pro-skills-Stripping (Release 3.2.3, sync-public.yml) ist davon nur noch `bundled-skills/vault-health-batch/SKILL.md` öffentlich (142 Zeilen, Free-Tier, Body begann mit "Du arbeitest Vault-Health-Findings AUTONOM in Batches ab"). Wird der Skill getriggert, landen 130+ Zeilen deutsche Anweisungen als Prompt-Material im Agent-Kontext, und der Agent antwortet englischen Nutzern teilweise auf Deutsch (German-Drift, verwandt mit FIX-54-02).

## Root Cause

Skill-Autorenschaft historisch auf Deutsch (Owner-Vault). Der Skill-Body wird vom SelfAuthoredSkillLoader 1:1 in den Kontext übernommen, es gibt keine Sprach-Normalisierung. Einzelne Trigger-Alternativen anderer Skills sind zusätzlich sprachgebunden (z.B. knowledge-ingest, pro-skill, out of scope hier).

## Fix (umgesetzt in imp/skill-language-en, Commit 644dd129)

- SKILL.md vollständig auf natürliches Englisch übersetzt. Funktionale Struktur unverändert: Frontmatter-Felder identisch (name, description, trigger, source, requiredTools), Tool-Referenzen, Phasen 1-3, Abschnitts-IDs 2a/2c/2d/2e/2f (die Lücke 2b existierte bereits im Original und bleibt erhalten), Token-Effizienz- und Autonomie-Regeln.
- Trigger bilingual: alle bestehenden Alternativen bleiben erhalten, neu hinzu kommen `fix.*health.*batch`, `health.*findings.*batch`, `autonom.*vault.*health`, `vault.*health.*autonom`. "autonom" matcht als Präfix auch "autonomous/autonomously" und deckt damit beide Sprachen ab. Länge 173 Zeichen, weit unter dem safeRegex-Limit von 500, keine ReDoS-Muster (der Loader kompiliert Trigger über `safeRegex(triggerSource, 'i')`, `src/core/utils/safeRegex.ts:35`).
- WICHTIGE EINORDNUNG (Review-Befund 2026-07-13): Der Trigger-Regex-Pfad ist zur Laufzeit toter Code. `matchSkills` (`src/core/skills/SelfAuthoredSkillLoader.ts:479`) hat seit FEAT-24-09 keinen einzigen Aufrufer mehr; die Skill-Auswahl läuft über das LLM per name+description via `getMetadataSummary` (Kommentar `SelfAuthoredSkillLoader.ts:428`), und `SkillFrontmatterValidator.ts:46-48` führt `trigger` explizit unter "Tolerated extras (read but ignored by the trigger pipeline)". Der bilinguale Trigger ist damit inertes Metadatum. Was Issue #54 tatsächlich behebt, ist der übersetzte Body (plus die bereits englische Description). Der Trigger-Umbau kostet nichts und schadet nichts, liefert aber keinen beobachtbaren Effekt, solange das Feld nicht wieder verdrahtet wird.
- Propagation an Bestands-Vaults: KEIN Version-Bump nötig. Der BuiltinSkillMaterializer (FIX-PERF-15) fingerprintet das Bundle per djb2 über Skill-Name + Datei-Pfad + `content.length` + `content.slice(0, 32)`. Die Übersetzung ändert die Content-Länge, der Marker `.builtin-bundle-hash` mismatcht beim nächsten Plugin-Load, und die volle Re-Materialisierung läuft. Die Bestandskopie trägt `source: builtin` und ist damit überschreibbar (kein user-, agent- oder plugin-Override greift).

## Nebenbefunde

- `sandbox-environment`: deutsche Trigger-Alternativen (`erstelle.*datei`) sind absichtlich bilingual, Body ist englisch. Kein Handlungsbedarf.
- `skill-creator`, `vault-operator-guide`: Body englisch, keine deutschen Reste (skill-creator-Description enthält absichtlich deutsche Trigger-Phrasen).
- NEU als FIX-54-08 erfasst: der `vault-operator-guide`-Trigger ist 503 Zeichen lang und überschreitet `MAX_PATTERN_LENGTH = 500` in safeRegex. Er würde deshalb literal-escaped und matchte nie, WENN der Trigger-Pfad liefe. Da `matchSkills` seit FEAT-24-09 keinen Aufrufer hat (siehe Einordnung oben), hat der Defekt heute keinen beobachtbaren Effekt; die Priorität von FIX-54-08 ist entsprechend P3, und der erste Schritt dort ist die Entscheidung, das Trigger-Feld zu deprecaten oder wieder zu verdrahten. Nicht in diesem Branch gefixt (Scope).

## Regression test / Verifikation

- Struktur-Check (Spiegel von quick_validate + safeRegex): Frontmatter parst, Name- und Description-Regeln erfüllt, Trigger kompiliert ohne Literal-Fallback, 8 bilinguale Positiv-Proben und 3 Negativ-Proben matchen korrekt. Hinweis: Die Regex-Proben verifizieren ein Feld, das zur Laufzeit nicht ausgewertet wird (siehe Einordnung im Fix-Abschnitt); sie sichern nur die syntaktische Integrität des Frontmatters. Zusätzlich geprüft: keine Em-Dashes, keine Emojis, keine deutschen Restwörter, kein AI-Vokabular.
- Korrektur der Verifikationszahlen (Review-Befund 2026-07-13): Trigger-Länge 173 Zeichen (nicht 172), SKILL.md-Größe 4536 -> 4366 Bytes (die Datei ist durch die Übersetzung geschrumpft). Die tragende Schlussfolgerung bleibt: `content.length` ändert sich, der Bundle-Fingerprint (`BuiltinSkillMaterializer.ts:86`) mismatcht, Re-Materialisierung läuft.
- `BuiltinSkillMaterializer.test.ts` (inklusive ADR-152-Grandfathering-Tests) grün, volle Suite grün.
- Der programmatische Batch-Prompt in `src/ui/AgentSidebarView.ts:1801` ("Follow the vault-health-batch skill") ist bereits englisch und matcht den Trigger weiterhin wörtlich.

## Kontext

IMP-54-07 (Open/Candidates) erfasst die ausstehende Produktentscheidung zu den sechs deutschen pro-skills (ingest, ingest-deep, knowledge-ingest, knowledge-rename, meeting-summary, skill-translator). Eine Übersetzung im Repo erreicht ge-grandfatherte Kopien in Bestands-Vaults nicht: Der Materializer iteriert per ADR-152 nur über Bundle-Skills, aus dem Public-Build gestrippte Skills werden nie angefasst. Der Owner nutzt mehrere dieser Skills selbst auf Deutsch.
