# Mailchimp Automations Migration Briefing

Executive briefing on the **Classic Automations → Customer Journey Builder (CJB)** migration, with an unexpected pivot to a CJB-adoption GTM motion targeting customers who don't use automation at all.

**Live briefing:** https://deepakp1308.github.io/mailchimp-automations-migration-analysis/

**Companion brief:** [NEA → NUNI Editor Migration](https://deepakp1308.github.io/mailchimp-email-editor-analysis/)

## Headline numbers

| Metric | Value |
|---|---|
| Paid CJB adoption | **95.0%** (229,612 of 241,883 paid automation users) |
| Paid Classic-current | 12,271 users / $31.3M ARR |
| HVC paid Classic-current | 2,550 users / $21.2M ARR |
| HVC paid reverter rate (tried both) | **28.6%** (3× higher than editor migration) |
| Paid no-automation users (untapped) | 695,109 / **$730M ARR** opportunity |
| HVC paid no-automation slice | 41,168 / **$271M ARR** opportunity |

## What this brief recommends

A 3-phase plan that pivots from migration completion to CJB-adoption growth:

1. **Phase 1 (months 0-3)** — Default-flip Classic-only Paid&lt;$299 + Free. ~$10M ARR migrated.
2. **Phase 2 (months 3-9)** — Concierge migration of 2,550 HVC stayers + reverters. $21M ARR preserved.
3. **Phase 3 (months 9-18)** — Pivot to CJB-adoption GTM motion targeting 41K HVC non-users. **$27-54M ARR uplift potential**.

The Phase 3 pivot is the headline: even at 10% conversion, the GTM motion delivers **$27M ARR — bigger than the entire residual Classic-current cohort**.

## Data sources

- `mc-business-intelligence.bi_marketing.lcm_marketing_account_base` (pipeline 2026-05-11)
- `mc-business-intelligence.bi_activities.users_activities` (24mo of automation events)
- `mc-automation-voc/analysis.json` — 18-month VOC analysis (104 negative VOCs, $177K MRR exposure)

## File layout

- `index.html` — single-file standalone briefing. No build, no JS dependencies. Auto light/dark mode.
- `README.md` — this file.

## How to read this brief

The briefing has a sticky tab control at the top:
- **Paid only (default)** — recommended for revenue decisions
- **Free + Paid** — full installed base view

All numbers reconcile across queries (see Appendix B for data quality cross-checks). All revenue figures are annualized as ARR (MRR × 12).
