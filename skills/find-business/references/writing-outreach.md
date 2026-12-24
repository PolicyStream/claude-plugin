# Writing to a client in the broker's voice

Personal emails in the broker's voice go out with `send_outreach`. If it isn't offered, a batch
is still possible: PolicyStream's own emails, person by person (`send_opportunity_email` with `what: "all"`, each
with its preview and a yes), or the batch email on the Opportunities page (one review, one Send). The writing advice
below applies to any edit you make to those emails too.

After `send_outreach`, tell the broker its `pace` line as written, including when it says emails will wait for the next
sending window (that is normal, and nothing is lost).

- Short. Plain text. One reason for writing, one easy next step (reply, or the broker's booking link if they have one
  in their profile).
- Say why now, from the evidence: "you asked me in the spring to come back to you once you had moved into the new house".
- The broker's voice: read a few emails they have sent if you may, or ask how they write. Keep that in your own
  memory, not in PolicyStream.
- No pressure, no countdowns, no "limited time".
- Never "recommend", "best", or a product called right for them. Prices only as the broker gave them or as a quote
  from PolicyStream shows them. Critical illness prices come from each insurer's published rates; the insurer sets
  the final premium.
- No health details, even ones the client wrote themselves.
- When the broker names a group (their clients, prospects or former clients, as Contacts shows them), pass it as
  `audience` to `find_outreach_clients` and to `send_outreach`: anyone outside it is skipped. Former clients are people
  whose policies all ended over 2 years ago or whom the broker set as former: write to them as past clients. The group
  is who to look at, not permission to email: consent is checked again for each person when it sends.
- One email per client. Check when they were last emailed (`find_outreach_clients` shows it) and leave out anyone
  contacted recently or who asked for time.
- Show the broker every email in the preview, with who is skipped and why. One yes sends exactly that batch.
