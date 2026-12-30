# Cleanup Guidance for night-shift-security

The repository has accumulated many historical artifacts. For the autonomous Hermes loop, the following can be treated as archival or retired.

## Keep Active

- `.agents/skills/` — all current skills (especially selector, deep-dive-handoff, ultrafuzz-discovery, codegraph-x-ray, submission-reporting)
- `hermes/` — profile, SOUL, cron recipes
- `src/night_shift_security/` — core pipeline
- `SPEC.md`, `CHANGELOG.md` (historical record)
- `docs/` (new planner and autonomous-hunt docs)

## Archive or Ignore for New Work

- Most of `data/security_results/lab_notebook/` and `reflection/` from 2026-06 — keep as historical record but do not load by default.
- Old v4.2 / early v6 HIPIF chain scripts that are superseded by the planner loop.
- One-off probe scripts under `hermes/scripts/v6_*` once their findings are recorded in graphs.
- Large third-party clones under `sources/*/repo` — keep only what is needed for the active program.

## Recommended Immediate Actions

1. Add the new documents from this package:
   - `README.md` (replace)
   - `AGENTS.md` (replace or heavily revise)
   - `docs/planner-and-graphs.md`
   - `docs/autonomous-hunt.md`
   - `.agents/skills/autonomous-hunt-cycle/SKILL.md`

2. Update the `nightsoul` cron to call `autonomous-hunt-cycle` instead of (or before) the old HIPIF chain when starting a new program.

3. Point Hermes agents at `AGENTS.md` and the graph directory as the primary state.

4. Leave historical SPEC and CHANGELOG entries intact for provenance.

## Principle

The planner + dual-graph becomes the living state. Historical lab notebooks and old chain scripts become reference only.
