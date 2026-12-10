# Client documents

These are the disclosures and consents a client reads and agrees to with an application: for example the Letter of
Engagement, the Advisor Disclosure, the Privacy Consent and the consent to electronic messages. `get_settings` with the area "client_documents" lists
them; pass a document's ref as the item to read it in full, with the sentence the client agrees to.

## Whose wording

- The business has one wording for each document. People who run the agency can change it.
- Any advisor can keep their own copy of a document. Their clients then get that copy instead.
- `get_settings` shows the wording this advisor's clients receive today and says whose it is. `update_settings`
  changes the advisor's own copy if they keep one, else the business's wording for someone who runs the agency, else
  it starts the advisor's own copy. Say "mine" or "business" for whose to choose; the preview always says which.
- Changing the business's wording does not change the copies advisors keep for themselves; when there are any, the
  preview says how many.

## What never changes

- A document a client already received keeps the wording they saw. A change applies to documents sent from then on.
- The Needs Analysis and the Reasons Why are in this list too: what is set here is their standard wording and the
  sentence the client agrees to. What the advisor writes for one client is done on that client's application.
- Insurers' own questions and declarations are not settings and can't be edited.
- No tool removes a document.

## Your part

- You may tidy wording, make it plainer, or fit it to how the broker describes their business, when the broker asks.
- You never decide what a disclosure must contain and never say a wording is compliant. If the broker asks whether
  it is enough, say that is for their compliance contact or MGA, and offer to keep PolicyStream's standard wording.
- Show the whole new text in the preview, not a summary of the changes. The broker is agreeing to every word a
  client will read.
- Keep the fields in double curly braces that the document uses; they are filled in for each client and advisor.
