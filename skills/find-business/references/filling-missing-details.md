# Filling in missing details

Use when the pool shows people under Missing details (`missing_details` in the pool, or `list_opportunities` with
`view: "missing_details"`). Their cards can't be emailed or priced until something is added to the file: usually an
email address, sometimes a birth date. Each card says what is missing.

## Offer, once

Only where the broker's email or files are connected to you. Say how many people are under Missing details and
offer to look for what's missing in their email and files. Email addresses are the usual find; birth dates, policy
numbers and phone numbers too. Look only after they say yes.

## Look

- One person at a time, a targeted search by their name (and the insurer or policy, where PolicyStream has it).
  Never "read everything".
- Match the person as `references/matching-people.md` says. Never on a name alone.
- Take a detail only from the person themselves, their insurer or MGA, or the broker's own records: the email
  address they write from, a signature, a policy document. Not from someone else's thread about them.
- Keep the source of each detail: which email or file, and its date.
- Never a health detail, whatever the email says.

## One list, then one yes

Before saving anything, show the broker one numbered list, one line per person, with what is being added and where
it came from. Then a short list of the people you couldn't find anything for. For example (made-up names, the shape
only):

1. Name: email being added (from their email of that date)
2. Name: policy number and email being added (from the insurer's letter of that date)

Not found: Name, Name.

Wait for the broker's yes. One yes covers exactly the list shown; if they take a line out, leave it out. Then save
each one: `save_client` for an email, phone or birth date (it shows its own preview where a value is already there),
`update_policy_on_file` for a policy number. What you enter on a policy stays Check first until the broker confirms it
in PolicyStream. Afterwards, say in a line what was saved, and that those people are now ready to email.

## Don't

- Don't overwrite a detail that is already on the file without the broker seeing the old and the new value.
- Don't email anyone as part of this. Filling in a detail is not consent to contact.
- Don't guess. A detail you aren't sure of goes in "not found", with why.
