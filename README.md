# Investment Committee Skill

A Codex skill for running a demanding portfolio investment committee.

It pressure-tests concentrated public-equity portfolios by ranking capital at risk, classifying each business before valuation, identifying bottleneck migration, surfacing evidence gaps, and turning the review into a concrete action agenda.

## Use

Copy this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R investment-committee ~/.codex/skills/
```

Then invoke:

```text
Use $investment-committee to pressure-test my portfolio and produce the next investment committee agenda.
```

## Contents

- `SKILL.md` - core workflow and trigger description.
- `references/committee-model.md` - deterministic heuristics from the Firm Cockpit implementation.
- `agents/openai.yaml` - UI metadata for Codex skill lists.

## Output

The skill produces:

- portfolio-level committee questions
- position reviews
- business-species classification
- bottleneck maps
- evidence gaps
- catalyst prep
- next actions mapped to Coverage, Research, Calendar, Decisions, Portfolio, or Watchlist
