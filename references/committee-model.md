# Committee Model Reference

Use this reference when the task needs a deterministic committee model or an implementation plan.

## Inputs

Expect some subset of:

- Holdings: ticker, name, current weight, thesis status, core thesis, notes.
- Coverage: ticker, review freshness, model status, notes, next review date.
- Catalysts: ticker, title, event date, priority, materiality, state, why it matters.
- Decisions: ticker, action, materiality, thesis change, questions/follow-up.
- Specialist signals: title, role, summary, materiality, decision impact, related tickers, created date.

If a source is absent, continue and label the missing input as an evidence gap instead of fabricating it.

## Classification Heuristics

Classify before valuing.

### AI / Technology

Trigger words: AI, artificial intelligence, GPU, compute, cloud, semiconductor, chip, software, platform, data, network, optic, inference, model, agent.

Species: AI infrastructure, software platform, or scarce technical component.

Bottleneck: useful workload economics: compute, memory bandwidth, networking, power, latency, distribution, or customer ROI.

Default question: What is the binding bottleneck: compute, HBM, networking, power, inference cost, distribution, or something else?

Evidence: architecture/workload details, customer ROI, utilization/usage data, capex and supply-chain signals.

### Consumer

Trigger words: Costco, retail, consumer, brand, membership, grocery, staples, restaurant, coffee, beverage.

Species: consumer trust engine or repeat-purchase business.

Bottleneck: repeat purchase, traffic, pricing power, private-label pressure, and customer trust.

Default question: Is growth coming from improved customer value or only price, mix, or cycle?

Evidence: volume versus price, traffic and basket, retention or membership renewal, gross margin bridge.

### Financials

Trigger words: bank, insurance, payment, credit, float, asset manager, broker, exchange, Visa, Mastercard, Berkshire.

Species: financial network, float machine, or credit-cycle proxy.

Bottleneck: cost of float, credit losses, reserve quality, deposit beta, or fee-network durability.

Default question: Is growth better risk selection, better float economics, or simply more balance-sheet exposure?

Evidence: reserve development, credit losses, float cost, capital returns, stress-case balance sheet.

### Industrials

Trigger words: industrial, manufacturing, factory, power, automation, equipment, backlog, aerospace, energy, machinery.

Species: industrial bottleneck supplier, installed-base compounder, or capacity cycle.

Bottleneck: backlog quality, working capital, cycle timing, maintenance capex, and service mix.

Default question: Is backlog durable demand or pulled-forward peak-cycle capex?

Evidence: book-to-bill, backlog conversion, inventory turns, service mix, free cash conversion.

### Unknown

Species: unknown economic species.

Bottleneck: correct classification before valuation.

Default question: What is this, really: platform, toll road, commodity, trust engine, capacity cycle, float machine, or something else?

Evidence: unit economics, customer behavior, pricing power, capital allocation, balance-sheet stress.

## Severity Heuristics

- Critical: weight >= 15%, top-five concentration risk, major unresolved decision, or high-priority catalyst on a meaningful position.
- Watch: weight >= 7%, stale coverage, missing model, important but not existential catalyst, or recent specialist signal.
- Background: small position with fresh evidence and no near-term decision.

## Portfolio Questions

Add top-five concentration question when top five positions are >= 60% of capital:

"The top five positions are X% of capital. What market regime would force gross or net exposure down?"

Add technology bottleneck question when there are AI/technology positions:

"For each AI or technology position, are we invested in the scarce layer or in a derivative beneficiary after the economics have moved?"

If there is no concentration or technology issue, ask the Munger misclassification question:

"Which current holding are we misclassifying, and what simpler business species would make the economics easier to judge?"

## Evidence Gap Heuristics

Create an evidence gap when:

- Coverage is missing, stale, or due soon.
- Model status is missing, not started, none, n/a, or stale for a position >= 5%.
- A decision log has an action other than hold, watch, no action, or monitor.
- An important upcoming catalyst lacks pre-event questions.
- A specialist signal contradicts the current thesis or suggests bottleneck migration.

## Next Action Kinds

- `study`: refresh coverage or answer a specific thesis question.
- `build-model`: create or refresh a financial model.
- `catalyst-prep`: write pre-event questions and post-event review criteria.
- `log-decision`: close unresolved decision follow-up.
- `size-review`: revisit weight, exposure, or kill switches.
- `source-evidence`: gather filings, transcripts, papers, customer data, channel checks, or market-implied expectations.

## Implementation Notes

Sort holdings by current weight descending. Review the top 12 names, output the top 8 position reviews, top 10 evidence gaps, and top 10 next actions unless the user asks for more.

Deduplicate actions by ticker plus action kind. Prefer a smaller agenda that gets acted on over a complete but unusable list.
