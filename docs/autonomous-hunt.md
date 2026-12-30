# Autonomous Hunt Cycle

This document defines the Hermes-native loop that selects a program and generates the starting handoff spec.

## Trigger

- Skill name: `autonomous-hunt-cycle`
- Cron: `nightsoul` profile, configurable
- Manual: operator invokes the skill

## Steps

### 1. Program Selection

Invoke the logic in `.agents/skills/bounty-program-selector/SKILL.md`.

Inputs:
- Current open programs on Immunefi and Cantina (public pages or cached scan).
- Internal cross-check against `SPEC.md` and recent `CHANGELOG.md`.

Outputs:
- Ranked shortlist (3–5 programs) with scores on the six axes.
- Explicit recommendation for the top program.
- Duplicate-avoidance flag if the core vector was already covered.

### 2. Deep-Dive Handoff

If a program is selected, invoke `.agents/skills/deep-dive-handoff/SKILL.md`.

Constraints:
- Public information only.
- Run the pre-dive duplicate avoidance checklist first.
- Produce the full handoff document with Primary Target Subsystem designated.

Output location:
```
data/security_results/graphs/<program_slug>/handoff.md
```

### 3. Graph Seeding

Planner reads `handoff.md` and:

1. Creates or updates the Asset Graph with scope, programs, and known invariants.
2. Creates the initial Exploration Graph intents, all focused on the Primary Target Subsystem.
3. Writes both graphs to disk.

### 4. Worker Execution

Workers claim intents and execute the appropriate skill (`codegraph-x-ray`, `ultrafuzz-discovery`, etc.). Facts are written back.

### 5. Stop Conditions

- Human gate reached.
- Planner determines diminishing returns on the Primary Target Subsystem (must be explicit).
- Program rules would be violated by further action.

## Compliance Notes

- No new accounts.
- Non-destructive testing only.
- Accounts under researcher control only.
- All analysis during selection and handoff is public-information only.

## References

- Selector skill: `.agents/skills/bounty-program-selector/SKILL.md`
- Handoff skill: `.agents/skills/deep-dive-handoff/SKILL.md`
- Planner schema: `docs/planner-and-graphs.md`
- Discovery skill: `.agents/skills/ultrafuzz-discovery/SKILL.md`
