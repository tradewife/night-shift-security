---
name: autonomous-hunt-cycle
description: Hermes skill that selects the highest-EV open Cantina or Immunefi program, generates a compliant deep-dive handoff, and seeds the planner dual-graph. Trigger on autonomous hunt, select and handoff, start new bounty cycle.
---

# Autonomous Hunt Cycle

Run the full selection + handoff + graph seeding sequence.

## Procedure

1. **Select**  
   Execute the decision procedure in `bounty-program-selector`.  
   Cross-check against current `SPEC.md` and the last 6 entries in `CHANGELOG.md`.  
   Output a ranked shortlist and a single recommended program (or an explicit "no high-EV program" recommendation).

2. **Handoff**  
   If a program is recommended, execute `deep-dive-handoff` against it.  
   Public information only.  
   Write the handoff to `data/security_results/graphs/<slug>/handoff.md`.

3. **Seed Graphs**  
   Create or update:
   - `data/security_results/graphs/<slug>/asset.json`
   - `data/security_results/graphs/<slug>/exploration.json`  
   Initial intents must target the Primary Target Subsystem named in the handoff.

4. **Report**  
   Emit a short summary: selected program, Primary Target Subsystem, number of initial intents, and path to the handoff.

## Constraints

- Do not generate active testing procedures.
- Do not bypass the human gate.
- If the top program fails the duplicate-avoidance check, move to the next or stop.

## Links

- Selector: `.agents/skills/bounty-program-selector/SKILL.md`
- Handoff: `.agents/skills/deep-dive-handoff/SKILL.md`
- Graph schema: `docs/planner-and-graphs.md`
