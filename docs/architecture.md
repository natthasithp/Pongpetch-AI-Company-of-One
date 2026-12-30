# Architecture

[Back to the main page](../README.md)

Everything runs on one ARM server with 4 cores and 24 GB of memory, as containers under Docker Compose. Claude Code runs on the same server, outside the containers.

| Part | What it does |
|---|---|
| **ERPNext** | holds every business document, prices, stock and the ledger. The AI may change data, custom fields and print formats, never ERPNext's code or structure |
| **Agents API** | our Python service with the tools the AIs may call. Every call passes one dispatcher, and the gates live there |
| **Temporal** | runs all jobs on a schedule and the workflow behind each conversation |
| **Event agent** | Claude, started when something comes in. It reads live data and only records what it wants to write |
| **Open Policy Agent** | decides which documents the system may sign and what an automatic job may do. No answer means stop |
| **Postgres** | drafts, my decisions about them, the audit log |
| **LiteLLM** | the gateway to all AI models except Claude Code |
| **Meilisearch** | search over the notes |
| **Stalwart** | our mail server. Outgoing mail leaves through a delivery service |
| **Forgejo** | our own git server, with tickets for the system itself |
| **VictoriaMetrics, VictoriaLogs, GlitchTip** | metrics, logs and program errors |

We do not touch the source code of ERPNext. What it lacks stands in our own service beside it, which keeps ERPNext easy to update.

## The way in from the internet

Cloudflare stands in front of the server.

- **Tunnel.** The server opens the connection to Cloudflare, so web traffic needs no open port. We moved to it in September 2026 because packets were lost on the
  direct path. Mail is the exception and goes straight to the mail server.
- **Login.** The ERP, the webmail and the workflow dashboard are behind Cloudflare Access.
- **Webhooks.** A small Worker stands in front of the webhooks. It is built to keep a message for up to a day when the server does not answer.
- **Websites and short links** are served by Workers and stay up when the server is down. Only the site search and a new lot trace ask the server.
- **Reading web pages.** A page that a plain request cannot read is opened in Cloudflare's browser.

Tunnel routes, DNS records and logins are written by a script from a list in git.

## Limits

- It is one server. When it is down, the websites stay up and messages wait, but nothing is worked on. Getting it back means a
  [restore](backups.md).
- Four cores are shared by everything. Heavy jobs run at night and one after the other.
