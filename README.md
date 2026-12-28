# Claude Marketing Hub — Your Full AI Marketing Team

Better Data. Better Skills. Better Growth.

One free Claude workspace with 16 skills covering the full marketing team: AI SEO, copywriting, ads, CRO, compliant cold outbound, social, lead funnels, analytics, experimentation and reporting — plus a `data/` folder holding your business's real facts.

**Honesty first, including about the image that promotes this pack:** "Your Full AI Marketing Team" describes coverage, not outcomes. This pack explicitly refuses to guarantee rankings, AI citations, conversions, reply rates, meetings, ROAS or revenue. Platforms, competitors, budgets and buyers decide outcomes. Anyone guaranteeing them is guessing with your money.

The honesty rule runs through every skill: **Claude never invents the data.** No invented prices, reviews, results, audiences or statistics. Untested means "not checked". Sample data is labelled SAMPLE.

Current-practice notes baked in: Google AI Overviews/AI Mode need indexed, snippet-eligible pages — no llms.txt or special AI markup; E-E-A-T is not a ranking factor and trust matters most; Google recommends at least 2 Good/Excellent RSAs per ad group and Ad Strength is feedback, not a promise; Meta Advantage+ makes creative diversity the main lever; GA4 attribution defaults to data-driven (older first/linear/time-decay/position models were removed in Nov 2023); cold email must pass CAN-SPAM (US) and GDPR/PECR (UK/EU) checks before sending; A/B tests are pre-registered with sample size, no peeking-and-stopping.

## The 16 skills

| # | Skill | Role |
|---|---|---|
| 1 | `marketing-team-master` | Marketing Team Master |
| 2 | `ai-seo` | AI SEO |
| 3 | `copywriting` | Copywriting |
| 4 | `landing-page-copy` | Landing Page Copy |
| 5 | `ads-optimizer` | Ads Optimizer |
| 6 | `google-ads-copy` | Google Ads Copy |
| 7 | `meta-ads-copy` | Meta Ads Copy |
| 8 | `cro-analyst` | CRO Analyst |
| 9 | `landing-page-cro` | Landing Page CRO |
| 10 | `cold-outbound` | Cold Outbound |
| 11 | `email-sequence-builder` | Email Sequence Builder |
| 12 | `lead-magnet-funnel` | Lead Magnet Funnel |
| 13 | `social-content-marketing` | Social Content Marketing |
| 14 | `analytics-lead` | Analytics Lead |
| 15 | `growth-experimentation` | Growth Experimentation |
| 16 | `marketing-reporting` | Marketing Reporting |

## Architecture

```
claude-marketing-hub/
  .claude/skills/
    marketing-team-master/SKILL.md
    ai-seo/SKILL.md
    copywriting/SKILL.md
    landing-page-copy/SKILL.md
    ads-optimizer/SKILL.md
    google-ads-copy/SKILL.md
    meta-ads-copy/SKILL.md
    cro-analyst/SKILL.md
    landing-page-cro/SKILL.md
    cold-outbound/SKILL.md
    email-sequence-builder/SKILL.md
    lead-magnet-funnel/SKILL.md
    social-content-marketing/SKILL.md
    analytics-lead/SKILL.md
    growth-experimentation/SKILL.md
    marketing-reporting/SKILL.md
  data/
    business.json            your real facts (fill first)
    business-example.json    labelled SAMPLE
    marketing-templates/     channel plan, offer brief
    copy-templates/          claims register, landing page outline
    ads-templates/           campaign economics, ad copy sheet
    outbound-templates/      compliance checklist, sequence tracker
    analytics-templates/     measurement spec, experiment brief, monthly report
  examples/claude-marketing-hub-example.md   labelled SAMPLE walkthrough
  WORKFLOW.md                30-day plan
  GLOSSARY.md
  README.md
  LICENSE                    MIT
```

## How to use

### 1. Clone or copy the pack into a project
Copy the folder into your project so `.claude/skills/` sits at the project root. With Claude Code the skills load directly; keep `data/` beside them. One copy per business/client.

### 2. Or use it as a Claude.ai Project
Upload the SKILL.md files you need plus filled `data/` sheets as project knowledge, and paste the relevant skill at the start of a chat. Attach exports yourself; save updated sheets back to your copy.

### 3. Fill the data first — with real facts
Fill `data/business.json` (see labelled SAMPLE for shape): offer, price, terms, audience, proof with permission, budgets, tracking status. Empty means ask, never invent.

### 4. Start with marketing-team-master
It audits data completeness, checks tracking before spend, and routes work to specialist skills in dependency order. Then follow `WORKFLOW.md`.

## Rules

1. **Real data only.** Every number/claim from supplied data, dated exports, or named primary sources.
2. **"Not checked" is valid.** Never fill gaps with plausible values.
3. **No guarantees.** No rankings, citations, conversions, replies, ROAS or revenue promises — ever, including client copy.
4. **Tracking before scaling.** No verified conversions, no scaled spend.
5. **Compliance before outbound.** Lawful basis, identification, postal address, working opt-out, suppression — or do not send. General information, not legal advice.
6. **No dark patterns or fake proof.** No fake urgency/reviews/results, hidden terms, pre-ticked consent, fake engagement.
7. **Pre-register tests.** Sample size and decision rule before launch; no peeking-and-stopping.
8. **Name your numbers.** Source, attribution model, window and dates on every reported figure.
9. **Owner approves** spend, offers, prices and anything sent in their name.

## FAQ

### Will this rank me / get me cited by AI search?
No pack can promise that. ai-seo fixes eligibility (indexed, snippet-eligible), builds genuinely helpful, trustworthy content, and measures with dated Search Console data and manual prompt tests.

### Will ads or outbound guarantee ROI or replies?
No. ads skills work from real unit economics and verified tracking with pre-agreed kill/scale rules. Outbound skills enforce compliance and relevance first; reply rates are measured with denominators, never promised.

### Is cold email legal?
It depends on country and recipient type. US CAN-SPAM allows commercial email without prior consent if form rules are followed. UK/EU add GDPR + PECR/ePrivacy layers, stricter for individuals/sole traders. The compliance checklist walks through it; get legal advice for your situation.

### Do I need Claude Code?
No. Skills are plain Markdown: Claude.ai Project or paste into any Claude chat with your data. You cannot skip the data either way.

### Can I use this for clients?
Yes, MIT-licensed including commercially. One `data/` copy per client, owner approval for spend/offers, same honesty rules in proposals and reports.

### How long until results?
Tracking and message fixes can help immediately; SEO/AI visibility and review/proof building compound over weeks to months; ad learning depends on conversion volume. Anyone giving a guaranteed date is guessing.

## Licence

MIT — see `LICENSE`. © 2026 Mohammad Kawsar.
