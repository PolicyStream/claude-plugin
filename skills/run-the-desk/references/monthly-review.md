# Monthly review

Use when the broker asks how the month went, what their work led to, or on the monthly schedule they set up. It
reads only.

## What to gather

1. `get_impact_report` with `period: "last_month"` (or `this_month` for the month so far; `from` and `to` for any
   other range the broker names).
2. Optionally the month before, for a comparison: `from` and `to` for that month.

## What to say

Three short parts, plain numbers, no jargon.

1. **What happened.** Opportunities found and acted on, applications started and submitted, policies approved and
   their annual premium. Use the totals.
2. **Where it came from.** The split, in the report's own words (`split_rules`):
   - found by the assistant: opportunities the assistant saved from the broker's own sources;
   - assisted: an opportunity, quote or application an assistant helped along;
   - recovered: business at risk (a lapsed policy, a missed payment, a conversion deadline);
   - other: everything else.
   Say the numbers; don't claim credit beyond them. An "assisted" case is one the assistant helped with, not one it
   won.
3. **Commission, estimated only.** At PolicyStream's standard rates (first-year commission by product plus the
   standard bonus), not the broker's own contract, on the approved policies PolicyStream can price. Always say
   "estimated"; it is not money received (PolicyStream doesn't track commission paid). If
   `not_estimated_policies` is above zero, say that many approved policies aren't in the estimate.

End with one line on what to look at next month, from the numbers (for example: many found, few acted on). Offer the
weekly review for the detail.

## Rules

- Only the report's numbers. Never add, guess or round them into something they aren't.
- No client names in the summary unless the broker asks about a case; the report has none.
- Estimates are estimates. Never present the estimated commission as earned or owed.
- Never call a product or insurer best or recommended.

## Scheduling it

Not a schedule of its own: on the first working day of the month the morning brief is this review, after what needs
the broker today, with Monday's points folded in when that day is a Monday. The one line to schedule is in the set-up
guide's "Getting started".
