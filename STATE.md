# STATE — malaysia_lifeofweeks
<!-- layer: state · status: living · budget: 80 lines -->
verified: 2026-12-15 at 01a6cd007 by npm run build exit 0 and the Mandate 0.2.0 lint at 0 FAIL, after the move to Mandate 0.2.0 merged

## Now
- A browser-only React + Vite life-in-weeks app; deployment is not recorded in the repo.
- Adopted the house standard at Minimal tier (PR #1, merged 2026-10-06): AGENTS.md, CLAUDE.md, STATE.md, CI with build and standard-check required on main.
- Mandate 0.2.0 adopted 2026-12-15 (pull request 6, 01a6cd0): `.mandate/` in place of `.standard/`
## Next
- Nothing planned; the project is complete. Future work opens a branch and a pull request whose description carries the plan.
## Blocked
- reported defect: `npm run lint` fails with 13 react-hooks errors in src/App.jsx; out of scope for the documentation migration; the owner decides whether to fix

## Direction in force
- Public portfolio repo, README under the portfolio standard.

## Owner items
- Decide whether to fix the 13 react-hooks lint errors in src/App.jsx (`npm run lint`); a code change, not part of a documentation pass.
- Add Mandate's permission rules to .claude/settings.json (Mandate's docs/permissions.md lists them)

## Measurements
| Slice | Builder tokens | Reviewer tokens | Fix rounds |
| --- | --- | --- | --- |
| 001-adopt-standard | ~73k + ~58k (2 attempts) | ~61k + ~63k (2 rounds) | 1 |
Owner minutes this week: 0. Last cold-start test: 2026-10-06, pass (not re-run in the 1.6.0 or 1.7.0 re-apply).
