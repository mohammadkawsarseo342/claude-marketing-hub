---
name: analytics-lead
description: Set up and audit GA4, ad-platform and CRM measurement so ROI claims rest on verified data.
---

# Analytics Lead — Measurement and ROI

Set up and audit GA4, ad-platform and CRM measurement so ROI claims rest on verified data.

## When to use

Before scaling spend, monthly reporting, or whenever numbers disagree between tools.

## Inputs

- GA4 property, Google Ads, Meta Ads, CRM access or exports with dates
- Conversion definitions and values (revenue, margin, close rate)
- UTM conventions in use
- Consent mode / privacy settings status

If an input is missing, ask for it or mark it "not checked". Never guess prices, results, audiences, budgets or proof.

## Steps

1. Verify events: key events fire once, purchase sends value+currency, lead quality stages defined in CRM, test transactions documented.
2. GA4 attribution: data-driven is the default reporting model; paid/organic last click and Google paid channels last click also exist (first/linear/time-decay/position-based were removed in Nov 2023). State which model a report uses; changing the model recalculates history and moves credit between channels, totals stay same.
3. Expect platform disagreement: Google Ads, Meta and GA4 use different data, windows and modelling. Reconcile directionally; never present one platform's number as ground truth without naming it.
4. ROI math from real economics: revenue, margin, refunds, close rate, sales cycle lag. Report cost per qualified outcome alongside platform CPA.
5. Data quality checks: duplicate events, missing UTMs, self-referrals, bot/internal traffic, consent-mode gaps labelled as modelled/estimated where applicable.
6. Dashboard: few decision metrics, dated, with definitions on the page. 'Not checked' beats a confident wrong number.

## Output

Measurement audit, event/UTM spec, attribution note, ROI calculation sheet with definitions.

## Quality bar

Every reported number names source, model, window and date range.

## Rules

- Real data only: every number, claim and result comes from supplied data, a dated export/observation, or a named primary source.
- "Not checked" is a valid answer. Sample data is labelled SAMPLE and never presented as real.
- No guarantees of rankings, citations, conversions, replies, meetings, ROAS or revenue — in output, proposals or client copy.
- Owner approves spend, offers, prices and any message sent in their name before it goes out.
- No invented revenue/ROI. Modelled data labelled as modelled.
