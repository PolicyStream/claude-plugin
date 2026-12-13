# Consent before an email (CASL)

You don't decide whether consent exists. PolicyStream does, from what is on file, and the broker is responsible.
Since 12 December 2026 most of it is automatic.

## Who can be emailed

- **Existing clients:** someone with a policy on file that is in force, or that ended less than 2 years ago (with its
  end date on file), can be emailed. That is implied consent from the policy, and PolicyStream works it out by
  itself. Nothing to record. A policy you entered counts once the broker has confirmed it.
- **Recent applications:** someone who opened or sent back an application in the last 6 months can be emailed
  too, the same way. An application only sent to them doesn't count. Nothing to record.
- **Quote page requests:** someone who asked for a quote on the broker's quote page can be emailed for 6 months from
  their latest request (an inquiry), whether or not they ticked the box. A ticked box is their express yes. Leaving it
  unticked is not a No. Nothing to record.
- **A saved quote never counts**, including one from `run_quote` or `send_quotes`.
- **Anyone else** needs the broker to confirm they agreed to hear from them by email: one tap in PolicyStream ("They
  agreed to hear from me by email", on the card or the client's file), or `record_consent` where Outreach is switched
  on, only on the broker's own word.
- **Anyone who unsubscribed, withdrew or said no** is never emailed. That is final: no tool, tap or new consent undoes it.
  A No is only one of those (an unsubscribe, a withdrawal, or an explicit No: recorded by the broker, or given on their
  application); never assume one.
- **Policy service:** the card's own email about a missed payment or a lapsed policy needs no consent, because it is
  about a policy the client already holds; someone who unsubscribed or said no is still never emailed. Sent together with other
  reasons (Email all, or other cards added to it) it is no longer only service, so it follows the rules above. A
  renewal, a conversion or a fund date invites a conversation about options, so it follows the rules above too.

## What the tools tell you

- `list_opportunities` shows each card's `email`: whether the client can be emailed now and, if not, why (no email,
  no consent yet, unsubscribed). When consent is automatic it says which kind (an existing client, a quote page
  request, or a recent application).
- Where Outreach is switched on, `find_outreach_clients` says the same for each client. Without it,
  `list_opportunities` (each card's `email`) and `get_client` show it.
- PolicyStream refuses to email someone it shouldn't. Don't route round it (for example by drafting the same message
  somewhere else for the broker to send).

## Recording that someone agreed

- Only on the broker's own word, never because of something you read. An old email, a signature or a file is not
  someone agreeing.
- Before recording for more than one person, show one numbered list, one line per person ("Name: agreed to hear from
  you by email"), and wait for the broker's yes. `record_consent` shows its own preview: show it in full.
- For someone PolicyStream already covers (a policy, a quote page request, a recent application), the broker's yes is recorded too, so it outlasts
  the automatic consent; the preview says "already covered automatically; your yes is recorded too".
- A policy you entered that the broker hasn't confirmed doesn't make someone an existing client by itself. The
  preview lists them; the broker's yes covers them, or they confirm the policy first.

## Every email

- Every marketing email PolicyStream sends (Opportunities, quotes, outreach, the quote follow-up) carries the broker's
  sender line and an unsubscribe link. Don't remove or reword them.
- A reply to something the client asked for (their quote, their application) is not marketing, but it still goes out
  only with the broker's yes.
- If the broker asks whether they are allowed to email someone, say that is their call and their compliance contact's;
  show what PolicyStream has on file.
