# AntennaLab architecture

## Layers

```
features/ (screens) ──► hooks/ ──► state/ (settings)
        │                          storage/ (localStorage, IndexedDB)
        ▼
     core/   ◄── pure TypeScript: no React, no i18n, no DOM
```

- **`src/core`** is the mathematical core. Functions take numbers in SI units (Hz, m) and return an `Outcome<T>`: either `{ ok: true, data }` or `{ ok: false, errors }`. They never throw and never produce text: errors and notes are **codes** (`not_positive`, `initial_estimate`, …) that the UI translates. Antenna and parameter ids are stable identifiers and are never translated.
- **`src/features`** are screens. They contain no formulas: they call the core and format the result.
- **`src/storage`** wraps `localStorage` (settings) and IndexedDB (history). Both degrade gracefully when storage is blocked.
- **`src/i18n`** holds the i18next setup and `locales/{en,ru}/*.json` (one file per namespace). No user-visible strings live in components.

## The antenna model contract

Every antenna implements `AntennaModel` (`src/core/antennas/types.ts`):

```ts
interface AntennaModel {
  id: AntennaId
  params: ParamSpec[]      // dimensionless inputs: id, unit, default, min, max, step
  formulas: FormulaSpec[]  // shown to the user: id + language-independent expression
  calculate(frequencyHz, values): Outcome<AntennaResult>
}
```

`AntennaResult` carries the frequency, wavelength, effective parameters, a list of named dimensions (metres) and note codes. The calculator form, result list, formulas card, history and drawings are all generated from this contract, so they do not need to change when an antenna is added.

### Adding an antenna

1. `src/core/antennas/<name>.ts`: a pure `calculate…()` function plus the `AntennaModel` object. Validate with `core/validate.ts`.
2. Register it in `registry.ts` (`ANTENNA_IDS`, `ANTENNA_MODELS`) and extend the `AntennaId` union.
3. Add a drawing in `src/features/visualizer/drawings/` and register it in `AntennaDrawing.tsx`.
4. Add translations to both `antennas.json` files: `types.<id>`, `params.*`, `dimensions.*`, `formulas.*`, `notes.*`, `drawing.alt.<id>`.
5. Add tests with independently computed reference values in `tests/core/antennas.test.ts`.

`tests/i18n/locales.test.ts` fails if a translation is missing or the two languages diverge.

### Adding an RF tool

Add the pure function to `src/core/rf/`, a component in `src/features/rf-tools/` built on `ToolPanel`, register the id in `toolList.ts` and `RfToolsPage.tsx`, and add translations under `tools:<id>` and `tools:list.<id>`.

## Routing

`HashRouter`, because GitHub Pages cannot rewrite unknown paths to `index.html`. Routes:

| Route | Screen |
|---|---|
| `/` | Dashboard |
| `/calculator/:antennaId?` | Antenna calculator |
| `/visualizer/:antennaId?` | Visualizer |
| `/tools/:toolId?` | RF tools |
| `/frequencies` | Frequency database |
| `/knowledge/:topicId?` | Knowledge base |
| `/history`, `/settings`, `/more` | History, settings, mobile menu |

Pages are loaded with `React.lazy`. History and the frequency database open the calculator through router `state` (a saved record or a frequency).

## Storage

| Data | Where | Key / store |
|---|---|---|
| Language | localStorage | `antennalab.language` |
| Theme | localStorage | `antennalab.theme` (also read by `index.html` before first paint) |
| Units, precision | localStorage | `antennalab.prefs` (JSON, validated field by field on load) |
| Saved calculations | IndexedDB `antennalab` v1 | store `history`, newest 200 kept; only inputs are stored, results are recomputed |

IndexedDB schema changes go through `upgrade()` in `src/storage/db.ts` with a bumped `DB_VERSION`.

## PWA

`vite-plugin-pwa` with `registerType: 'prompt'`: the new service worker waits until the user presses “Update” (`src/pwa/PwaStatus.tsx`). Only the app shell (JS, CSS, HTML, SVG, PNG) is precached; no external resources are cached or loaded (system fonts only). The manifest `scope` and `start_url` follow `VITE_BASE`.

## Design system

Tokens are CSS variables in `src/index.css` (`--c-bg`, `--c-surface`, `--c-accent`, …), switched by the `dark` class on `<html>` and exposed to Tailwind through `@theme inline`. Components in `src/components/ui` use only these tokens. Radii are small by design.

## Known limitations

- Antenna models give geometry only. Impedance, gain and patterns are not computed (see notes in the UI).
- The shortening factors are user inputs with defaults; their dependence on wire diameter is not modelled.
- Frequency allocations are typical (mostly ITU Region 1) and vary by country.
