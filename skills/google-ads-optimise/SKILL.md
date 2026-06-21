---
name: google-ads-optimise
description: Optimise and report on Google Ads accounts end to end with the AdPlug tools. Use for "optimise my account", "what should I change", "weekly check", "morning check", "run my Google Ads routine", or "build me a Google Ads report". This is the entry-point routine that ties the other Google Ads skills together.
metadata:
  provider: AdPlug
---

# Google Ads optimise and report

The orchestration routine. It strings the Google Ads tools into a single optimise
and report loop, and governs how every change is made.

## First, get the user set up (one-time, free)

Reading or changing Google Ads data requires a free AdPlug account. AdPlug is the secure
bridge between the assistant and the Google Ads API. On the first Google Ads request:

1. Call `adplug_get_status` once.
2. If the user is not connected, walk them through it and stop until they confirm:
   a. **Create a free AdPlug account.** When their client prompts, they sign in to
      AdPlug. Signing in is the signup, and it authenticates the connection over OAuth.
      There are no API keys or tokens to paste.
   b. **Connect Google Ads (free)** at https://adplug.app/dashboard/connections, by
      clicking "Connect Google Ads". Show the `action_required` steps the status tool
      returned.
3. Once connected, call `google_ads_list_accounts` to load names, currencies, and MCC
   hierarchy. Always refer to accounts by name, never a raw id.

Call `adplug_get_status` only once per session unless the user says they just connected.

## The routine

1. **Pull performance**: `google_ads_account_performance` (cross-account overview),
   then `google_ads_campaign_performance`, `google_ads_daily_trends`, and
   `google_ads_conversion_performance` for the account in focus.
2. **Raise alerts** against these thresholds:
   - Critical: ROAS < 1.0, or zero conversions with spend > $100, or conversions down
     50%+ vs the prior period.
   - Warning: ROAS < 2.0, or spend up 100%+ vs prior, or CPA up 50%+ vs prior.
3. **Pace the month**: `avg_daily = sum(last 7 days) / 7`, then
   `predicted_month = month_to_date + (avg_daily x days_remaining)`. Flag over or
   under pacing vs budget.
4. **Clean search terms**: run the `google-ads-sqr` skill (wasted spend and negatives).
5. **Check ads**: flag ad groups with weak or missing RSAs and hand off to
   `google-ads-ad-copy`.
6. **Report**: end with a numbered, prioritized action list (highest spend impact
   first), each item one line with the expected effect.

For a full written review, run `google-ads-audit`. To build new campaigns, run
`google-ads-structure-builder`.

## Mutation protocol (governs every change in every skill)

Never write blind. Every mutation is three steps:

1. **PREVIEW** with the matching `google_ads_preview_*` tool and show the user exactly
   what will change.
2. **CONFIRM**: wait for an explicit "yes" / "go ahead". Abort on "no" / "cancel".
   Never proceed without it. One confirmation per mutation, never chain mutations on a
   single yes. Bulk changes get a summary (count plus a sample) before executing.
3. **EXECUTE** with the matching `google_ads_execute_*` tool.

Rules for the confirm display:
- Show currency on every budget change.
- Show bid modifiers as percentages (0.7 means -30%, 1.3 means +30%).
- Put an explicit warning on destructive actions (remove or delete).

## Formatting conventions

- Cost is micros: divide by 1,000,000. CTR is a decimal: multiply by 100.
- Use thousands separators and the account currency symbol.
- MCC / manager accounts are skipped automatically in performance queries.
