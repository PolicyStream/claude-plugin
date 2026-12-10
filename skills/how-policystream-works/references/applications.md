# Applications

## What goes into one

- **The general application**: who the client is, beneficiaries, banking, identity. Asked once, whatever the insurer.
- **Each insurer's questionnaire**, word for word as the insurer's own e-application asks it. One application can
  cover several insurers.
- **Compliance documents** the client reads and signs in the same link: the advisor's disclosure, and where they
  apply the needs analysis, the reasons-why letter and the replacement declaration.

`list_application_carriers` lists the insurer questionnaires available, each with its products, whether the broker
must pick products, whether a corporate client is supported, whether temporary insurance can be asked, and which
documents a client can be asked to upload.

## What `start_application` needs from the broker

- The client (`find_client` first) and which insurer questionnaires to include.
- For an insurer form with several products: which products. If the broker didn't say, ask; the tool lists them.
- The plan the client is applying for (`coverage`): the insurer, the product as quoted, the coverage amount and the
  monthly premium. It becomes the application's plan line, which the client also sees in their link. Take it from
  `run_quote` or from a quote saved with `send_quotes` (`draft` saves one without emailing the client). A quote
  you saved never marks an option as the advisor's choice, so the plan doesn't come across by itself: pass it.
- For a product that can be done two ways: how the insurer's medical questions are done (below). Ask the broker
  for each such product before you prepare the application.
- Optional: client type Corporate, temporary insurance, documents to request from the client. Pick documents from
  the list by id (`requested_docs`). For one that isn't in the list, pass the label the client should see in
  `other_docs`, in the broker's words (for example an open work permit). Never stretch a listed document to cover
  a different one: the client would be asked for the wrong thing.
- Optional: the broker's own needs analysis, reasons-why and replacement text. Only what the broker gives you.
  Never write these yourself from guesses. They go out "client first": the client signs in the link, and the
  advisor signs in PolicyStream after the client submits. You never sign.

## Medical questions: in the link or a tele-interview

Some insurers let the broker choose, product by product, how the insurer's medical questions are done:

- **In the link.** The client answers the insurer's medical questions themselves in their secure link, with the
  rest of the application.
- **Tele-interview.** The client isn't asked those questions in the link. The insurer calls the client for a phone
  interview instead, and the client gives the days and times that suit them for the call and a callback number in
  their link. The advisor chooses the phone interview on the insurer's e-application (Autofill picks it there).

`list_application_carriers` shows it per product (`medical_questions`): `in_app_or_tele_interview` (the broker
chooses), `tele_interview_only` (the insurer only does a phone interview for that product) or `in_app_only` (no
phone interview offered). For every product on the application that offers both, ask the broker which they want
before you call `start_application`, and pass it in `health_route` (`"app"` or `"tele"` per product). Never assume
and never pick for them. If you pass nothing for such a product, PolicyStream uses its own default (in the link),
and the preview says so with a warning: ask the broker before they confirm. The preview's `medical_questions`
shows which route each product gets; show it to the broker with the rest. You only pass the route, never a health
answer.

## After it's sent

- The link is emailed to the client. You never see or pass on the link itself.
- The client can stop and come back. `case_status` shows progress as counts, never answers.
- Once the client submits, the answers are locked. The advisor reviews in PolicyStream.
- A fresh link for an open application: `send_application_link` with the application's id (previewed like any send).
- The plan on an application that exists: `set_coverage`. If the application shows no plan yet it is saved at once.
  If it already shows one, you get a preview of the change and the broker confirms, like a send. It emails nobody.
  Once the insurer's decision is recorded, the coverage is changed in PolicyStream itself, not by you.
