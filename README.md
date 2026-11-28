# AntennaLab

**Open Source Antenna Design & RF Calculator** — a free progressive web app for radio amateurs, SDR enthusiasts and engineers. Antenna calculators, RF formulas, technical schematics, a frequency reference and a knowledge base. Everything runs in the browser, works offline after the first load, needs no server and no registration.

[Русская версия](README.ru.md)

> Results are **calculated estimates for initial design**, not guaranteed optimal dimensions of a real antenna. Trim and tune with an antenna analyzer.

## Features

- **Antenna calculator**: half-wave dipole, quarter-wave monopole, ground plane, full-wave loop, biquad. Each antenna has its own mathematical model, shows the formulas used, its assumptions and limitations.
- **Visualizer**: SVG schematics with dimension lines that update as you type; zoomable on phones.
- **RF tools**: wavelength, frequency converter, decibels, dBm, SWR / return loss, coaxial cable loss, Ohm’s law.
- **Frequency database**: 39 bands and services with wavelengths, search and category filters.
- **Knowledge base**: 10 short articles (waves, resonance, impedance, matching, SWR, gain, polarization, patterns, coax).
- **History**: save calculations locally (IndexedDB) and reopen them.
- **Settings**: language (English / Russian, auto-detected), dark / light theme, units, result precision, local data management.
- **PWA**: installable, offline-capable, explicit “new version available” prompt.

## Tech stack

TypeScript · React 19 · Vite · Tailwind CSS 4 · React Router (hash routing) · i18next · Lucide icons · IndexedDB · Vitest · vite-plugin-pwa.

## Getting started

Requires Node.js 20.19 or newer.

```bash
npm install
npm run dev        # development server
npm test           # unit tests (math core, storage, formatting, translations)
npm run lint       # ESLint
npm run build      # type-check + production build into dist/
npm run preview    # serve the production build locally
```

The service worker is generated only for production builds, so test the PWA with `npm run build && npm run preview`.

## Deployment (GitHub Pages)

The repository contains `.github/workflows/deploy.yml`.

1. Commit `package-lock.json` (created by the first `npm install`); the workflow uses `npm ci`.
2. Push to `main`.
3. In the repository go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. The site is published at `https://maksim-source-windows.github.io/AntennaLab/`.

The base path comes from the `VITE_BASE` environment variable (`/AntennaLab/` in CI, `/` locally). If you rename the repository, change it in `.github/workflows/deploy.yml`. The app uses hash routing (`/#/calculator/dipole`), because GitHub Pages cannot rewrite unknown paths to `index.html`.

## Project structure

```
src/
├─ core/          math: no React, no i18n, no DOM (units, antennas/, rf/)
├─ data/          frequency database, knowledge-base structure
├─ features/      screens: dashboard, calculator, visualizer, rf-tools, …
├─ components/    ui/ (Button, Card, Field …) and layout/ (sidebar, bottom nav)
├─ storage/       localStorage settings, IndexedDB history
├─ state/         settings context
├─ i18n/          i18next setup and locales/{en,ru}/*.json
├─ hooks/, lib/, pwa/, app/
tests/            Vitest tests (mirrors src/)
docs/             ARCHITECTURE.md
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details, including how to add a new antenna or tool.

## Math and accuracy

- λ = c / f with c = 299 792 458 m/s. Dipole: L = k·λ/2 (the classic L ≈ 143/f is shown as a reference value). Monopole: L = k·λ/4. Ground plane: radiator k·λ/4, radials kr·λ/4 at a chosen droop angle. Loop: C = k·λ. Biquad: side S = k·λ/4, wire 8·S, reflector spacing d·λ.
- The factors k are inputs with sensible defaults, not universal constants.
- Impedance, gain and patterns are **not** computed. They appear only as clearly labelled typical theory values. For serious design use an EM simulator such as NEC2 (planned integration).
- Reference values in the tests were computed independently.

## Screenshots

Screenshots are not included yet. Add them to `docs/screenshots/` and link them here.

## Roadmap

- Custom presets and named saved antennas (IndexedDB stores are versioned for this).
- More antennas: J-pole, Yagi, helix, patch.
- NEC2-based simulation (impedance, gain, patterns) for supported designs.
- Export of results (PDF / JSON), import of history.
- Wire-diameter-dependent shortening factors from verified sources.
- More RF tools (impedance matching networks, link budget, Smith chart).
- More languages.

## License

Not chosen yet. MIT is proposed; a `LICENSE` file will be added once confirmed.
