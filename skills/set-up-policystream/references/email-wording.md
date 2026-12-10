# Email wording

Each advisor has their own wording for the emails PolicyStream sends to their clients (and a few it sends to the
advisor). `get_settings` with the area
"email_wording" lists the emails; pass an email's kind as the item to read its subject and message.

## Before you change one

- The standard wording works. Change an email only when the broker wants it to sound like them.
- Read the current subject and message first, and keep what it does: who it is for, what the client should do next.
- Words in double curly braces are filled in when the email is sent (the client's first name, the advisor's name,
  the business name and so on). Keep the fields the current wording already uses. The list that comes back is
  every field PolicyStream knows, and not all of them are filled in every email, so don't add one the email didn't
  have, and don't invent new ones.
- Some emails must keep a field or PolicyStream refuses the save: the link field in the client emails that send a
  link, the code in the verification email, and the review link in the review request.
- Emails about an opportunity show what was priced. They never recommend, and PolicyStream refuses advice wording in
  them (the refusal comes when the change is saved, after the preview). Don't try to rephrase around that.

## How to write it

- In the broker's voice: ask for two or three emails they have written, or use what they have shown you. Short
  sentences, plain words, no pressure.
- Say what the email is and what to do. Nothing about health, nothing that promises a price or an approval.
- Never add a line that says the advisor recommends a product. Emails describe steps; advice happens in the
  advisor's own conversation with the client.
- Show the whole new subject and message in the preview and wait for a yes.

## Going back

To return an email to PolicyStream's standard wording, save a change with "reset_to_standard" set to true for that
email. The preview shows the standard text it goes back to.
