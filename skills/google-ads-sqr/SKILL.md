---
name: google-ads-sqr
description: Search-term review for Google Ads. Classify terms by intent, find wasted spend, recommend and apply negative keywords, and surface converting search terms worth adding as keywords. Use for "SQR", "search query report", "review search terms", "find wasted spend", "negative keyword audit", or "clean up search terms".
metadata:
  provider: AdPlug
---

# Google Ads search-term review (SQR)

The most direct optimisation loop: classify search terms, cut waste with negatives, and
promote winners. Connection check first (`adplug_get_status`).

## Windows and filters

- 30 days for negatives classification (the only window used to negate).
- 90 days for opportunities (a term needs 8+ conversions to qualify).
- 180 days to validate a trend before acting.
- Pull with `google_ads_search_terms`. Ignore terms with zero clicks. Skip terms
  already excluded (check `google_ads_shared_set_criteria` plus campaign and ad-group
  negatives first, so you never duplicate).

## Two-pass classification (both required)

1. **Rule-based signals** catch the obvious 60 to 70 percent.
2. **ICP and campaign-intent validation** on the rest: does the term match the ideal
   customer and the campaign's intent.

Buckets: brand, competitor, high intent, medium intent, low intent, negative.

Negative signal lexicon:
- Jobs: job, career, salary, hiring, vacancy.
- Free / DIY: free, diy, homemade, open source, template, download.
- Platforms: reddit, quora, youtube, forum, wiki, pinterest.
- Login: login, sign in, password, dashboard.
- Education: course, degree, university, student.
- Complaints: scam, complaint, refund, rip off (treat as review, not auto-negate).

High-intent signals: buy, purchase, order, price, quote, near me, best, top, vs,
compare, review, shop, stockist. Classify on true intent only, not on modifiers like a
country, gender, or size.

## What to action

- **Wasted spend**: zero conversions and cost greater than 2x the account average CPA.
- **Cannibalization**: a term showing in two or more campaigns. Negate it in the weaker
  one (worse CPA or wrong intent). Handle Brand vs Generic and PMax vs Search explicitly.
- **Opportunities**: 8+ conversions in 90 days, not already a keyword, ICP-validated
  (drop accidental or wrong-product conversions). For low-volume accounts, list the top
  3 to 5 converting terms as "monitor".

## Match types and applying

Default to Phrase. Use Exact when the exact wording is the problem but the roots are
relevant, or when a phrase negative would over-block a useful long tail.

Apply with `google_ads_preview_add_negatives`, get an explicit yes, then
`google_ads_execute_add_negatives` (campaign level or a shared list). Every negative
carries a one-line reason. Never negate a brand term, and never negate a term with more
than 3 conversions without an explicit reason.
