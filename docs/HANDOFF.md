# Handoff (2026-12-13)

## State
STEPWISE is live at https://itailiors.github.io/stepwise/ (repo itailiors/stepwise). Vite, React 19 and TypeScript, no backend. Pushes to main run the check and deploy; PRs only check.

## Shipped
- 2026-11-26: the daily puzzle web app, Pages deploy, and the Reharm Daily bridge (hub link, `daily:v1:stepwise` record, local-day puzzles).
- 2026-11-27: blind playtest fixes; ladder cards kept off the HUD on short phones; canonical link, sitemap and crawlable intro; docs/SEO.md.
- 2026-12-01: Pages actions moved to Node 24 majors; project CLAUDE.md added.
- 2026-12-13: intro moved from `noscript` into `#root`; this handoff and docs/STATUS.md added.

## Next
1. Search Console: verify the site and submit sitemap.xml (Itai).
2. Link to the game from portfolio-hub and the Reharm Lab site.
3. Competitor and keyword research; next SEO pass is 2027-02-03.

## Gotchas
- README.md holds the commands and layout; CLAUDE.md holds the conventions and definition of done.
- Changing the puzzle epoch, seed string or hash changes every future puzzle.
- `design/` and `assets/` are the design source of truth and are not edited.
- React replaces the static intro inside `#root` when it mounts.
