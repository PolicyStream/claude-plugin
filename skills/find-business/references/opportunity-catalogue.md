# What to look for

Three sources. Say which one each item came from.

## PolicyStream finds these itself (`get_action_queue`, `scan_book`, `list_opportunities`)

| Business | What PolicyStream shows | Next step |
| --- | --- | --- |
| Application not finished by the client | Queue: days waiting, whether the link email arrived, whether the reminder went | After checking `case_status` (not before the automatic reminder has gone): `send_reminder` or a fresh link; a call if two reminders went unanswered |
| Application submitted, waiting on the broker | Queue: ready for review | Tell the broker; it is theirs to submit |
| Quote sent, no application | Queue and opportunity | A short follow-up; a fresh quote if prices are old |
| Term renewal | Opportunity with the renewal date | Quote today's price; email it |
| Age change soon (`age_change`) | Opportunity; `run_quote`'s `age_change` has the date | Say when rates go up; if the age just went up, offer the back-dated numbers (`backdate`) and leave the choice to the broker |
| Conversion deadline | Opportunity; says when the date is an estimate | The broker verifies the date with the insurer, then an email about converting |
| Lapsed or missed payment | Opportunity | An email soon: about the payment, or to reinstate |
| Coverage gap; no critical illness or disability on file | Opportunity; "not recorded" is not "doesn't have" | Ask before assuming; a quote by email (Send quote) where PolicyStream can price it, else an email about the gap |
| Spouse not covered; group or bank cover only; family changed | Opportunity | An email offering a review |
| Review overdue; no recent contact | Opportunity | An email to book a review; may end with "no change needed" |

## You find these in the broker's own email, calendar and files (`save_opportunity`)

| Kind | Evidence that counts | Rules it out |
| --- | --- | --- |
| Quote requested (`quote_requested`) | The person asked for a price and no quote followed | A quote was sent later; they said no |
| Application unfinished (`application_unfinished`) | Paperwork started outside PolicyStream and never completed | It was submitted, or they withdrew |
| Asked to follow up (`asked_to_follow_up`) | "Call me in six months", and the date has passed or is near | They already heard back |
| Decision put off (`decision_deferred`) | "We'll wait until…" with a reason that has now passed | They bought elsewhere |
| Review due (`review_due`) | A review was promised or is the broker's habit | Reviewed since |
| Coverage discussed (`coverage_discussed`) | A need was talked about and nothing was quoted | Quoted or declined since |
| Referral (`referral`) | Someone was referred to the broker and never called or written to | They were contacted since; they said no |
| Life event (`life_event`) | A new home or mortgage, a marriage, a child, a job or income change, said by the client | Reviewed or quoted since |
| Business owner (`business_owner`) | The client owns a business and partner or key-person cover came up | Quoted or declined since |
| Missed meeting (`meeting_missed`) | A meeting cancelled or missed and never rebooked | Rebooked or held since |
| Earlier decision on file (`decision_on_file`) | An earlier application was declined, rated or postponed. Pick the decision and its date (`decision`, `decision_on`) and give each evidence line's source and date only: no reason and no evidence words. PolicyStream writes the words; why the insurer decided is never saved | The client doesn't want to look again |
| Other (`other`) | Anything else, said plainly | |

Evidence is where it was found (email, calendar, file, conversation), its date, and one short line. Never paste a whole
email. Never a health detail.

## Common false positives

- Newsletters, insurer marketing and automatic notices that mention a client by name.
- A thread where the last word was the client saying no.
- Someone with the same name as a client. See `matching-people.md`.
- Old quotes for someone who has since bought (check `get_client` for policies on file and applications).
