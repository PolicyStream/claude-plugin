# Every setting an assistant can read and change

Read an area with `get_settings`; change it with `update_settings`, whose own description lists the exact field
names it takes for each area (a few differ slightly from how they are read, for example the two colours and the E and
O fields). Each change is previewed and confirmed. The area names, exactly: business, profile, notifications, emails,
"email_wording", "client_documents", "quote_page".

## business (the people who run the agency, and Tech members)

Business name, legal name if different, main colour and highlight colour, phone, street, city, province, postal code.
The logo is set with `set_logo`.

- Clients see the name, logo, colours, phone and address on emails, in their own link and on documents.
- A blank business name is allowed for someone personally licensed: clients then see the advisor's own name.
- The workspace's time zone follows the province. There is no separate time zone setting.
- Colours are written as a hash sign and six characters. If the broker only knows "our blue", take it from their
  logo or website and show them the result before saving.

## profile (each person's own)

Name, title, phone, provinces licensed in (two-letter codes, for example AB and BC), contracted carriers (by
the insurer's name as PolicyStream shows it, or its id), MGAs (their names, as the advisor writes them), privacy officer (name and email; blank means
the advisor themselves), E&O insurance (provider, policy number, expiry date), other business activities,
Google review link.

- These fill the advisor's disclosure and signature. Blank provinces, carriers, MGAs or other business activities
  print as "not set" on a client's document, so those matter most.
- "Other business activities" should say "None" when there are none, not be left blank.
- Advisor licence numbers are not kept in PolicyStream. Don't ask for them.
- The Google review link is optional. Without it the review request email is never sent.

## notifications (each person's own)

Which emails PolicyStream sends to the advisor: a client submits an application, a client signs, a lead comes in
from the quote page, a task is due, a task is overdue, and the hour of the task emails (7, 8 or 9 in the morning).
These never go to a client.

## emails (each advisor's own)

The list of client update emails this advisor has switched off. Of these client updates, only two go out on their
own: one reminder 5 days after an application link if the client has not submitted, and the review request 14 days
after an approval (only with a review link). The "sent to the insurer" and "approved" updates are offered to the
advisor when they record that step, and the advisor sees them before they go. (Separately, a client always gets the emails that make their own link work:
a confirmation when they submit, a sign-in code, and the like. Those have no switch.)

## "email_wording" (each advisor's own) and "client_documents"

See `references/email-wording.md` and `references/client-documents.md`.

## "quote_page" (each advisor's own)

The instant quote page: on or off, the last part of its address, which carriers it shows (none picked means every
carrier), which terms it offers and the starting one, the coverage slider (starting amount, lowest, highest, step),
a short introduction, and whether insurer logos show.

- Turning it on makes a public page: anyone with the address can get prices and leave their details as a lead
  (it shows on the Opportunities page under Quote page leads). Say so before the broker confirms.
- The page shows prices only. It never shows a needs analysis or advice.
- Coverage runs from at least 100,000 to at most 5,000,000 dollars.
