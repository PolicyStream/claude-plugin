# Sending and recording

Tools that send an email to a client: `send_quotes`, `send_application_link`, `send_reminder` and `request_documents`;
where client management is switched on, `send_opportunity_email` (one person, or `what: "all"` for all of a person's reasons); and where Outreach is switched on, `send_outreach`. Without Outreach, a batch is PolicyStream's own emails person by person, or the batch email on the Opportunities page (one review, one Send).
`send_outreach` returns a `pace` line: tell the broker what it says, as written, including
when it says emails will wait for the next sending window. Waiting is normal, nothing is lost; don't promise a time it doesn't give.
`start_application` prepares an application and sends nothing, and `send_quotes` with `draft` as true only saves.
`mark_submitted_to_carrier` records that the advisor submitted the application to the insurer (it submits nothing
itself and emails nobody). Two tools then record the insurer's decision:
`record_carrier_decision` and `mark_approved` (the same thing, Approved only). After Approved, `record_policy_step`
records the day the policy was delivered, the date the broker gives (ask; never guess a date). Delivered is the only
step after approval PolicyStream tracks: it doesn't track issued, in force or commission paid. Approved stays the decision Reports count, and no one is emailed. All of these
follow the two-step rule.

## The two-step rule

1. Call the tool without a `confirm_code`. You get a preview: who it goes to, what it says, what will happen.
2. Show the broker the whole preview. Don't summarize it and don't leave parts out.
3. Wait for an explicit yes. Your app may also show the broker a short PolicyStream form to confirm when you make
   the second call: that is expected, and only their yes there completes the step. Never try to get around it.
4. Call again with the `confirm_code` from the preview. When an application carries long needs analysis,
   reasons-why or replacement text, the preview's `next` line asks you to pass that same text again with the code.

A code works once, for that exact content, for 15 minutes. If anything changed in between (the broker edited the
client, another email went out, a decision was recorded in the app), the code fails and you start again with a new
preview. That is working as intended; don't try to work around it.

## Quote reports

- `send_quotes` takes the insurers the broker chose. It never marks one as recommended.
- An insurer missing from a quote isn't proof it sells nothing of that length. `run_quote`'s `no_price` gives the
  reason for each one, and `simplified_issue_product_ids` when the insurer sells a plan of the same length under
  Simplified issue (a 15-year term as `si15`). That is a different product, with different underwriting and pricing:
  tell the broker so, and quote or include it only if the broker asks for it.
- Back-dated options (`backdated`) only when the broker chose them from `run_quote` with `backdate`; the preview says which options are back-dated and the policy start date.
- Simplified and critical illness products have levels per insurer (for example a basic and an enhanced plan). Pass
  the level the broker chose; if they didn't choose, the insurer's cheapest level is used and the preview says so.
  Don't describe what a level includes or who qualifies unless the broker told you.
- Critical illness prices come from PolicyStream's tables of each insurer's published rates, not a live quote. Never call
  them exact or estimates. The tools add a note saying so ("Critical illness prices come from each carrier's published
  rates for the details entered; the carrier sets the final premium."): keep that note when you relay CI prices.

## Recording an insurer's decision

- Only for an application already marked as sent to the insurer, with no decision yet.
- Approved needs the annual premium; the approved date and policy number if the broker has them.
- Approved with changes (a rating or an exclusion) also needs the broker to confirm they explained the change to
  the client. Never write the medical reason anywhere.
- Declined, Postponed and Not taken can carry a short note. No health details in it.
- Recording a decision emails nobody at that moment. The approval email to the client is the broker's choice in
  PolicyStream. If the advisor has the review request email switched on, an approval schedules it as usual, and
  the other decisions cancel one that was scheduled. The preview says which.
- The broker's Zapier and webhook connections hear about it, the same as when it is recorded in the app.
- You can't change or clear a decision. The broker does that in the app.
