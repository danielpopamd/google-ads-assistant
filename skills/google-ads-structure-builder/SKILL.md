---
name: google-ads-structure-builder
description: Build a new Google Ads Search campaign structure from scratch: keyword research, campaign and ad-group architecture, match types, and negatives. Use for "build campaign structure", "new search campaigns", "campaign from scratch", or "keyword and campaign plan".
metadata:
  provider: AdPlug
---

# Google Ads structure builder

Turn a brief into a clean Search structure, then build it live. Connection check first
(`adplug_get_status`).

## Keyword research order

Use `google_ads_keyword_ideas`. Confirmed monthly search volume is the source of truth;
every kept keyword needs volume greater than 0.

1. **Expand** aggressively from seeds and themes.
2. **Refine** ruthlessly before any volume call: exact dedup, near-duplicate merge
   (singular and plural, keep the higher-volume form), ICP industry and role alignment
   (drop job seekers, students, hobbyists), intent alignment (drop informational from
   bottom-funnel), and known-negative removal. Tag every removed keyword with its reason.
3. **Volume-gate** only the clean list. Minimum 10 per month (5 for niche B2B with
   strong commercial intent).

## Campaign and ad-group rules

- Campaign types: Brand, Competitor, Generic. Use Exact and Phrase match only, never
  broad.
- Split Generic by vertical only when a vertical has 500+ combined monthly searches,
  otherwise merge it with the closest vertical.
- Naming: `Search_[Geo]_[Brand or Generic or Competitor]_[Vertical]`. Ad groups
  `[Campaign]_[Theme 2-3 words]_[TOFU or MOFU or BOFU]`.
- Ad groups hold 5 to 15 keywords (20 max with reason). Group by shared theme and shared
  intent, and split when meaning diverges.
- Match-type assignment: Phrase for seed and head terms, Exact for high-volume specific
  terms and niche long tail that has its own volume.

## Negatives, three layers

- Account-level universal list (jobs, free, diy).
- Campaign-level cross-campaign (for example brand terms as negatives in Generic).
- Ad-group-level for theme separation.

## Build it

Present the plan and get a checkpoint approval. Then create campaigns, ad groups,
keywords, and negatives with `google_ads_preview_mutation`, an explicit yes, and
`google_ads_execute_mutation`, one confirmation per change. Generate ads for each new ad
group with the `google-ads-ad-copy` skill.
