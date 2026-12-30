# Planner and Dual-Graph Control Surface

This document defines the control surface borrowed from ARTEX and adapted for Night Shift Security.

## Purpose

Replace free-form agent chat with a planner that decomposes work into intents and maintains two linked graphs. Workers claim intents and write structured facts back. This makes the system less of a brain-dump and more of a persistent, inspectable loop.

## Asset Graph

Persistent facts about the target that survive across sessions.

```json
{
  "program_slug": "example",
  "assets": [
    {
      "id": "prog_main",
      "type": "program",
      "address": "...",
      "name": "Main Program",
      "invariants": ["..."],
      "scope_notes": "..."
    }
  ]
}
```

## Exploration Graph

Active intents and facts from the current hunt.

```json
{
  "program_slug": "example",
  "intents": [
    {
      "id": "int_001",
      "status": "open|claimed|done|blocked",
      "goal": "Generate property table for Primary Target Subsystem",
      "skill": "ultrafuzz-discovery",
      "anchor_asset_id": "prog_main",
      "created_by": "planner",
      "claimed_by": null,
      "facts": []
    }
  ],
  "facts": [
    {
      "intent_id": "int_001",
      "type": "property_table",
      "content_ref": "path/to/properties.md",
      "timestamp": "..."
    }
  ]
}
```

## Planner Responsibilities

- Read the latest deep-dive handoff.
- Create the initial set of intents focused on the Primary Target Subsystem.
- Observe fact writes and decide whether to create follow-up intents.
- Enforce budgets and human gates.
- Never create intents that violate program rules.

## Worker Responsibilities

- Claim one open intent.
- Execute the named skill against the anchored asset.
- Write a structured fact back.
- Release the intent (done or blocked with reason).

## Integration Points

- Selection output from `bounty-program-selector` becomes the seed for the Asset Graph.
- Handoff output from `deep-dive-handoff` becomes the seed for the initial Exploration Graph intents.
- Property tables and strategy files produced by `ultrafuzz-discovery` are stored as facts with anchors.

## Storage

```
data/security_results/graphs/<program_slug>/
  asset.json
  exploration.json
  handoff.md          # output of deep-dive-handoff
  properties/         # property tables
  strategies/         # strategy files
```

## Human Gate

Any intent whose fact would constitute a submission must be marked `blocked` pending human review. The planner does not auto-promote to submission.
