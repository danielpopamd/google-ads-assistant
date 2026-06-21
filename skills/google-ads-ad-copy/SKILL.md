---
name: google-ads-ad-copy
description: Generate Google Ads responsive search ads (RSAs) and extensions (sitelinks, callouts, structured snippets), then apply them. Use for "write RSAs", "generate ad copy", "create headlines", "new ads", "sitelinks", or "callouts".
metadata:
  provider: AdPlug
---

# Google Ads ad copy (RSAs and extensions)

Write ad copy that respects the character limits and the account's landing pages, then
apply it through preview then execute. Connection check first (`adplug_get_status`).

## RSA spec

- Two RSAs per ad group: A is keyword-led (core value prop, trust or proof, CTA);
  B is an alternate angle (pain point, speed, simplicity, outcome, or risk reversal).
- 15 headlines, 4 descriptions, 2 paths per RSA.
- Headline 1 is keyword insertion `{KeyWord:Default Headline}` and is pinned to
  position 1. The default text must read as a grammatical standalone.
- Headline mix, 2 to 3 of each: branded, benefit, feature, CTA, keyword-rich.
- The exact keyword appears in at least one headline and at least one description.

## Character limits

- Headline 30, Description 90, Path 15.
- Sitelink text 25, Sitelink description 35, Callout 25.
- Only the default text in `{KeyWord:Default}` counts toward the limit. Use insertion
  in at most 3 to 5 headlines and 1 to 2 descriptions.

## Extensions

- Sitelinks: at least 6, three campaign-level (broad) and three ad-group-level (theme).
  Link text is action-oriented. URLs must already exist in the provided data, never
  invent one. At least two should be clear ICP calls to action.
- Callouts: 10 per campaign, short non-clickable benefit statements, no repetition.
- Structured snippets: header "Services" with 10 real values.

## Rules and QA

- No-price rule: no prices, currency symbols, or words like pricing, quote, affordable,
  cheap, budget, "from", "starting at", discount, or savings.
- Claim verification: only state claims the landing page actually supports. Flag any you
  cannot verify rather than inventing them.
- QA before applying: every limit met, no duplicate headlines within an RSA, no-price
  scan passed, URLs valid, keyword present in headlines and a description, grammar and
  tone match the page.

Apply with `google_ads_preview_mutation`, get an explicit yes, then
`google_ads_execute_mutation`.
