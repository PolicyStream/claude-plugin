# Weekly review

Use when the broker asks for their week ("how did this week go", "what's stuck", "plan next week"), or on the weekly
schedule they set up in their assistant. It reads only; nothing is sent or recorded unless the broker asks for it,
and then each tool previews first.

## What to gather

Call these, one after the other. Each runs as the broker, so they only ever see their own clients (or the whole
workspace if they run the agency).

1. `get_action_queue`: what needs them now, most pressing first. Each item has a reason, the record and the next step.
2. `list_pipeline` with `include_closed: true`: what changed this week. Keep items whose date is in the last 7 days.
3. `list_outstanding_requirements`: open applications and what each still needs.
4. `list_tasks` with `due: "week"`, and `list_opportunities` (open ones; its `pool` is the total and the count by type and kind, as the Opportunities page shows them; with `not_a_client_yet: true` the follow-up cards of people who aren't clients yet), and `list_leads` for the Leads page's stages (new, quoted, applying, with the insurer, won this month).
5. If the broker wants it: `list_assistant_activity` for what assistants did for them this week.

## What to say, in this order

Keep it short: a few lines per heading, the broker can ask for more.

1. **What moved.** Applications sent, submitted, sent to the insurer or decided this week; quotes sent; opportunities
   that moved stage. Name the client and the A- or Q- number so the broker can find it.
2. **What is stuck.** From the action queue: with the insurer a long time with no decision, a client who hasn't
   finished, an email that didn't arrive. Say how long each has waited (the item gives the
   days). Don't guess why it's stuck; say what PolicyStream shows.
3. **Next week.** The priorities, the action queue's order first (past about 25, group them by kind): what to do, for whom, and the tool or
   screen it takes. Offer to prepare the first ones (a reminder, a quote, a task), each previewed.

If nothing needs them, say so plainly: "Nothing is waiting on you in PolicyStream this week." That is a good answer.

## Rules

- Only what PolicyStream shows. Never invent a reason, a date or a decision.
- The stages are different things: approved is not delivered. Say the stage the record has.
- No health details, ever, even if the broker mentions them.
- Never call a product or insurer best or recommended.
- Estimated money (opportunity values, commission) is always called estimated.
- Don't repeat an item the broker already handled this week (a reminder already sent, a task already done).

## Scheduling it

Not a schedule of its own: on Fridays the morning brief is this review (the week so far), after what needs the broker
today. The one line to schedule is in the set-up guide's "Getting started".
