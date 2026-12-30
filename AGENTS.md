> **Note:** Autonomous hunt documents live in `nss-autonomous/`. Read `nss-autonomous/AGENTS.md` and `nss-autonomous/docs/` first. See `PACKAGE_NOTE.md`.

# AGENTS.md — Night Shift Security

**For Hermes agents and coding agents working in this repository.**

## Goal

Run an autonomous, high-signal hunt loop:

1. Select the highest-EV open program on Immunefi or Cantina.
2. Generate a compliant deep-dive handoff spec.
3. Execute discovery under a planner + dual-graph control surface.
4. Stop at the human gate.

## Planner Rules (ARTEX-inspired)

The planner maintains two graphs:

### Asset Graph
Persistent knowledge about the target.
- Contracts / programs / accounts
- Known invariants
- Scope boundaries
- Prior public findings

### Exploration Graph
Active work.
- Intents (discrete units of work)
- Facts written back by workers
- Open hypotheses
- Coverage status of Primary Target Subsystem

**Anchors** link intents and facts to specific assets.

### Intent Lifecycle

```
Planner creates intent
    → Worker claims intent
    → Worker executes (skill + tools)
    → Worker writes structured fact back to both graphs
    → Planner observes graph change and may create new intents
```

Workers never free-run. They claim one intent, execute it, and write a fact.

## Mandatory Skills

| Phase | Skill | Path |
|-------|-------|------|
| Program selection | `bounty-program-selector` | `.agents/skills/bounty-program-selector/SKILL.md` |
| Handoff generation | `deep-dive-handoff` | `.agents/skills/deep-dive-handoff/SKILL.md` |
| Code intelligence | `codegraph-x-ray` | `.agents/skills/codegraph-x-ray/SKILL.md` |
| Discovery | `ultrafuzz-discovery` | `.agents/skills/ultrafuzz-discovery/SKILL.md` |
| Submission packaging | `submission-reporting` | `.agents/skills/submission-reporting/SKILL.md` |

## Autonomous Hunt Cycle

Trigger: `autonomous-hunt-cycle` (or cron under `nightsoul`).

1. Run program selector. Output ranked shortlist with scores and rationale.
2. Select top program that passes duplicate-avoidance check against `SPEC.md` and recent `CHANGELOG.md`.
3. Invoke `deep-dive-handoff` on the selected program. Produce handoff document.
4. Planner reads handoff and creates initial Exploration Graph intents focused on the Primary Target Subsystem.
5. Workers claim and execute intents using existing skills.
6. All outputs remain inside program rules. Human gate before any external action.

## Hard Rules

- Public information only during selection and handoff.
- Primary Target Subsystem first (Hard-First).
- Honest-zero is not an exit condition on the Primary Target Subsystem.
- Never bypass human gate.
- LLM output is `trusted=false` until validated by deterministic gates.

## Graph Persistence

Store graphs under:
- `data/security_results/graphs/<program_slug>/asset.json`
- `data/security_results/graphs/<program_slug>/exploration.json`

See [docs/planner-and-graphs.md](docs/planner-and-graphs.md) for schema.

## Session Start

1. `git pull`
2. Read latest handoff if one exists
3. Read Exploration Graph for active program
4. Claim next unclaimed intent or ask planner for new ones

## References

- Deep-dive handoff skill: https://github.com/tradewife/night-shift-security/tree/main/.agents/skills
- Bounty program selector skill: same location
- Ultrafuzz discovery: same location
