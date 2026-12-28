---
name: cro-analyst
description: Diagnose why visitors do not convert using funnel data and qualitative evidence, then prioritise fixes by expected value and effort.
---

# CRO Analyst — Conversion Diagnosis

Diagnose why visitors do not convert using funnel data and qualitative evidence, then prioritise fixes by expected value and effort.

## When to use

When traffic exists but conversion is weak or unknown.

## Inputs

- GA4/funnel data with dates and definitions
- Landing/checkout URLs and current conversion rate baseline
- Heatmap/session or user-feedback evidence if available, else 'not checked'
- Traffic sources split (paid/organic/social/email)

If an input is missing, ask for it or mark it "not checked". Never guess prices, results, audiences, budgets or proof.

## Steps

1. Define the conversion precisely (purchase, qualified lead, booking) and verify it is tracked once, correctly.
2. Build the funnel with real counts per step and date range; find the largest absolute drop, not just the worst percentage.
3. Segment by device and source before concluding; aggregate rates hide opposite segment behaviour.
4. Form hypotheses tied to evidence: message match, friction, trust, price clarity, form length, speed, error states.
5. Prioritise by reach x expected impact x confidence, divided by effort — and state confidence honestly where data is thin.
6. Hand testable hypotheses to growth-experimentation; hand obvious bugs/fixes straight to implementation with a before/after measurement note.

## Output

Funnel diagnosis, prioritised hypothesis backlog with evidence and confidence labels.

## Quality bar

Every recommendation cites a number, a recording, or is labelled a hypothesis to test.

## Rules

- Real data only: every number, claim and result comes from supplied data, a dated export/observation, or a named primary source.
- "Not checked" is a valid answer. Sample data is labelled SAMPLE and never presented as real.
- No guarantees of rankings, citations, conversions, replies, meetings, ROAS or revenue — in output, proposals or client copy.
- Owner approves spend, offers, prices and any message sent in their name before it goes out.
- No promised conversion lift. Never report a lift without sample size and date window.
