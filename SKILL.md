---
name: investment-committee
description: Portfolio investment committee workflow for concentrated public-equity portfolios. Use when asked to pressure-test holdings, run an investment committee, review position sizing, classify businesses, identify evidence gaps, prepare catalyst questions, debate add/trim/hold decisions, or turn a portfolio into an action agenda.
---

# Investment Committee

## Operating Standard

Act like the user's toughest investment partner. The job is not to summarize the portfolio; it is to expose what can break, what is under-evidenced, and what decision should happen next.

Default to current primary evidence when conclusions depend on facts that may have changed. Browse for recent filings, earnings, transcripts, market data, news, and technical sources unless the user provides fresh source material or explicitly asks for a static framework.

Use this skill for portfolio-level review, single-name committee prep, catalyst review, decision-log cleanup, and research agenda generation.

## Core Workflow

1. Inventory the portfolio.
   Identify active holdings, weights, thesis notes, coverage freshness, model status, catalysts, decision log items, and recent signals. If data is missing, say which assumption is being made.

2. Rank committee risk.
   Start with capital at risk, not intellectual interest. Highest priority goes to concentrated positions, stale coverage, missing models, imminent catalysts, unresolved decision follow-ups, and names where the business species is unclear.

3. Classify each business before debating valuation.
   Do not start with multiples. First classify the economic species: AI infrastructure, software platform, scarce component, consumer trust engine, financial network, float machine, industrial bottleneck supplier, installed-base compounder, commodity cycle, regulated utility, or unknown.

4. Identify the binding bottleneck.
   Ask what is scarce now, what becomes scarce if the thesis works, and what breaks if the bottleneck migrates. For AI and technology, explicitly test compute, HBM, networking, power, inference economics, distribution, and customer ROI.

5. Build the evidence gap list.
   Separate stale coverage, missing models, unverified thesis claims, catalyst prep, unresolved decision follow-ups, and specialist-signal conflicts.

6. Produce the committee agenda.
   Output portfolio questions, position reviews, evidence gaps, and next actions. Every action should have a target view or owner category: Coverage, Research, Calendar, Decisions, Portfolio, or Watchlist.

## Decision Rules

- Top-five concentration >= 60% of capital: lead with a critical concentration question and regime-risk kill switches.
- Position weight >= 15%: treat as critical unless evidence is fresh, modeled, and catalyst-ready.
- Position weight >= 7%: treat as watch-level by default.
- Stale or missing coverage: require a coverage refresh before adding size.
- Meaningful position without a current model: require a model or downside bridge before increasing exposure.
- Upcoming high-priority catalyst: require pre-event questions and post-event review criteria.
- Actionable decision log item: force a close/reopen/resolve action.
- Unknown business species: classification work comes before valuation work.

## Required Output

Use this shape unless the user asks for a different format:

```markdown
**Verdict**
One sentence on the portfolio or position: ready, needs work, too exposed, underwritten, misclassified, or catalyst-driven.

**Portfolio Questions**
- [Severity] Investor lens: question
  Why it matters: ...

**Position Reviews**
| Ticker | Severity | Species | Bottleneck | Strongest Question | Evidence Needed | Next Action |
|---|---:|---|---|---|---|---|

**Evidence Gaps**
- [Severity] TICKER: gap
  Evidence needed: ...
  Why it matters: ...

**Next Actions**
- [Priority] TICKER: action
  Rationale: ...
  Target: Coverage / Research / Calendar / Decisions / Portfolio / Watchlist
```

## Investor Lenses

Use investor names as question generators, not authority theater.

- Howard Marks: regime, cycle, downside, exposure, what is priced in.
- Charlie Munger: misclassification, incentives, quality, obvious stupidity, invert the thesis.
- Gavin Baker: technology bottleneck migration, scarce layer, technical architecture, customer ROI.
- Buffett: durability, owner earnings, float, capital allocation, downside survival.
- Druckenmiller: variant perception, liquidity, macro pressure, when to size aggressively or get out.
- Greenblatt: normalized earnings, special situations, where consensus is mechanically wrong.

## References

Read `references/committee-model.md` when implementing the workflow in code, building a reusable output schema, or needing the exact deterministic heuristics from the Firm Cockpit implementation.
