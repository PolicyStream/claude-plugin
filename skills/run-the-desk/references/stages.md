# The stages of a case

PolicyStream records three things after the client submits: the case went to the insurer, the insurer's decision,
and the day the policy was delivered. Nothing else. It doesn't track issued, in force or commission paid as steps;
don't ask about them as steps, and never record them anywhere else instead. An issued or in-force notice (in force
on payment too) does prove the insurer decided: if no decision is recorded for that insurer, ask the broker whether it
was approved as applied for or with changes, and record that decision.

| Stage | What it means | What proves it | Tool |
| --- | --- | --- | --- |
| Sent to the carrier | The broker entered the case in the insurer's own system | The broker's word, or the insurer's acknowledgement with an application or policy number | `mark_submitted_to_carrier` |
| Approved | The insurer offered the policy as applied for | The insurer's decision notice (an issued or in-force notice too, once the broker says it was as applied for), or the broker's word | `record_carrier_decision` |
| Approved with changes | Offered with a rating or an exclusion | The same; the broker also confirms they explained the change to the client | `record_carrier_decision` |
| Declined | The insurer said no | The same | `record_carrier_decision` |
| Postponed | The insurer will look again later | The same | `record_carrier_decision` |
| Not taken | The client turned down the offer or withdrew, or the file was closed because requirements never came in | The broker's word, or the insurer's or MGA's notice | `record_carrier_decision` |
| Delivered | The policy was delivered to the client | The delivery receipt, or the broker's word, with its date | `record_policy_step` |

- Each is recorded only from the insurer's own notice or the broker's word, never on a guess, and only in order: a
  decision needs the case sent to the carrier; Delivered needs Approved.
- Approved is not delivered. A case can sit at Approved for weeks while the policy is prepared; that is normal.
- A case that never became a policy (declined, postponed, not taken, closed for missing requirements) is recorded on
  the application only. Never add it as a policy on file or mark a policy on file cancelled for it: a policy on file
  says the client holds or held that policy, and the email consent rules read it.
- Delivered is a date the broker gives, from the delivery receipt. A policy's issue date is not its delivered date.
- Approved stays the decision Reports and holdings read; recording Delivered doesn't change that, and emails nobody.
- A recorded decision can't be changed or cleared by you. If it is wrong, the broker changes it in PolicyStream.

What is not a stage:

- The insurer acknowledging it received the application (it may give the number for Sent to the carrier, if the
  broker hasn't recorded it).
- A requirement request: a medical exam, a doctor's report, a form. There is no tool for these: a task for the broker.
- An underwriter's question. Tell the broker; it is theirs to answer with the client.
- A commission statement. Not recorded.
- A lapse, missed payment (NSF), cancellation or reinstatement notice. No step on the application: tell the broker
  and offer a task, nothing else.
- "In force on payment": issued, waiting for the first payment. It proves the decision, not delivery or in force. If
  the client never pays before delivery, it is Not taken, which the broker changes in PolicyStream; never a lapse.
