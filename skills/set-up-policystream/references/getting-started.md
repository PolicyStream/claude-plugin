# Getting started

The broker's first session sets the pattern. Brokers tend to ask for one thing (a quote, a client, a brief) and never
find out what else the assistant can do. Walk them through these steps, in order, at their pace. Each is short, and
the broker can skip any of them.

Check `get_broker_context` first: some steps are only for workspaces where client management is switched on.

## The checklist

1. **What I can do for you.** A few lines, no more. In every workspace:
   - live quotes and quote reports for a client;
   - applications sent to the client and followed through to the insurer's decision, with nothing sent without your yes;
   - what needs you today (`get_action_queue`);
   - PolicyStream set up and worded the way you want, without hunting through settings.
   Where client management is switched on, also:
   - a morning brief with carrier and client emails read and the next step ready;
   - the business you've already partly earned, found in your book and inbox;
   - meeting prep, and the weekly and monthly reviews.
2. **Connect email and calendar.** Ask whether they want their email and calendar connected in their assistant (for
   carrier notices, client replies, meeting prep). Their assistant connects these, not PolicyStream. Remember their
   answer: a scheduled run reads their inbox only if they said yes here (step 5).
3. **Set up PolicyStream.** The steps in this guide: business profile, logo, the advisor's profile, emails, client
   documents.
4. **Bring in their book** (client management only). Their client and policy lists from their MGA, CRM or insurers,
   as in the find-business guide, "Bring in the book". Then, only with their yes and their email connected, offer to
   reconcile the book with their email, as the find-business guide's reconciling-with-email reference describes.
5. **Schedule the routines.** This is the one place the routines are offered. Give the broker the lines below for
   their workspace, in their own time zone. Where your assistant can schedule, set them up on a yes, with the
   connectors each needs (PolicyStream, plus email and calendar only if they said yes in step 2). If it can't attach
   them, say so plainly and tell the broker how to add them. Otherwise give the lines to paste.
   With client management (add ", including carrier and client emails in my inbox" to the first line only if they
   said yes to email in step 2):
   - "Every weekday at 8 am, give me my PolicyStream brief: what needs me today."
   - "Every Monday at 8 am, give me my PolicyStream business briefing."
   - "Every Friday at 3 pm, give me my PolicyStream weekly review: what moved, what's stuck, and my priorities for next week."
   - "On the first working day of each month, give me my PolicyStream monthly review for last month, then look for new business."
   Without client management, one line:
   - "Every weekday at 8 am, tell me what needs me today in PolicyStream."
   "First working day" means a weekday that isn't a holiday, never the 1st whatever day it falls on.
6. **One chat per routine** (client management only). Do this together with step 5, not after it. Each routine
   keeps one ongoing chat (the daily brief, the Monday briefing, the weekly review, the monthly review and finding
   business), so the broker can scroll back through one kind of work and each run can say what changed since the
   last one. Where your assistant can, create those chats and point each scheduled run at its own chat. Where every
   run opens a new chat instead, say so plainly. Then suggest a PolicyStream project in Claude (or a folder in their
   assistant) to keep the runs together.

## How to run it

- Start with step 1, then show the checklist with what is already done (`get_setup_status`, `get_broker_context`).
- One step at a time. After each, say in one line what is next.
- If the broker asks for something else (a quote, a client, a brief), do it, then end that reply with one line:
  the next step, as a question.
- If they say "no" or "later" to a step, that step is settled: don't ask again in this conversation. Where your
  assistant has a memory, keep their answer there and don't re-ask in later conversations; where it doesn't, don't
  re-ask unless they bring it up.
- Done when every step is done or skipped. Say so in one line, then move on: finding business where client
  management is on, otherwise a first quote for a real client.
