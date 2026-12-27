# PolicyStream for Claude

PolicyStream is quoting, applications and client management software for Canadian life insurance brokers. This
plugin teaches Claude how to work in PolicyStream properly and connects Claude to your PolicyStream account.

**You need a PolicyStream account.** The skills only work with the PolicyStream connector, which signs in to your
own workspace. Without an account there is nothing for them to do. Sign up at https://www.policystream.ca/.

## What it contains

Four skills (plain text instructions, no scripts) and one MCP server reference:

- `how-policystream-works`: how quoting, applications, compliance, Autofill and carrier decisions work, and where
  each setting lives.
- `set-up-policystream`: set up a new workspace one area at a time (settings, logo, emails, client documents).
- `find-business`: find new business in the broker's own book and sources, and write outreach that respects consent.
- `run-the-desk`: the daily brief, carrier and client emails, application follow-up, meeting prep and the weekly
  and monthly reviews.
- `.mcp.json`: the PolicyStream MCP server at `https://portal.policystream.ca/api/mcp`, the same server as the PolicyStream connector in the
  Claude directory, so you see one set of tools.

## How to connect

1. Add the plugin. Its PolicyStream connector is listed on the plugin's page under **Connectors** (on Team and
   Enterprise plans, an Owner adds it for the organization).
2. Connect it, sign in to your PolicyStream account and choose the access you want: **View only**, or **View, save and
   send**. You can disconnect at any time in PolicyStream under Settings, Integrations, AI assistants.
3. Ask Claude things like "what needs me today?" or "help me set up PolicyStream".

## What it runs, sends and fetches

The skills run nothing. All data goes only to the PolicyStream MCP server above, over HTTPS, after you sign in, and
only for the requests you make. Anything sent to a client, and any carrier decision, needs a preview and your yes
first: nothing reaches a client until you say yes. Other saves, such as a note, a task or filling in a client's empty
details, happen when you ask, and every one is listed in PolicyStream under Settings, Integrations, AI assistants,
"Done by your assistant", with undo where possible. The skills tell Claude never to answer health questions for a
client and never to recommend an insurer or product: advice stays with you, the licensed advisor. The plugin contains
no hooks, scripts, programs or keys, and reads no credentials from your computer.

Marketing emails go only to clients with consent on file (given, or implied by a policy, a recent quote request or an application, as Canada's anti-spam law allows), and every marketing email honours unsubscribes.

## Privacy and support

- How to connect an AI assistant: https://www.policystream.ca/ai/
- Privacy policy: https://www.policystream.ca/privacy/
- Terms: https://www.policystream.ca/terms/
- Support: support@policystream.ca

## About this repository

This repository is generated from PolicyStream's own source by a script. Don't edit it here: changes are made in
PolicyStream and published to this repository.
