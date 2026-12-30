# Import NightSoul into Hermes

This folder is a clean, importable Hermes profile for the autonomous hunt loop.

## Files

- `SOUL.md` — agent identity, mission, hard rules, and pointers to the `nss-autonomous/` package
- `config.yaml` — model, toolsets, timeouts, workspace path

## How to import

### Option A: Hermes profile import (if your Hermes version supports it)

```bash
hermes profile import nightsoul-import/ --name nightsoul
```

### Option B: Manual placement

```bash
mkdir -p ~/.hermes/profiles/nightsoul
cp SOUL.md ~/.hermes/profiles/nightsoul/
cp config.yaml ~/.hermes/profiles/nightsoul/
```

Then start with:

```bash
hermes --profile nightsoul
```

## First message to send

```
The autonomous hunt package lives in nss-autonomous/ inside this repo.
Read nss-autonomous/AGENTS.md, nss-autonomous/docs/autonomous-hunt.md,
and nss-autonomous/docs/planner-and-graphs.md.

Then run the autonomous-hunt-cycle skill.
```

## Notes

- Update the `workspace` path in `config.yaml` if your clone is not at `/home/kt/projects/rtp/night-shift-security`.
- The agent is instructed to treat `nss-autonomous/` as the canonical source for the planner + dual-graph system.
- All selection and handoff work remains public-information only. Human gate is mandatory.
