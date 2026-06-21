---
name: google-ads-audit
description: Run a full Google Ads account audit and produce a prioritized health report. Use when the user asks to audit an account, do an account review, a monthly or quarterly report, a health check, or "what is wrong with my Google Ads".
metadata:
  provider: AdPlug
---

# Google Ads account audit

Pull the account's data with the read tools, compute the headline numbers, and write a
structured report ending in prioritized fixes. Connection check first
(`adplug_get_status`), then `google_ads_list_accounts`.

## Data to pull

- Campaign health: `google_ads_campaign_performance`.
- Daily trend: `google_ads_daily_trends`.
- Conversions by action: `google_ads_conversion_performance`.
- Search terms: `google_ads_search_terms` (sorted by cost), including terms with spend
  and zero conversions, and converting terms that are not yet keywords.
- Keywords by cost, asset (RSA headline / description) performance, geographic split,
  and Quality Score: `google_ads_query` with raw GAQL. Use `google_ads_gaql_doc` and
  `google_ads_reporting_view_doc` for field names.
- Existing negatives: `google_ads_shared_set_criteria` plus campaign and ad-group
  negative lists via GAQL.

## Numbers to compute

- Total spend, conversions, conversion value, and ROAS.
- Top and bottom performers by spend and by ROAS.
- Zero-conversion spend (dollar amount and percent of total).
- Concentration: share of conversions from the top 10 keywords.
- Mobile vs desktop ROAS (mobile underperformance is a common finding).
- Negative-keyword coverage and Quality Score distribution.
- Asset labels: headlines and descriptions marked LOW or BEST.

## Alert thresholds

- Critical: ROAS < 1.0, zero conversions with spend > $100, conversions down 50%+.
- Warning: ROAS < 2.0, spend up 100%+ vs prior, CPA up 50%+ vs prior.

## Report structure

Executive summary, then Campaign performance, Keyword analysis, Search-term insights,
Asset performance, Geographic, Trends, and finally **Prioritized recommendations**
(ordered by spend impact). Each recommendation is concrete: the change, the evidence,
and the expected effect.

Output is markdown. Charts, PDF, and email delivery are out of scope for this skill.
Apply any agreed fixes through the preview then execute protocol (see
`google-ads-optimise`).
