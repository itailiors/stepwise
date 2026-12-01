# STEPWISE

Daily voice-leading ladder puzzle: slide one voice +-1/+-2 semitones per move to morph the Start chord into the Target
chord; every step must be a real chord. Vite + React 19 + TypeScript, zero backend. Live at
https://itailiors.github.io/stepwise/ (repo `itailiors/stepwise`); pushes to `main` run the check and deploy, PRs only
check. `README.md` has the commands and layout.

## Conventions

- Engine (`src/engine/`) is pure and tested: chord sets, move graph, Dijkstra solver, UTC-seeded daily generator.
  Keep it free of React and audio imports.
- `design/` is the visual source of truth.
- Dev only: `?date=YYYY-MM-DD` loads another day's puzzle.
- `base: './'` keeps the build portable; `SITE_URL` makes og tags absolute in CI.

## Definition of done

- `npm run check` (typecheck + Vitest incl. the 365-day generator stress test + production build) passes. Report the
  test count.
- UI change: look at it in the browser at 390x844.
