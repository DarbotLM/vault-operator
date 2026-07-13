# IMP-54-05a: Discoverability-Hinweis für den Effort-Slider

**Status:** Built
**Prio:** P2
**Quelle:** Issue [#54](https://github.com/pssah4/vault-operator/issues/54), öffentlich zugesagt vom Owner ("I will surface a hint to make it discoverable")
**Branch:** feature/effort-custom-providers
**Datum:** 2026-07-14

## Problem

Der Reasoning-Effort-Slider erscheint nur wenn (a) ein Modell gepinnt ist
(Auto aus), (b) Thinking On ist und (c) das Modell effort-fähig ist. User im
Auto-Modus sehen nie einen Slider und schließen daraus, dass das Feature nicht
existiert (so geschehen in #54). Es gibt keinerlei Hinweis, was fehlt.

## Lösung

Eine einzeilige, dezente Hint-Zeile im Chat-Model-Picker an der Stelle, an der
der Slider stünde. Sichtbar nur wenn Thinking On ist und die übrigen
Vorbedingungen nicht erfüllt sind; zwei Varianten:

- Auto aktiv (kein Pin): "Effort is set automatically while routing is on.
  Pin a model to control it." (bestehender, bisher ungenutzter Key
  `ui.sidebar.effortAutoHint`, in allen Packs bereits übersetzt)
- Modell gepinnt, aber nicht effort-fähig: neuer Key
  `ui.sidebar.effortHintOptIn` ("This model has no effort levels. For custom
  endpoints you can enable them in the provider settings.")

Pure Logik in `effortOverride.ts`: `effortControlVisibility` bekommt den
Pin-Zustand als dritten Parameter und liefert
`'control' | 'hint-pin' | 'hint-model' | 'none'`. Thinking Off bleibt `'none'`
(keine Zeile, kein Clutter). Die Zeile toggelt live mit dem Thinking-Switch,
wie die Slider-Zeile selbst.

## Abgrenzung

- Kein Hint im Chat-Header oder in Settings, nur im Picker-Popover.
- Kein Link/Button zur Provider-Konfiguration (eine Zeile, kein Clutter).
- FIX-55-01-Rows (manuelle Tier-Overrides) verhalten sich wie discovered
  Modelle.

## Akzeptanzkriterien

1. Auto aktiv + Thinking On: Hint-Zeile "pin a model" statt Slider.
2. Gepinnt + Thinking On + nicht effort-fähig: Hint-Zeile "enable in provider
   settings".
3. Gepinnt + Thinking On + effort-fähig: Slider wie bisher, kein Hint.
4. Thinking Off: weder Slider noch Hint (unverändert).
5. Umschalten des Thinking-Switch bei offenem Popover blendet Hint/Slider
   live ein und aus.

## Key Files

- `src/ui/sidebar/effortOverride.ts` (Visibility-Logik)
- `src/ui/sidebar/ChatModelPickerPopover.ts` (Hint-Row-Rendering)
- `src/i18n/locales/en.ts` + 8 Packs (`ui.sidebar.effortHintOptIn`)
- `styles.css` (`.chat-model-picker-effort-hint`)

## Tests

- `src/ui/sidebar/__tests__/effortOverride.test.ts`
  (Visibility-Matrix inkl. Pin-Zustand)
