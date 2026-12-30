# Night Shift Security — Autonomous Hunt System

**Hermes-native autonomous bounty selection + handoff + discovery loop.**

Night Shift Security selects high-yield Cantina and Immunefi programs, generates a compliant deep-dive handoff, and runs persistent property-driven discovery under a planner + dual-graph control surface.

All external actions remain inside published program rules. Human gate before any submission.

## Status

| Item | Value |
|------|-------|
| Architecture | Planner + Dual Graph (ARTEX-inspired) + existing NSS skills |
| Primary runtime | Hermes (`nightsoul` profile) |
| Selection | `bounty-program-selector` logic, autonomous |
| Handoff | `deep-dive-handoff` skill, public-info only |
| Discovery | `ultrafuzz-discovery` + `codegraph-x-ray` + Crucible (Solana) |
| Human gate | Required before any external post |

## Core Loop

```
Program Selector (scoring)
        ↓
Top program → Deep-Dive Handoff Spec
        ↓
Planner creates Exploration Graph intents
        ↓
Workers claim intents → write facts to Asset + Exploration graphs
        ↓
Property fan-in → Strategy fan-out → pass@k → adjudication
        ↓
Human gate (submit_now only)
```

## Quick Start (Hermes)

```bash
# Install / update profile
./hermes/install-profile.sh
./hermes/install-nightsoul-overlay.sh

# Run autonomous hunt cycle
hermes --profile nightsoul
# Then invoke skill: autonomous-hunt-cycle
```

## Key Documents

- [AGENTS.md](AGENTS.md) — Agent onboarding, planner rules, graph schema
- [SPEC.md](SPEC.md) — Full system specification
- [docs/planner-and-graphs.md](docs/planner-and-graphs.md) — Dual-graph control surface
- [docs/autonomous-hunt.md](docs/autonomous-hunt.md) — Selection + handoff automation
- [.agents/skills/deep-dive-handoff/SKILL.md](.agents/skills/deep-dive-handoff/SKILL.md)
- [.agents/skills/bounty-program-selector/SKILL.md](.agents/skills/bounty-program-selector/SKILL.md)
- [.agents/skills/ultrafuzz-discovery/SKILL.md](.agents/skills/ultrafuzz-discovery/SKILL.md)

## Compliance

- Public information only during selection and handoff.
- Non-destructive testing.
- Accounts under researcher control only.
- No new accounts where prohibited.
- Human approval required before any submission.

## License

See repository license. Skills and orchestration docs are for internal Hermes operation.
