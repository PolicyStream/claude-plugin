# Is this the same person?

- `find_client` by email first, then phone, then name. Ask it to include archived files too (they are left out unless you do).
- Same email or phone: the same person, unless the broker says a couple shares it.
- Same name only: stop. Show the broker both and ask. Never save, merge or attach on a name alone.
- No file at all: `save_opportunity` takes a new contact (name and email). A file with the same email is used; a file
  with the same name stops you so the broker decides.
- A spouse or child mentioned in an email is a different person with their own file. Don't put their details on the
  client's file.
- Where the email came from a work address and the file has a personal one, ask before changing the file's email:
  `save_client` shows a preview for a changed value.
