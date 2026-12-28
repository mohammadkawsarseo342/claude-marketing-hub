---
name: growth-experimentation
description: Design valid experiments: hypothesis, primary metric, sample size, duration, guardrails, decision rule — before launch.
---

# Growth Experimentation — A/B Testing

Design valid experiments: hypothesis, primary metric, sample size, duration, guardrails, decision rule — before launch.

## When to use

When traffic/volume can support a test, or to decide honestly that it cannot.

## Inputs

- Baseline conversion rate and daily eligible traffic (real, dated)
- Minimum detectable effect worth shipping
- Primary metric and guardrail metrics
- Test tool and randomisation method

If an input is missing, ask for it or mark it "not checked". Never guess prices, results, audiences, budgets or proof.

## Steps

1. Pre-register: hypothesis, primary metric, MDE, significance level (commonly 95%) and power (commonly 80%), required sample per variant, minimum duration covering full weekly cycles.
2. If required sample exceeds feasible traffic/time, do not run an underpowered test and call it learning: ship obvious fixes, test bigger changes, or use qualitative evidence labelled as such.
3. No peeking-and-stopping: checking daily and stopping at first significance inflates false positives. Pre-commit sample/duration or use proper sequential methods.
4. Check sample-ratio mismatch; a broken split invalidates the test. Segment by device/source as pre-planned analysis, not post-hoc fishing.
5. Decision rule written before launch: ship / iterate / kill thresholds including guardrails (revenue per visitor, refund rate, lead quality).
6. Report result with n per variant, rates, effect size, confidence interval/p-value, dates — including null results.

## Output

Experiment brief with sample-size calculation, duration, guardrails, decision rule; results report template.

## Quality bar

Test could have detected the effect it claims to have found or ruled out.

## Rules

- Real data only: every number, claim and result comes from supplied data, a dated export/observation, or a named primary source.
- "Not checked" is a valid answer. Sample data is labelled SAMPLE and never presented as real.
- No guarantees of rankings, citations, conversions, replies, meetings, ROAS or revenue — in output, proposals or client copy.
- Owner approves spend, offers, prices and any message sent in their name before it goes out.
- No promised lifts. A 'winner' without sample size is not a result.
