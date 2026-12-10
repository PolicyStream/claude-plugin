# Before a client meeting

## What to gather

- The client: `find_client`, matched by the meeting attendee's email (never a name alone), then `get_client`: their
  details, policies on file, quotes, applications and open opportunities.
- `list_notes`: what was said and promised last time.
- `case_status` with the client: where their applications and quotes stand.
- `list_tasks` with the client: what is still open.
- `get_household`: who else is in the household, and whether they have cover on file.

## The agenda

Short, in this order:

1. Who: the client and anyone in their household.
2. What they have: policies on file (insurer, type, amount, status), saying "not recorded" where nothing is on file,
   never "no coverage".
3. What is open: applications, quotes, opportunities, tasks.
4. What was promised last time, by either side.
5. Questions the broker might ask, from what is on file (for example a renewal date coming up, a new child in the
   notes). Questions only; the broker decides what to recommend.

## What never goes in it

Health details, a product or insurer called best or right for the client, or a guess presented as a fact.

## After the meeting

A note with `add_note` (what was discussed and agreed, as said), a task with `create_task` for each promise, and the
next step prepared. Each one shown to the broker first; say in a line what was added once it is done.
