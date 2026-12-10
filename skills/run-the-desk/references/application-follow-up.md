# Following up an application

## Read the case first

`case_status` with the application tells you:

- the progress, as counts (never the answers);
- whether the last email with the link arrived, bounced or failed, and whether the advisor made a new link since;
- the one automatic reminder: scheduled (with its day), sent (and whether it arrived), not sent (and why), or
  switched off by the advisor.

PolicyStream's automatic reminder stays on: it goes once, 5 days after the link, unless the advisor switched it off.
Never send a reminder of your own for something it has already sent or is about to send.

## Which one applies

| Situation | Next step |
| --- | --- |
| The link email arrived, the client hasn't finished, the automatic reminder already went, and the follow-up days have passed | `send_reminder`, previewed |
| The link email bounced or failed | A reminder to the same address won't arrive either. Check the address with the broker, correct it with `save_client`, then a fresh link with `send_application_link` and the application id |
| The client lost the link | A fresh link: `send_application_link` with the application id |
| The client submitted and the broker needs a document or an answer | `request_documents` (Request more), only after the client submitted and only what the broker asked for; never a health or medical question |
| The client said they are away or asked for time | Nothing until then; a task for the date if the broker wants one |

## Outstanding requirements and compliance

- `list_outstanding_requirements` lists what is still owed, per application or across all open ones: the client's
  submission, documents asked for, Request more not answered, compliance steps, the advisor's signature, documents
  the client still has to sign. Names and counts only.
- `get_compliance_status` shows the compliance file for one application, with a link that opens it in PolicyStream.
  You never see the documents, answers or signatures; the broker reviews and signs in PolicyStream.
- Open compliance steps never stop the case going to the insurer; only the client's own submission does.

## When to stop chasing

After the automatic reminder and one reminder of yours, with no reply by the next follow-up date, stop emailing.
Suggest the broker calls, with a task (`create_task`). If the client has said no, say so to the broker; the case is
theirs to close in PolicyStream.

## How often

Use PolicyStream's standard timing: 5 days for an application and 14 for a quote. Don't chase sooner.
