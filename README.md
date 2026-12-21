# Running a company of one with AI: the Pongpetch system

Pongpetch Corporation Company Limited is my company: a Thai company, founded in 2014, that sells animal feed and human food, both conventional and organic. It holds no stock: every order is bought, moved and invoiced to match a customer's demand. I own it and run it alone. Almost everything else, from reading a customer's LINE message to drafting the invoice and the email that carries it, is done by an AI system built around Claude.

This repository contains documentation only. There is no code here. It describes how the system is put together, the rules that keep me in charge of money, stock and customers, how it is backed up and tested, what it costs, and what went wrong along the way. Every number comes from the running system. Most were measured between 15 and 17 December 2026; the update of 20 December 2026 re-measured the architecture, memory, code-size, rulebook and deploy figures and added the newer parts (handing work from the app to the server, reading manuals and books, learning from working together, meetings, the staff workspace and the open-source plan). Each figure says when it was taken, and the text says so where a figure comes from a note and could not be measured.

## Contents

1. [Design in one paragraph](#1-design-in-one-paragraph)
2. [Architecture](#2-architecture)
3. [How work comes in](#3-how-work-comes-in) (3.1 Pocket voice recordings)
4. [Bells and approval rounds](#4-bells-and-approval-rounds)
5. [Two places to work: Duet and Code](#5-two-places-to-work-duet-and-code)
6. [Memory](#6-memory)
7. [AI models in tiers](#7-ai-models-in-tiers)
8. [The Pongpetch MCP server](#8-the-pongpetch-mcp-server)
9. [The document chains and invoicing by weight](#9-the-document-chains-and-invoicing-by-weight)
10. [Organic lot tracing and item codes](#10-organic-lot-tracing-and-item-codes)
11. [Tax and the move to e-Tax](#11-tax-and-the-move-to-e-tax)
12. [Company files](#12-company-files)
13. [Work tickets](#13-work-tickets)
14. [Learning from my edits](#14-learning-from-my-edits)
15. [Weekly posts and creative tools](#15-weekly-posts-and-creative-tools)
16. [Human gates](#16-human-gates)
17. [Backups, restore drills and the 30-day handover](#17-backups-restore-drills-and-the-30-day-handover)
18. [Security](#18-security)
19. [Testing before changes go live](#19-testing-before-changes-go-live)
20. [Costs](#20-costs)
21. [Lessons](#21-lessons)
22. [If you want to build something like this](#22-if-you-want-to-build-something-like-this)
23. [Open-source parts: OwnersWord, OwnersAsk and MailThread](#23-open-source-parts-ownersword-ownersask-and-mailthread)

---

## 1. Design in one paragraph

ERPNext holds every business document and is the only source of truth for prices, stock and accounts. AI agents read from it freely and write to it only through tools that enforce rules in code. Anything that sends to an outsider, moves money or stock, signs or cancels a document starts as a draft and needs my own confirmation. A kind of action can earn the right to run without that confirmation, but only with a measured record and only inside limits that the code checks on every single document. I am reached through one phone bell, and I work in one Claude app. Work that needs the server goes to a separate Claude Code session running on it, which the app opens on my order.

## 2. Architecture

Everything runs on one ARM virtual machine (4 cores, 24 GB RAM) on a cloud free tier. On 20 December it ran 49 long-lived containers managed by Docker Compose (55 on 15 December; the difference is services retired that week).

```mermaid
flowchart LR
  subgraph Outside["Outside world"]
    C["Customers and suppliers<br/>LINE · email"]
  end

  CF["Cloudflare<br/>tunnel · Access · DNS"]

  subgraph VM["One VM"]
    IN["Intake<br/>webhooks + polling"]
    T["Temporal<br/>~118 schedules + workflows"]
    EA["Event agent<br/>Claude via Agent SDK"]
    API["Agents API<br/>164 tools · gates in code"]
    ERP[("ERPNext<br/>source of truth")]
    PG[("Postgres<br/>drafts · audit · tickets")]
    V[("Knowledge vault<br/>Markdown notes")]
    TRAY["Daily tray<br/>~110 checks"]
    BELL["Bell router"]
    CODE["Claude Code<br/>sessions on the VM"]
  end

  subgraph Owner["Me (owner)"]
    PHONE["Phone bell"]
    DUET["Duet<br/>Claude app"]
  end

  C -->|LINE webhooks| CF
  C -->|email: direct,<br/>not via Cloudflare| IN
  CF -->|tunnel| IN
  IN --> T --> EA
  EA -->|reads live,<br/>records writes as a package| API
  API <--> ERP
  API <--> PG
  API <--> V
  TRAY --> PG
  API --> BELL --> PHONE
  PHONE -->|tap opens| DUET
  DUET -->|MCP connector| CF
  CF -->|tunnel| API
  DUET -->|opens a session<br/>on my order| CODE
  DUET -->|vm_ask: one job,<br/>answer as a packet| EA
  CODE --> API
```

### Components

| Part | What it does | Notes |
|---|---|---|
| **ERPNext** | Quotations, sales orders, invoices, delivery notes, receipts, purchase orders, goods receipts, supplier bills, stock, general ledger, item prices | The only place prices and stock are read from. The AI may change data, custom fields and print formats. It may not change ERPNext's code, schema or doctypes. |
| **Agents API** | One Python service that exposes the company's tools: 164 registered on 20 December. My MCP connector is offered 103 of them, 57 by name and 46 through a search-then-call pair (section 8) | Every tool call passes through one dispatcher, which is where the gates in section 16 live. |
| **Temporal** | Durable workflows and every scheduled job | 118 schedules on 20 December (115 running, 3 paused). New recurring jobs must go on Temporal. A metric alert fires if anything is scheduled outside it. |
| **Event agent** | When a LINE message, email or dropped file arrives, Claude prepares the whole response: documents, reply, next steps | It runs read-only. Writes are recorded, not executed (section 3). |
| **Postgres** | Draft ledger, approval history, audit log, tickets for tray cards and older system work | New system tickets live in a local Forgejo repository. Business tickets live in ERPNext. |
| **Knowledge vault** | Markdown notes shared by every AI on the system | 5,308 notes on 20 December, searched with Meilisearch hybrid search (section 6). |
| **Mail server** | Self-hosted Stalwart for inbound and the company mailboxes | Outbound goes through a cloud email delivery service. |
| **Observability** | VictoriaMetrics, VictoriaLogs, vmalert, Alertmanager, GlitchTip | Alerts go through the same bell router as everything else. |

### Network edge: Cloudflare

Cloudflare sits between the internet and the VM. It does seven jobs, all on free plans apart from the yearly domain fees.

- **Tunnel.** A small `cloudflared` container keeps outbound connections open to Cloudflare's nearest data centres (four, all in Singapore, on 15 December). Every public web address (18 hostnames across the two company domains, including the LINE webhook, the Duet connector, the websites, webmail and the phone bell's registration page) points at the tunnel, not at the server, and Cloudflare passes requests down it to nginx on the VM. The tunnel went in on 24 September 2026 because LINE webhooks were failing on and off: the VM answered in about two milliseconds, but packets were being lost on the public path from Cloudflare's Tokyo edge to the server. Mail is the exception. It goes straight to the mail server, because mail clients and other mail servers cannot use the tunnel.
- **Access.** Internal web tools (the ERP, webmail and the workflow dashboard) sit behind Cloudflare Access. Nobody reaches them without logging in at Cloudflare first, and the tunnel checks the Access token again before the request reaches nginx. The login is the person's company mailbox and password, with the mail server acting as the identity provider. ERPNext takes that same login over OIDC, so there is one sign-in for everything. SSH to the server also goes through the tunnel behind its own Access app.
- **DNS and domains.** Both domains are registered at Cloudflare and use its DNS. DNSSEC is on for the main domain. The TLS certificate renews through a DNS challenge against Cloudflare, so moving names into the tunnel did not touch renewal.
- **R2.** The second-provider backup copy in section 17.1 is a restic repository on Cloudflare R2. It is sized to stay inside R2's 10 GB free storage: about 7.1 GB on 15 December, with a warning line at 8 GB.
- **Workers AI.** An open-weights model on Workers AI is the last rung of the model fallback ladders, used only when the paid providers fail. It is acceptable for private data because the provider does not train on it. Workers AI also embeds public reference books for the knowledge vault, never customer data. Both share the free 10,000 "neurons" a day, which reset at noon Thai time.
- **Browser Rendering.** When the plain page fetcher cannot read a web page, the next step asks Cloudflare to open it in a headless Chrome on its network. The free plan allows 10 browser-minutes a day.
- **Short links.** Since 18 December, short links are answered at Cloudflare's edge by a small Worker instead of a URL-shortener container on the VM. The codes live in one Postgres table, and a scheduled job bakes them into the Worker and checks that every code answers with a redirect. The price was giving up click statistics.

Traces of AI calls left the VM in the same week: the self-hosted trace dashboard was retired on 17 December. A scrubbed copy of each trace, with keys masked, now goes to a hosted tracing service on its free plan, while the full call text stays on the VM in the model gateway's own log. The local S3 store and the old metrics database were replaced by the cloud provider's object storage and by VictoriaMetrics.

Tunnel routes, DNS records and Access apps are written by one setup script from a list in git, never edited by hand in the dashboard, so the live configuration can always be rebuilt from the repository.

## 3. How work comes in

There are two outside channels: **LINE**, the default business messenger in Thailand, and **email**.

- **LINE.** The webhook verifies the signature, stores the message, then signals a Temporal workflow whose id is derived from the sender. One conversation therefore has exactly one running workflow. It waits for a short quiet period so a burst of messages is handled together. Messages that arrive while it is working start another round, and the workflow continues as new after 20 rounds. If Temporal cannot be reached within five seconds, the message stays marked as not yet drafted and a catch-up sweep picks it up.
- **Email.** The mail server calls a webhook on new mail, which starts a Temporal schedule that fetches over IMAP. A run every five minutes catches anything a webhook missed. Each message becomes a child workflow keyed by its Message-ID, so a duplicate is dropped by Temporal itself.

Both then reach the **event agent**.

```mermaid
sequenceDiagram
  autonumber
  participant X as Customer (LINE / email)
  participant W as Webhook
  participant T as Temporal workflow
  participant A as Event agent (Claude)
  participant B as Tool bridge
  participant K as Card + bell
  participant O as Me in Duet

  X->>W: message
  W->>T: signal-with-start (one workflow per sender)
  T->>T: debounce, batch the burst
  T->>A: wake with the event
  A->>B: read ERPNext, history, notes (runs live)
  A->>B: create invoice / send reply (recorded only)
  B-->>A: PENDING placeholder
  A->>K: package = recorded calls + reply text
  K->>O: one bell, one card
  O->>K: approve
  K->>B: replay recorded calls through the normal gates
```

The bridge the agent talks to is a small MCP server over stdio. Read tools run against live data. Every write tool returns a placeholder and records the call. Tools that sign, approve, void, transfer money or overwrite records are not offered to the agent at all. I approve the package once, and the recorded calls are then replayed from my own session, where every normal gate still applies. The event agent cannot do anything I have not seen.

On 15 December the LINE, mail and dropped-file lanes ran on the event agent. Each lane has an on/off switch that only an order from me may flip, and switching a lane off brings back the older hand-written code path. The agent runs on a small model by default, with a daily spend cap of USD 1.50. In the 24 hours before this was written it handled 11 events, with none failed or stuck.

### 3.1 My own voice recordings: Pocket

I carry a **Pocket** voice recorder, and the same event agent reads what I record. The path, as built on 21 December:

- **Webhook.** Pocket calls `/webhooks/pocket` when a recording is ready. The request carries an HMAC-SHA256 signature over the timestamp and the raw body. A bad signature, or a timestamp more than ten minutes away from the server clock, is refused. Without keys on the server the webhook answers 503 and does nothing.
- **Poll as a backstop.** A Temporal job every 15 minutes lists the last two days of recordings and takes in any it has not seen. Both paths are idempotent on the recording id, and a heartbeat monitor watches the poll.
- **Storage.** Each recording gets a row in a `pocket_recordings` table. The transcript (JSON) and the audio (MP3) go to the company file store under `2-office/24-voice/`: `241-recordings` for work and `249-private` for anything I mark as private. The pre-signed audio address is never written to a log.
- **Triage without AI.** A short spoken word in the first ten seconds sets the route: private, quotation, appointment or phone call. Without one, keywords in Pocket's own summary decide (quotation, appointment, agreement). A private recording, or one with no route, is stored and goes no further.
- **The voice lane.** A work recording becomes one event on the event agent's `voice` lane, with record-only tools like every other lane and the same tool profile as my own questions to the agent. The lane has its own model and its own daily cap of USD 2, and it can be switched only by an order from me that names it: a switch for "all lanes" never touches it. With the switch off, what the agent would have done is written to the recording's row and nothing rings. With it on, the result is one bell to me.
- **Staff never see it.** Nothing from a recording becomes an ERPNext to-do or a chat message to staff, and nothing writes to the calendar.

45 self-test checks cover this path: the signature, replay, the spoken-word routes, idempotence, the private folder and the lane switch.

## 4. Bells and approval rounds

I hear from the system through one line of text on the phone, delivered by a self-hosted Bark push server. Tapping it opens Duet (section 5) at the story it belongs to. If the push fails, the same line goes out by email.

Every call that rings must declare whether it needs me. A test fails if any call in the codebase leaves that out. The level is then decided by code from the source, never by the AI:

| Level | When | Phone behaviour |
|---|---|---|
| **Urgent** | A customer or partner is waiting for a reply, or a security matter | Rings straight away, breaks through Focus mode |
| **Needs you** | I have something to decide | Normal push, subject to quiet hours and rounds |
| **For information** | The system finished something by itself, or nothing was declared | No push at all |

Further rules:

- **Quiet window, 00:00 to 07:30.** "Needs you" bells are held and released one story per bell when the window ends. No summary bell replaces them: I read a morning brief in Duet instead.
- **Approval rounds.** Items that are not due today or tomorrow, such as a document waiting for a signature or a ticket card, are held and offered together at 10:00, 13:00 and 16:00, one bell per round. Anything involving a truck, an appointment, a hand-off or a person waiting is never held. Before this went live, the rules were replayed against 352 real bells from 1 to 15 December. They matched my own judgement 91% of the time and held nothing that turned out to be urgent.
- **System alerts.** Non-urgent alerts from monitoring skip the phone and wait in Duet's brief. Urgent ones still ring.
- **Never twice.** The same story does not ring twice.
- **One shape for every bell** (since 18 December): what the work is; the partner, document number, amount or date; one line I must know; and the verb I am being asked for. A bell I cannot act on from the lock screen is a badly written bell.
- **Every tap opens Duet.** The link carries no text; Duet asks the system for the newest story itself. An urgent system alert with no ticket opens a dedicated "system" room in Duet, and I start a Code session from there if it needs one.
- **No bell for work I am already doing.** When I give an order in a chat, the follow-up work it creates (for example, the payment-proof message after I sign a payment voucher) is shown in that same chat as a draft. It does not ring my phone as a separate story.

The **daily tray** handles recurring checks: about 110 of them, run once each morning, with no language model involved. A check that finds something opens a `[tray]` card in the normal ticket queue and closes it again when the condition clears. It never pushes. A ten-minute sweep (five minutes until 16 December) releases held bells, re-rings customers who have been left waiting, and nudges producers to close their own finished items.

## 5. Two places to work: Duet and Code

Since 13 December 2026 I work in one place: **Duet**, the Claude app on phone and desktop, connected to the company's tools through a remote MCP connector. Balances, open orders, receivables, replies to customers, the document chain from quotation to receipt, approval cards: all of it is done there.

Some work needs the server: code, files, batch jobs, long analysis. For that, Duet says in one line why the job belongs elsewhere and, when I say so, opens a fresh **Claude Code** session on the VM itself, from its main chat, with a written brief. The session works, waits for its own deploys and tests, and reports back in a fixed shape: Result, Evidence, Owner steps, Risks. Duet reads that report and tells me what matters.

Until 19 December the hand-off went the long way round: Duet opened a ticket with the brief and sent me an urgent bell, and tapping the bell started the Code session. That added a bell and a tap to every hand-off, so it was retired. The old path is now refused in code, with a test that keeps it refused. When a Code session's context grows past about 150,000 tokens, a hook tells it to finish and report, so Duet opens a fresh session for whatever is left instead of letting one chat run on degraded.

```mermaid
flowchart TB
  B["Bell on phone"] --> D["Duet<br/>Claude app"]
  D -->|company tools can finish it| DONE["Done in Duet<br/>draft → I confirm"]
  D -->|one well-defined job| VA["vm_ask<br/>agent on the VM"]
  VA -->|packet + recorded drafts| D
  D -->|needs code, files, long work<br/>and I say so| CC["Duet opens a<br/>Claude Code session"]
  CC -->|Result · Evidence ·<br/>Owner steps · Risks| D
```

**Everything inside the system is in English** (since 19 December). Code's reasoning and reports, tickets, commit messages, rules, playbooks, memory notes and the text that tools return to Duet are all English, which uses fewer tokens and is read more reliably by every model. Only two kinds of text stay Thai: what Duet says to me, and what a person reads directly (LINE messages, emails and documents for outsiders, the bell text, ticket titles, the staff's cards). Duet translates.

A rule written the same week: **finish in one round.** Whatever a Code session finds that it can fix without waiting for anyone, it fixes in the same session. Work may stay open for only two reasons: a decision that is mine (asked as one question) or a real outside blocker (named, with when it clears).

### 5.1 vm_ask: Duet asks the VM to do one job

Between "Duet does it with a tool" and "Duet opens a whole Code session" there was a gap: jobs that need several lookups and a few drafts, such as answering a customer's question with a quotation attached, but no code. Since 19 December Duet can hand such a job to the server with one call, `vm_ask`, naming the job and its type (answer, draft reply, document chain, report, research or other).

- The job goes to the same event agent that handles incoming messages (section 3), on a mid-tier model with a 10-minute limit, a per-job and a daily spend cap, and a turn limit. Reads run live. Every write is only recorded, as in section 3. Signing, approving, voiding, tax entries, real sends and calling `vm_ask` again are refused outright.
- What comes back is a **packet** of at most 3,500 characters: what the agent understood, the answer, the documents involved, next steps, what it read as evidence, the drafts it recorded, what is missing, the risks, its confidence and its cost. Duet then re-issues each recorded draft through the normal two-call draft gate (section 16.1), so I confirm each one exactly as if Duet had drafted it.
- The switch is off by default, and when it is off or the daily cap is spent, Duet is told to do the job itself. Nothing waits silently.
- **Rating.** After a job I can tell Duet it was good or poor, with a reason. The verdict is stored on the job's record.
- **The Monday gap line.** Monday's morning brief carries one line about last week's jobs: how many there were and which ones were handled badly (failed, no answer, low confidence, missing information, blocked by a gate, or rated poor), grouped by job type, reason and model. The point is to see where the agent falls short before deciding what to build next, instead of guessing.
- By 20 December it had run 3 jobs, all finished, one rated good, for USD 0.36 in total. The first Monday line is due on 21 December.

A channel in the staff workspace (section 16.4) is my backup route to the server when both Duet and Code are unavailable.

A rule added after an incident: a Code session must not end its turn while a deploy, test or verification it started is still running. Duet only learns the result of a turn when that turn ends, so a result reported in a later turn never reaches me.

## 6. Memory

There is one shared memory, and it is a folder of Markdown files: the **knowledge vault**. Notes have YAML frontmatter, and the vault opens as an Obsidian vault, though only the AI writes to it.

| Area | Purpose | Count |
|---|---|---|
| `owner/lasting/` | Decisions and agreements with me that every AI must follow. Indexed for search and shown first. | 346 |
| `owner/handover/` | Short notes between chats. Read by key, hidden when expired. | 100 |
| Topic folders | Operations, sales, brand, strategy, legal, finance and other know-how | ~2,800 |
| Code's notebook | Engineering memory for Claude Code sessions. Kept out of the shared search. | 1,549 |

Writes go through one module (`save_context` / `get_context`). Nobody writes vault files by hand. Search is hybrid: Thai keyword matching plus the system's own embeddings, served by Meilisearch. Postgres holds the source copy and the index rebuilds itself every 10 minutes. In the trial before the switch, exact Thai phrases found the right note first in 17 of 20 cases, against 0 of 20 before, and median latency fell from 269 ms to 19 ms.

The rule is one fact, one home. Prices and documents live in ERPNext. Work in progress lives on its ticket. Agreements live in the vault. Nothing is copied into a second store. On 20 December the vault held 5,308 notes in all; the table counts only the main areas, as of that day.

### 6.1 Reading to stay current: manuals, articles and books

A model's training ends at a date, and the tools on the server keep changing after it. So the system keeps its own reading list and reads it every night.

- **Official manuals of every tool we run.** A registry lists each off-the-shelf tool on the server (the workflow engine, the database, the web server, the cloud provider, the messaging API and so on) with the address of its official documentation. On 21 December it listed 52 tools in use and 21 retired ones; Pocket's manual is among them. A nightly audit at 23:30 Thai time re-fetches a manual when the tool's container image has changed (at most once a week per tool) or every 30 days for tools without a container, at most four per night. A new container whose image names its source repository is added to the registry by itself. A tool that has not been in use for 14 days moves to the archive, unless more than a quarter of the tools seem to disappear at once, which is treated as a fault in the check rather than a mass retirement. Three failed fetches in a row put a note in the daily tray. The ERPNext manual alone is 759 files. The rule for every AI: read the tool's folder before touching the tool.
- **Articles.** A reading queue runs at 04:35 Thai time. It is given search queries, never addresses: only pages that a real search returns from trusted domains are read. A low-cost model writes a summary note and a second model checks it against the page, at about a tenth of a US cent per page. On 20 December there were 2,604 web notes in the vault. A scout looks for new sources nightly for articles and weekly for books.
- **Books into skills.** At 02:00 Thai time a book-to-skill pipeline turns a business or technical book into a skill the AIs can load. It has three gates: every quotation must appear word for word in the book, at least 90% of the chapters must be covered, and each chapter must give at least three points. On 20 December there were 25 such skills and 417 book notes. The same notes feed a voice lane that reads Thai summaries aloud to me.
- **Know-how I approve.** Once a month the system may propose up to five new working rules drawn from what it read and from how work actually went. Each comes as a ticket, and only the ones I approve are added to the playbook that every AI reads before planning, costing or negotiating.
- **Watchers.** Small jobs follow Anthropic's own release notes, look for an off-the-shelf tool that could replace something we built, watch public notices on organic standards, feed regulations and export markets for changes that concern the company, and scan outside skills for unsafe content before any is used.

### 6.2 Meetings and voice notes

Online meetings are recorded with the **Pocket** desktop app, and in person with the Pocket recorder; both reach the server by the path in section 3.1. Older meetings recorded with **Granola** can still be read from the Claude app through Granola's own connector. The AI may read and summarize them and never writes anything back to Granola.

The rule for the vault, agreed on 20 December, is narrow: only **decisions and action items** from a meeting are saved, each as a short note. Transcripts and long summaries are never saved to the vault.

## 7. AI models in tiers

The system does not send every job to one model. Each kind of job has a label (for example `reading-lite`, `doc-vision` or `post-write`), and a self-hosted LiteLLM gateway maps each label to a model and to a fallback ladder. Code only ever asks for a label, never for a model, so a model can be swapped in one config file without touching the code. On 16 December the gateway had about 90 labels and 41 fallback ladders. The figures in this section were read from that config and from the gateway's own call log on 16 December.

### 7.1 The tiers

| Tier | Models | What it is good at, so what it gets | Example labels |
|---|---|---|---|
| **0. Local** | An open embedding model (bge-m3) running on the VM | Turning text into vectors for the knowledge search. No usage limit, and the text never leaves the server. | `text-embedding` |
| **1. Free and fast** | DeepSeek Flash (one copy that a router runs on its own servers), gpt-oss-120b and Qwen on Groq, Gemini Flash-Lite, and an open model on Cloudflare Workers AI | Large volumes of short jobs where speed matters more than polish: sorting an incoming message, re-ranking search results, reading news and articles, first drafts for the event agent | `event-triage`, `reading-lite`, `rerank-backup`, `public-read`, `event-write` |
| **2. Claude Haiku** | Claude Haiku | Routine private work that must be reliable: tool loops, monthly summaries, reading bank-slip text, classifying, checking. Also the paid safety rung at the back of many free ladders. | `agent-tools`, `monthly-lite`, `routine-fast`, `skill-check`, `haiku-rung` |
| **3. Claude Sonnet** | Claude Sonnet | Reading documents and pictures (weigh tickets, slips, scanned forms), writing that a customer will read, and checking the event agent's package with a different model from the one that wrote it | `doc-vision`, `claude-vision`, `quality-strong`, `external-quality`, `event-check` |
| **Public content** | Gemma 4 with deep thinking, Gemini Flash, DeepSeek Flash, a free vision model through OpenRouter | Facebook and Instagram posts, the guard that reviews a post before it goes out, polishing website text, describing photos and clips. Nothing private goes here. | `post-write`, `review-guard`, `web-polish-th`, `public-media` |
| **Interactive** | Claude in my own Claude app (Duet) and in Claude Code sessions | Thinking work with me: deciding, planning, writing code. Code's helper agents (the verifier and the researcher) run on Sonnet. | (not routed through the gateway) |

Two jobs show how the split works in practice:

- **An incoming LINE message.** A tier-1 model sorts it within a few seconds. The event agent prepares the package. A Sonnet label then checks that package before it reaches me, so the model that checks is never the one that wrote.
- **A weekly post.** Gemma 4 writes it with deep thinking switched on. A separate guard label, with its own fallback ladder, reviews it before it can go out. A tool-calling loop or a slip reading never touches these public-content models, and a post never touches a private label.

### 7.2 How a model earns its place

Models are not ranked from memory or from public leaderboards. They are compared on the company's own past requests, scored blind, and I pick:

| Job | Real items | Result | Chosen |
|---|---:|---|---|
| Reading and short answers (`reading-lite`, 8 Dec) | 18 | DeepSeek 6.4 · gpt-oss 6.1 · Cloudflare 5.6 · Haiku 5.3 | DeepSeek first, Haiku as the safety rung |
| Social posts (`post-write`, 9 Dec) | 10 | Gemma 4 thinking 7.2 · DeepSeek thinking 6.6 · Haiku 5.3 | Gemma 4 first |
| Search re-ranking (11 Dec, nDCG@5) | benchmark set | Qwen 0.912 · gpt-oss 0.866 · Haiku 0.828 | Qwen as step 2 |
| Final polish of customer text (`quality-polish`, 8 Dec) | 17 | DeepSeek 8.1 · Sonnet 7.8 | DeepSeek first, Sonnet behind it |

Those first orders were set by hand. Since then the system keeps measuring and re-ordering by itself, as 7.3 and 7.4 describe.

### 7.3 A main model and backups for every job

Every job has one main model and one or more backups behind it, in a fixed order. One file in the system lists all of them: 46 jobs on 17 December (41 gateway ladders, 2 chains that the code walks itself, and 3 event-agent lanes). The busiest ones:

| Job | Calls in 30 days | Main → backups, in order |
|---|---:|---|
| Monthly summaries, slip text (`monthly-lite`) | 4,594 | Claude Haiku → Qwen on Groq → DeepSeek → Cloudflare |
| Routine private work (`routine-fast`) | 3,778 | Claude Haiku → DeepSeek → Qwen on Groq → Cloudflare |
| Reading reference books for the vault | 2,766 | DeepSeek → Gemini Flash-Lite → DeepSeek (second route) |
| Reading and short answers (`reading-lite`) | 2,670 | DeepSeek → gpt-oss on Groq → Cloudflare → Claude Haiku |
| Describing photos and clips (`public-media`) | 2,426 | Nemotron vision (OpenRouter) → Gemini Flash-Lite → Gemma 4 |
| Reading pictures (`claude-vision`) | 1,219 | Claude Sonnet → Gemma 4 vision (Cloudflare) → Llama 4 vision (Cloudflare) |
| Tool loops (`agent-tools`) | 1,043 | Claude Haiku → DeepSeek thinking → Cloudflare |
| Reading business documents (`skill-read-doc`) | 587 | Claude Haiku → Claude Sonnet → Llama 4 vision (Cloudflare) |
| Search re-ranking | 577 | DeepSeek → Qwen on Groq → gpt-oss on Groq → Claude Haiku |
| Social posts (`post-write`) | 16 | Gemma 4 thinking → DeepSeek thinking → Claude Haiku → gpt-oss on Groq → DeepSeek |
| Customer LINE replies (event agent) | n/a | Claude Haiku → DeepSeek → DeepSeek thinking |

The backup order is the answer to "who does this job when the main model is down or out of quota". Almost no code names a model directly: the ladders live in the gateway config, and the two chains and the event-agent lanes read their order from one small choice file. Changing an order is a change there, not in the code that calls it.

### 7.4 Exams, new-model trials and automatic switching

Free models change without notice: a provider swaps the model behind a name, cuts a quota or shuts it down. Paid models change less often but get new versions. So the models sit four kinds of test, each on a schedule in Temporal:

| Test | How often | What it does | What happens on a result |
|---|---|---|---|
| **Liveness** | Every night | Calls every free label once (labels that cost money are skipped), with a nonce so no cache answers. Picture labels read a synthetic slip whose answer is known, so "it answered" means "it read the slip right", not just HTTP 200. | A label that stops answering opens a tray card. |
| **Exam** | Daily, weekly, and within hours of any model change | A fixed exam of 15 questions for each watched main label: Thai data extraction to JSON, JSON discipline, numbers and tax, following Thai instructions, a long document of about 47,000 tokens (about 86,000 characters). Marked by fixed rules, no model as marker. 1,049 exam results recorded since 19 July 2026. | A score under 0.75, or a drop of 0.25 or more from the median of the last five runs, raises a warning. |
| **New version trial** | Nightly | Reads Google's live model list (today the trial covers the Gemini family only). When a newer version appears in the same family, it runs three real tasks (sorting an email to JSON, writing Thai, reading a slip for picture labels). | Passes all three and is no more than 1.5 times slower → it replaces the old version by itself. |
| **Monthly re-bench** | Once a month, from the 2nd | Takes 18 real requests per job from the last 30 days and sends every one through every model in that job's ladder, each answering on its own. One blind judging pass scores them (Claude Sonnet, or Claude Opus where Sonnet is itself one of the candidates), or a truth yardstick where one exists. | A model that wins by the margin below moves up the ladder by itself. |

**The new-version trial has already switched models on its own.** On 12 and 13 December it moved five labels from Gemini 3.6 Flash to Gemini 3.8 Flash: a Thai web-polishing backup, a post-writing label, a public-polish backup, source scouting and a paper-trading simulation. The switches landed in two commits, each giving the reason (passed the three tasks and not slower), and every changed line keeps the old version noted beside it, so a rollback is one line.

**The monthly re-bench decides who is main and who is backup.** Its rules, all checked in code:

- A backup moves ahead of the model in front of it only when it scores **more than 1 point higher** (on a 10-point scale), with **at least 15 judged samples each**, and it is not much slower (a challenger whose slowest tenth takes over 60 seconds and more than three times as long as the other model's cannot overtake it).
- A backup that beats the **main** model by more than 1 point becomes the main model itself. This applies to every job, company and public alike (my order, 10 December 2026).
- Six jobs are scored against truth rather than by a judge: email sorting (against what I actually did with each email), search re-ranking (graded passages), reading business documents (23 documents checked against ERPNext), and the event agent's LINE and email lanes (against the reply I actually sent). For those two lanes a challenger must also finish at least 15 test runs with its slowest tenth under 180 seconds for LINE and under about 22 minutes for email.
- A reader of money or stock documents must also pass the document gate (the 23-document check), and the backup order of picture and document readers is never re-ordered automatically.
- Each change goes through one swap script: the data-class gate in 7.6, the config tests, a restart of the gateway, a live call to the new main model, a commit, and then one "for information" bell to me listing what changed. A ladder I pinned myself, and a change a data-class gate refuses, stay my decision as a proposal.
- The judge's spend is capped at USD 3 per round. The requests go through the Message Batches API at half price, with the job's instructions cached.

The re-bench has run its daily step on Temporal since 13 December. The December round was skipped on purpose, so the first full round runs on 2 January 2027. Its results are not in this document yet.

One limit, stated plainly: the monthly re-bench re-orders the models already in each ladder. A model from a vendor the system does not use yet does not enter by itself. The nightly trial brings in new versions automatically only within the Gemini family. A model from a new vendor joins a ladder only after a one-off bench like those in 7.2 and my decision, partly because the data-class gate in 7.6 has to clear that provider first.

What stays with me: moving a job to a different provider family through the nightly trial (it only ever upgrades within a family), changing the embedding model (that means re-embedding the whole vault), and any pin I set myself.

### 7.5 Fallback ladders

Free tiers fail often: quota limits, "too busy" answers, outages. So about half the labels (41 of 88), including every busy one, have a fallback ladder of usually two to four rungs counting the first choice, and the gateway moves to the next rung by itself when one fails. A typical ladder runs from free models, to Claude, to an open model on Cloudflare. For example, message triage goes DeepSeek, then Groq, then Cloudflare, then Haiku.

When Claude and Cloudflare are both down at the same moment, the job waits or fails loudly. I accepted that rather than add more providers.

### 7.6 Which data may go to which provider

Each label carries one of three data classes: `public`, `private` or `customer`. A deploy gate walks every rung of every ladder and fails the deploy if a private or customer label could ever reach a provider that is not allowed to see it.

- **Private and customer data** goes only to providers that do not train on it and keep it for 55 days or less: Anthropic, Cloudflare Workers AI, the local embedding model, Groq models that have zero data retention switched on, and the one DeepSeek copy that runs on a router's own servers with no training.
- **Public-only providers** (the free Gemini tier, every other DeepSeek route, OpenRouter, Z.ai) may serve public labels only: posts, news, website text.
- Evidence for each "does not train" decision (the provider's terms, a console screenshot) is kept in the system's repository next to the gate, and the gate's comments say when to remove a provider if its terms change.

### 7.7 What it cost and who did the work

Measured from the gateway's call log for 2 to 16 December (14 days):

| Model group | Calls | Share of calls | Cost (USD) |
|---|---:|---:|---:|
| Local embeddings | 35,398 | 60% | 0.00 |
| Claude Haiku | 6,374 | 11% | 6.70 |
| DeepSeek Flash (no-training copy) | 5,028 | 9% | 0.00 |
| Gemini Flash-Lite | 4,906 | 8% | 0.01 |
| Cloudflare Workers AI | 1,563 | 3% | 0.00 |
| Groq (gpt-oss, Qwen) | 1,521 | 3% | 0.00 |
| Claude Sonnet | 1,413 | 2% | 21.90 |
| Gemma 4 | 775 | 1% | 0.00 |
| Other (smaller free models, untagged) | ~2,000 | 3% | 0.03 |
| **Total** | **58,954** | | **28.64** |

Sonnet made 2% of the calls and three quarters of the bill. That is the reason for the tiers: the expensive model is kept for the jobs where its quality shows, reading documents and writing to customers, and everything else goes down a tier.

Every call carries a lane tag, so the bill can be read per job as well as per model. A self-test that runs on every deploy checks that new places in the code which call a model carry that tag.

## 8. The Pongpetch MCP server

MCP (Model Context Protocol) is the open standard Claude apps use to call outside tools. The Pongpetch MCP server is how any Claude, whether my app, a Claude Code session or the event agent, reaches the company's tools. There is no second path: the server sits in front of the same dispatcher described in section 2, so every gate in section 16 applies whichever way a call comes in.

### 8.1 Three ways in

| Way in | Used by | Transport |
|---|---|---|
| **Remote connector** | Duet (the Claude app on phone, desktop and web) and Claude Code sessions on the VM | Streamable HTTP on one endpoint, behind the Cloudflare tunnel, with a bearer token per person |
| **Tool bridge** | The event agent (section 3) | A small MCP server over stdio. Reads run live. Writes are recorded, not executed, and replayed only after I approve. |
| **Internal domain servers** | Left from an earlier design: files, messages, knowledge search | Reachable only from inside the VM. Not part of the connector. |

### 8.2 What it exposes

**Tools.** The Agents API had 164 tools registered on 20 December. On 16 December my connector offered 103 of them:

- **57 announced by name**: the tools that send, sign, move money or stock, or cancel (31 of them), plus the ones used in almost every chat: open orders, receivables, work cards, email, tickets, document text.
- **46 behind a search-then-call pair** (`search_tools` and `call_tool`): reports and lookups that are used less often. Listing every tool in full used to cost about 102,000 tokens at the start of every chat, so the rarely used ones are found by search instead. A tool that can do damage normally stays announced by name, so the app shows its real label before I confirm. The exception is 8 such tools used twice a month or less (a few tax and supplier-bill entries, one customer send, a customer-record update). They sit behind search, and their server-side draft gate still applies. Signing tools are never moved behind search.

Each offered tool carries an MCP annotation: 50 are marked read-only, 14 additive (they create a draft or a record and overwrite nothing) and 39 destructive. The annotations are hints for the app. The real gates are in code.

**Skills.** The 16 company playbooks (how to issue a sales document, how to draft a LINE reply, what counts as done for system work, and so on) are announced as MCP skills. The app sees each playbook's name and description up front and opens the full text itself when a task matches. The playbooks are read from the company file store, with a five-minute cache, so editing a playbook needs no deploy. The `get_playbook` tool stays for older clients.

**Instructions.** On connect the server sends a short set of instructions: which work belongs in the app and which in Claude Code, that the first call of a send is a draft, and that the ending particle is always "ครับ".

**Long jobs.** Reading the text of a very large file can take minutes. For clients that support MCP Tasks, that tool runs as a Temporal workflow: a call that finishes within 20 seconds gets a normal answer, a longer one gets a task handle the app can poll or cancel. Only read-only tools run this way. Anything that sends, signs, or moves money or stock stays a normal call behind the draft gate.

### 8.3 Who may call what

```mermaid
flowchart LR
  A["Claude app or<br/>Claude Code"] -->|bearer token| I["Identity<br/>allow / deny list"]
  I --> L["Lane: mcp_connector"]
  L --> G["Draft gate<br/>(section 16.1)"]
  G --> S["Sensitive-action guard"]
  S --> D["Tool dispatcher"]
  D --> E[("ERPNext · mail · LINE ·<br/>vault · tickets")]
```

- Each token maps to an identity with its own allow list or deny list of tools. Four layers sit behind it (the identity, the agent's permissions, the lane's tool list, the money and sensitive-action guards), and each layer can only narrow what the one before allowed, never widen it.
- An MCP session is bound to the token that opened it, so a replayed session id cannot borrow someone else's rights.
- Every call, whether named directly or made through `call_tool`, takes the same single path through the gates. The connector never calls a tool around them.
- Where the app can show an MCP confirmation form, the confirmation is a button only a person can press: the model never sees it, so instructions hidden in a customer's message cannot press it. Where the app shows no form, the two-call draft in section 16.1 applies.
- A small middleware records which features each client declares (protocol version, forms, tasks, skills), so a new feature is built only after a real client is seen to support it. It never logs tokens or tool arguments.

### 8.4 How much it is used

In the 30 days to 16 December, calls through the connector reached 70 different tools 1,656 times, and 95.5% of them succeeded. The event agent's bridge made 99 calls in the same period, with 98% succeeding. The failures are a mix of gates refusing a call as designed (a send with no confirmed draft, a recipient the system could not resolve, a field outside the query allow list) and the model passing a wrong argument. Both kinds land in the same log, which is how the second kind gets fixed.

One lesson from getting here: in May 2026 the single tool server was split into seven domain servers. Four of the seven were retired by November, the other three are the internal servers in 8.1, and my work now goes through one connector. One door with gates in code turned out to be easier to keep safe than seven.

## 9. The document chains and invoicing by weight

Every sale and every purchase is a chain of ERPNext documents, each one linked to the one before it. Each document type has its own numbering series, and the number itself carries the type, the year and the month, so a number tells you what the document is at a glance.

| Chain | Documents, in order |
|---|---|
| **Sales** | Quotation → Sales Order → Invoice → Delivery note (with its organic transaction certificate where needed) → Receipt. A credit note is a return against the invoice. |
| **Purchase** | Purchase Order → Goods receipt (this is where the lot number is born, section 10) → Supplier bill → Payment voucher. Service bills, such as transport or contract mixing, are supplier bills raised directly. |

Volume in 2026 up to 17 December (submitted documents, counted live): 48 quotations, 43 sales orders, 75 invoices (credit notes included), 47 delivery notes, 102 payments in and out, 34 goods receipts and 76 supplier bills. It is a small company. The system exists to make each document cheap to get right, not to handle large volume.

**Invoicing by weight.** The company sells bulk feed and grain by the kilogram, and the amount that really arrives is only known after the truck is weighed. So:

- The quantity on the invoice is the weight actually delivered, not the figure on the quotation or order. Some customers want the weighbridge ticket before they are invoiced and some do not. That is set per customer.
- A goods receipt takes its quantity from the weighbridge ticket at the origin. A shortage or overage found at the destination is settled with the customer, never pushed back onto the supplier.
- A weighing tolerance (2% by default, held in one place in the code) decides what counts as "the same weight". A goods receipt may exceed its purchase order by more than that, up to 20%, only when a weighbridge ticket proves the quantity. The ticket must come from that supplier or the carrier and can never be reused on a second receipt.
- For feed mixed to a formula, the raw materials issued must match the recipe within 2%.

**The next document drafts itself.** When a document is signed, the system drafts the next one in the chain and the email or LINE message that carries it to the customer, with the files attached. A sales order that arrives without a quotation gets a quotation drafted first and linked. Sending still needs me (section 16.1). Which documents the system may sign by itself, and on what conditions, is in section 16.3.

**Numbers never skip.** A wrong document is voided, never deleted. Voiding a document also voids the documents that hang from it. An unsigned draft can always be corrected in place.

## 10. Organic lot tracing and item codes

Organic certification needs every lot to be traceable from the supplier's certificate to the customer's delivery, and the records must be kept for five years (US National Organic Program, §205.103). Anything sent to a certifier, a government office or a customer is copied into the company file store the same day (section 12).

**Item codes.** Since 7 November 2026 every item has a four-digit code, and that code is also the barcode number:

- The first digit is the product group (grain, feed and so on). The last digit tells organic from conventional: organic items count up from 0, conventional items count down from 9, so the two versions of one product sit side by side.
- The same grain in a different form (whole, ground, in the husk) gets its own code, so each has its own price.
- Old codes are kept on the item and translated automatically, so old documents still resolve.

**Lot numbers.** A lot number has 12 digits and is created when the goods are received. It encodes the kind of purchase, the year and month of receipt, the four-digit item code and a running number. The first digit records which standard the supplier's organic certificate covers (for example US or EU organic, or another standard). The system picks it from the supplier's active, unexpired certificates. If it cannot read a valid certificate it falls back to the more cautious digit, never the better one.

**Rules the code enforces:** stock that carries a lot can never go negative, goods leave first-expired-first-out, and one lot record is never shared between two documents. On 17 December ERPNext held 124 lot records across 50 active items. The company holds no stock (it buys to order), so lots move in and out against orders rather than sitting in a warehouse.

## 11. Tax and the move to e-Tax

The company is VAT-registered, but animal feed and agricultural goods are VAT-exempt, so every document carries a VAT amount of zero. The only withholding tax is 1% on transport, filed and paid on the same day as the transport payment. In practice the company owes the Revenue Department nothing between filings.

I decided on 17 October 2026 to move receipts to electronic tax documents (e-Tax Invoice & e-Receipt). The rules I set:

- A receipt becomes a signed XML file to the Thai government standard (document type T03, VAT-exempt lines taxed as FRE). A credit note issued after payment becomes an electronic credit note pointing at that receipt. A credit note issued before payment stays on paper. A buyer without a tax number is written as "other, N/A".

What the code does, in one module:

- It reads a receipt or credit note from ERPNext, builds the XML, and validates it against the official schema and rule files published by the government's electronic transactions agency.
- It signs the file (XAdES-BES with a signing time) and verifies the signature.
- It reads only. It writes nothing to ERPNext or to the file store, and no document flow calls it.

On 21 December all 50 submitted receipts in ERPNext built and validated, 50 of 50. Eleven e-Tax self-test checks run on every deploy: address codes, buyer tax numbers, building, validating, signing and verifying with a test certificate.

## 12. Company files

Business documents live in ERPNext. Every other file (signed PDFs, certificates, slips, photos, contracts, brand work) lives in one object-storage bucket.

- **One layout, numbered.** Since 16 September 2026 the bucket uses a numbered layout: one digit for a zone, two for a group, three for a category (for example 0 inbox, 1 AI workspace, 3 commercial, 5 finance, 90 archive). Folder names are English and lowercase. A business document's file is named by its document number only. A small map file turns Thai words into folder paths, so "ใบแจ้งหนี้" finds the invoices folder.
- **Size.** 37,686 files in 3,752 folders on 17 December, according to the VM's own index of the bucket, which is rebuilt several times a day without listing the bucket object by object (that costs money per request).
- **Recoverable.** Versioning is on, so a wrong delete or overwrite can be undone for 30 days. A second copy goes to another provider (section 17.1). A nightly check flags drift from the layout: a wrong parent number, a stray top-level folder, a name with capitals or spaces, a file left in the inbox.
- **The drop inbox.** A file attached in the Claude app cannot reach the bucket, so I drop files (bank slips, a customer's PO, a certificate) into an inbox folder instead. A Temporal job checks it every 10 minutes. The model reports only facts about the file (the header, our role in it). Fixed code decides what kind of document it is, because letting the model pick the kind directly once filed a customer's order as a supplier's quote. A slip that matches a payment produces the payment voucher. Other documents are drafted and attached in ERPNext. The file then moves to its proper folder, never left behind silently. On 17 December: 119 files done, 12 moved, 3 held for me.
- **Files leaving the server.** One script decides where an archived file goes. System copies (old configs, database dumps, old code) go to Backblaze B2, deliberately not to the same cloud as the server. Finished company work goes to the bucket's archive zone, which moves to cheaper storage after 30 days. Each file is uploaded and its checksum checked, and only then is the local copy deleted.

## 13. Work tickets

There is one module that opens, reads and updates tickets. Behind it, three kinds live in three places, chosen so each survives the failure that matters for it:

| Kind | Where it lives | Why there |
|---|---|---|
| **Business tickets** | ERPNext (ToDo records with company fields) | Next to the documents they are about |
| **System tickets** | A local Forgejo repository, one issue per ticket | Must still be writable when ERPNext is down. A commit that says "Fixes pongpetch/system#N" closes the ticket on push. |
| **Tray cards** | Business cards in ERPNext, system cards in Forgejo (since 14 December; older ones in Postgres) | Opened and closed by the morning checks (section 4) |

- Business tickets move through fixed stages: pending, in progress, waiting for me, waiting for an outside party, done, cancelled.
- An AI may open a system ticket by itself only past gates in code: a ticket with the same measurable check is reused instead of duplicated, and no new one opens while 12 or more system tickets are open. On 17 December 17 were open, so the gate was refusing new AI-opened system tickets.
- **Whoever creates it closes it.** Tickets carry a measurable "done when" check wherever one can be written, and when that check turns green the ticket closes itself.
- Live on 17 December: 46 open items in ERPNext (business tickets and business tray cards, 10 not started) and 34 open elsewhere (17 system tickets, plus system tray cards).

## 14. Learning from my edits

I edit a lot of drafts. Each edit is the most useful feedback the system gets, so it is kept and used:

- Every draft and what happened to it (sent as is, edited, discarded) goes into the approval ledgers. The outbound-draft ledger alone held 25,847 drafts on 17 December, 7,370 of them from the last 30 days. Those same ledgers drive the 20-in-a-row scoreboard in section 16.2.
- When a new draft of the same kind is written, the prompt includes what I changed in earlier ones. Pasting raw "AI draft → my version" pairs turned out to confuse the model, because recent edits contradicted each other. Since 29 September the prompt instead carries rules I have made by repeating the same edit three or more times, a few earlier pairs for the same customer only, and a short summary of my preferences.
- Edits are also measured in batches. A review of 1–15 December found that 9 of 26 edits added a question the draft should have asked, and 7 of 18 drafts that were never sent had already been sent another way. That produced four drafting laws, now in the core rules for every lane: when unsure, ask instead of guessing; never invent a date or deadline; never add content nobody asked for; and check the message was not already sent before drafting it.
- The house style for LINE is written down from earlier edits: polite business Thai, no greeting line, no invented time promises, lists one item per line. One line notes that I removed opening greetings about eleven times in September 2026 before it became a rule.

The same edits teach the system in a few more ways:

- **Facts about me and the company.** A daily job with no language model collects facts I state or correct (names, spellings, preferences) and offers them as notes, so they do not have to be corrected twice.
- **Exams built from real edits.** Pairs of "draft → my version" become exam questions, checked by plain rules rather than by another model acting as judge. A rule that stops passing puts a card in the daily tray. A separate draft judge scores every draft against a written rubric (version 8 on 20 December), and an alert fires when its scores drift.
- **Model benchmarks.** Once a month the fallback ladders are re-measured on the company's own tasks, for about USD 3 a run, and a free model can be tried as a canary on the same exam before it is trusted with real work.
- **Lessons in the notebook.** When I correct a Code session, the lesson is written into its notebook (412 correction notes on 20 December, plus 114 agreements in the shared vault) and the recall hook surfaces it the next time a session starts on the same kind of work.
- **What was tried and dropped.** An automatic prompt-tuning loop that trained playbooks offline in mid-2026 was retired. Prompt tuning for LINE replies is now run by hand when the exam shows a gap.

## 15. Weekly posts and creative tools

**Weekly Facebook and Instagram posts** are the one outward channel that runs without a per-post approval. That was my own decision, and only I can switch it off.

- Each brand has its own switch for the lane and for posting by itself. On 17 December both brands were set to post by themselves.
- A post is written by the post-writing model (section 7) and then passes a final check before it goes out. The first guard read only the text. On 30 October 2026 it let through a post about dried grain showing young corn plants, with vegetable and egg hashtags. The final check now looks at the picture and the tags as well. It counts only clear errors, and it may add a tag only to replace one it removed.
- I see a warning before a post goes out, and rejecting the card cancels the post.
- A blind monthly test has me compare posts from two writers without knowing which is which. A writer that loses two months running triggers a proposal to change. It never switches by itself.
- Posting tasks done: 79 since the lane began, 13 in the last 30 days. Those are task records, not a count from Facebook itself.

**Creative work uses installed tools, not hand-written drawing code.** Labels, packaging, photo layouts, video cuts, motion text, PDFs and Office files are made with a family of headless creative apps (vector, photo, film, effects, PDF, Word, spreadsheet and slide tools) driven by small scripts. The rule since 3 December 2026 is: a company tool first, then an installed tool, and code only for what neither can do, with the reason written in the script. It came after I rejected three rounds of label mock-ups drawn pixel by pixel in code while a proper vector tool sat installed. A hook blocks new drawing scripts that skip the tools. Heavy renders run in their own resource slice (at most 3 of the 4 cores and 8 GB). On 1 December three video jobs at once had pushed the load to 57 and the kernel killed four processes.

## 16. Human gates

This is the part that matters most. I stay in charge of four things: **money, stock, signatures and anything sent to an outsider**. That is enforced in code, never by a line in a prompt.

### 16.1 Draft, then confirm

Every tool that sends to an outsider, moves money or stock, voids a document, changes a contact or bank detail, or posts a journal entry works in two calls:

1. The first call only creates a draft, stored in a draft ledger, and shows it to me.
2. The second call executes. It must carry the draft's id and my own words of confirmation, and its content must hash to exactly what was drafted.

A draft can be used once, expires after an hour, and cannot be confirmed in the first ten seconds. Every step goes into an audit log. If I edit a draft and say "send" in the same message, that counts as one confirmation of the edited version. Before a draft is shown, a figure check compares every number in it (amounts, weights, dates, document numbers) with the sources it came from, and a number with no source stops the draft. The pattern is published as open-source code in [OwnersWord](https://github.com/natthasithp/OwnersWord) (section 23). A generic approval phrase from an app card is refused for these tools: I have to type the confirmation. Signing is the one exception. A signing call needs only my order plus the Claude app's own approval prompt, because sending the signed document to the customer is confirmed separately anyway.

### 16.2 Earned autonomy: 20 in a row

A kind of action, such as replying to a customer's email or signing a credit note, can stop asking me first. It has to earn that.

```mermaid
stateDiagram-v2
  [*] --> Counting
  Counting --> Counting: approved unchanged (streak +1)
  Counting --> Counting: edited or discarded (streak = 0)
  Counting --> Auto: 20 clean in a row
  Auto --> Auto: runs, 1 in 5 still shown to me
  Auto --> Counting: any edit or discard
  Auto --> Off: I switch it off
  Off --> Counting: only I can switch it back
```

- The threshold is 20 consecutive drafts approved with no change at all. One edit or discard resets the streak to zero.
- Things the system did by itself, tests and expiries are not counted. A draft replaced by a redraft counts as an edit. Decisions made within 60 seconds of each other count as one.
- Once a kind is on, one edit or discard switches it off immediately.
- While a kind is on, 1 in 5 of its actions is still sent to me, chosen by a hash of the reference, so the sample cannot be steered.
- Money and stock actions can never earn this. When one reaches 20 clean, the system only shows a card saying so.
- If I switched a kind off myself, only I can switch it back on.

The scoreboard on 15 December, for the main sending kinds:

| Kind | Decisions | Unchanged | Edited | Discarded | Current streak |
|---|---:|---:|---:|---:|---:|
| Send email | 148 | 120 | 21 | 7 | 7 |
| Reply to email | 154 | 85 | 66 | 3 | 2 |
| Send LINE message | 201 | 114 | 70 | 17 | 1 |
| Send chat draft | 142 | 83 | 49 | 10 | 1 |
| Customer LINE reply | 114 | 29 | 57 | 28 | 0 |
| Send document to customer | 66 | 20 | 22 | 24 | 0 |

None of these is on. Across 825 decisions, no general-purpose sending kind has kept a 20-in-a-row streak. Two narrower kinds did reach 20 at some point and were switched off again by a later edit. I can also switch a kind on directly by order, and a handful of routine logistics messages run that way, such as asking the carrier for a truck plate or booking a truck. Every edit is stored as a lesson that feeds the next draft.

### 16.3 Which documents the system signs

Signing works by a related but different rule. A document kind is listed in a registry together with conditions that the code checks on every single document. The kind is switched on by my order, and from then on the system signs only the documents that pass every condition. The rest wait for me. The idea: **the system may sign a document that copies a decision already made. A new decision has to earn it. A few stay with me.**

| Document | Signs itself on 15 Dec | Conditions checked on every document |
|---|:---:|---|
| Payment voucher | ✅ | The bank slip is in the system and every number on it matches exactly. The name on the slip does not decide. |
| Invoice | ✅ | Links to a signed sales order. Quantity does not exceed the order line, apart from a small tolerance backed by evidence. Every rate equals the price list on that date. |
| Delivery note | ✅ | Copied from the invoice and passes ERPNext's validation. A formula-based delivery must match its recipe within the weighing tolerance. |
| Goods receipt | ✅ | Links to a signed purchase order, comes with a weighbridge ticket, and does not exceed the open quantity plus tolerance. |
| Supplier bill | ✅ | Follows a signed goods receipt with matching quantity and price. Transport bills need message evidence. |
| Weight adjustment | ✅ | Stays within the weighing tolerance for that item and lot. |
| Quotation | paused | Every rate equals the customer's price list on the quotation date. |
| Sales order | paused | Passes ERPNext's checks against the quotation. |
| Purchase order | paused | Drafted from a signed purchase request. Supplier and price follow the last quote or order. |
| Credit note | earned (20 in a row) | Matches goods actually returned. Streak today: 4. |
| Receipt | never | I sign every receipt. |

Quotation, sales order and purchase order show "paused" because each one was switched on and then switched off by the system itself. When I cancel a document the system signed, that kind stops signing for two hours, then switches off and stays off until I turn it back on. A cancellation I mark as a business change does not count. If the cancellation history cannot be read, nothing signs.

What prints in the signature box depends on the kind of document, never on who clicked. Documents the other party books in its own accounts or may rely on later (quotation, invoice, credit note, receipt, payment reminder letters and some export papers) carry my signature. Internal and operational documents print a "prepared by the computer system" line.

Two other limits. Sending a signed document to a customer is a separate send that goes through 16.1. And no document is ever deleted: a wrong one is voided, so document numbers never skip.

### 16.4 Staff work in a chat workspace, and approve nothing

Two staff members handle the human-food side: one on customers and sales, one on receiving, weighing, delivery and quality. Since 14 December they work with the company bot in **Pumble**, a team chat workspace, which replaced an earlier set-up over email.

- They do field work and talk to customers. They tell the bot what a customer needs, send photos of weigh tickets, and report deliveries. The AI may prepare drafts of a quotation, sales order or purchase order from what they write. Every document is still decided by me.
- They approve nothing: no signing, no sending to customers, no autonomy of their own. That switch is off in code and comes back only on a new order from me.
- They see nothing of the animal-feed business, in the bot, in files or in mail. That is a code gate on every path, not a line in a prompt. They have no ERPNext account.
- The food line earns autonomy separately from feed. A food document never signs under a feed switch. It needs its own run of 20 clean documents, counted from 15 December, and money out, receipts and credit notes on the food side stay with me. The one exception is the delivery note, which follows the same rule as feed: the system fixes the data and signs it.
- Pumble itself is used as it comes. Everything of ours lives in our own code behind its standard bot API and signed webhooks.

## 17. Backups, restore drills and the 30-day handover

### 17.1 Backups

```mermaid
flowchart LR
  subgraph VM
    M[("ERPNext<br/>MariaDB")]
    P[("Postgres")]
    F["Config · volumes ·<br/>mail · git bundles"]
  end
  M -->|"WAL-G: full daily,<br/>binlogs every 15 min"| B2[("Backblaze B2")]
  P -->|"pgBackRest: WAL continuous,<br/>full weekly, incr daily"| B2
  F -->|"restic nightly<br/>7 daily · 4 weekly · 3 monthly"| B2
  M & P & F -->|"core copy daily,<br/>7 · 4 · 12"| R2[("Cloudflare R2")]
```

The VM and the company's file store both run on Oracle Cloud, so no backup is kept there: the main backups go to Backblaze B2, and a smaller core copy goes to Cloudflare R2.

- **Point in time.** Both databases can be restored to any moment, not only to last night. ERPNext keeps its last 15 full backups.
- **Everything else.** Nightly restic: a MariaDB dump, a Postgres dump of all databases, configuration, Docker volumes, the mail server's data and a git bundle of every repository, all in one restic repository on Backblaze B2. The ERPNext database (WAL-G) and Postgres (pgBackRest) point-in-time backups are on B2 too. The VM's git repositories have no outside remote by design, so these bundles are the off-site copy of the code.
- **A second provider.** A smaller daily copy of the core (databases, config, code, key document folders) goes to Cloudflare R2, so a problem with one company, Backblaze or Oracle, cannot take every copy. It stays inside R2's 10 GB free storage, so it is deliberately not everything.
- **Files leaving the VM.** One script decides where an archived file goes and deletes the local copy only after checking the remote hash.

### 17.2 Restore drills

A backup nobody has restored is a hope. On the 3rd of every month a drill restores into throwaway containers with no network and checks the result, not just the exit code:

| Step | Restores | Checks |
|---|---|---|
| A | ERPNext from the nightly dump | General ledger debits equal credits |
| B | Postgres | Ticket table is not empty |
| C | Temporal | Schema and executions are present |
| D | (documents) | Every path, folder and URL in the handover documents still exists or answers |
| E | Every git repository from its bundle | `fsck` clean, refs present |
| F/G | Point-in-time restore of both databases (added 10 December) | Row counts match live; no rows after the target time |

Results so far:

| Run | ERPNext | Postgres | Git | Result |
|---|---:|---:|---:|---|
| 21 Oct (first run, manual) | 52 s | 111 s | n/a | pass |
| 3 Nov | 52 s | 179 s | 42 s (12 repos) | pass |
| 3 Dec | 65 s | 277 s | 64 s (11 repos) | **fail** |
| 3 Dec, rerun | 70 s | 264 s | 63 s | pass |
| 10 Dec, point-in-time (manual) | 539 s | 186 s | n/a | pass |

The December failure is the useful one. Every machine part restored fine. The handover document failed: it still pointed at a login page retired a few days earlier. Someone following it in an emergency would have hit a dead end on step one. The link was removed and the rerun passed about two hours later.

### 17.3 The 30-day handover

The question is simple: what happens if I am gone for 30 days? There is one document, written in plain Thai for someone who cannot code, with a one-page technical companion. Its sections:

1. Overview of the company and the system
2. Day one: three things to do
3. How to stop the automation
4. Where to see the company's data
5. Which documents still have to go out, and which not to touch
6. Who is who: suppliers, carrier, certifier
7. Emergency access: a free password vault whose master key is on paper, in an envelope sealed with a signature across the flap
8. Accounting and tax
9. A drill log

Stopping the automation is a single switch. With it on, every outward action becomes draft-only within seconds, and nothing is sent, signed or posted.

The monthly drill checks that every path, folder and link in the document still works.

## 18. Security

Two kinds of attack matter here: someone breaking into the server, and someone's message talking an AI into doing something. The second is the more likely one for a system that reads every customer's email and LINE message, so most of the defences sit in code rather than in the model's good judgement.

### 18.1 Outsiders

- **Network.** Websites, webhooks, the Duet connector and the internal tools are reached through the Cloudflare tunnel described in section 2. Their public names point at Cloudflare, not at the server. Mail is the exception, because other mail servers have to connect directly.
- **Internal tools and the server.** Every internal web tool sits behind Cloudflare Access, and the tunnel checks the Access token a second time before passing a request on. Remote shell access to the server also goes through the tunnel, behind its own Access policy.
- **Sign-in.** One login covers everything: the person's company mailbox and password, checked by Cloudflare Access with the mail server as the identity provider. My admin apps also accept a one-time code sent by email as a fallback.
- **Incoming messages.** LINE webhooks are checked against the sender's signature before anything is stored. The Duet connector needs a per-user token, and each identity has its own list of allowed tools.

### 18.2 Passwords, keys and tokens

- They are kept in files on the server that git ignores, or mounted read-only into the one container that needs them. They never go into code, notes, the shared memory or a prompt sent to a model.
- Every commit is scanned for secrets twice with gitleaks: by a hook before the commit is made, and again in CI on every push.
- The emergency copy is the free password vault with its master key sealed on paper (section 17.3).

### 18.3 What the AI can and cannot touch

- **It can read** documents, mail, chat history and the knowledge vault through the company tools.
- **It writes only through tools with gates in code.** Anything that sends to an outsider, moves money or stock, voids a document or changes a contact or bank detail starts as a draft and runs only after my own confirmation (section 16.1). Signing follows the rules in section 16.3.
- **It cannot** change ERPNext's code or schema, delete a business document (a wrong document is voided so numbering never skips), or send private or customer data to a model provider that trains on it.
- **Text from outsiders is data, not instructions.** A message flagged as carrying hidden instructions locks confirmations for 30 minutes.
- **A drill on every deploy.** Attack messages are fed through every path that outsider text travels, assuming the model is fooled every time, and the drill counts how many reach a send, sign or money tool without a real order from me. When the gates were added in October 2026 the count went from 27 of 51 to 0 of 51. A deploy fails if it is ever above zero.
- **A kill switch** turns every outward action into a draft within seconds (section 17.3).

### 18.4 The rulebook for the AIs, and the hooks that enforce it

Every AI on the system reads from the same rules, kept in layers so each rule has one home:

| Layer | What it holds | Size on 20 December |
|---|---|---|
| **Core rules** | The laws: the human floor, the company facts, who may sign what, what never to do. One file, versioned, loaded into every session. Its master copy is in the file store, and the other copies are synced from it. | Version 3.53, 120 lines |
| **Playbooks** | Procedures: how to issue a sales document, draft a LINE reply, close system work, handle an emergency | 16, also served as MCP skills (section 8.2) |
| **Path rules** | Engineering rules that load only when a matching file is opened: Python, shell scripts, Docker and deploy, git commits, secrets, checks, test lanes, tools first | 8 |
| **Project files** | One instruction file per repository for AI coding agents | 7 |
| **Shared memory** | Agreements and lessons (section 6) | 953 notes at the top of Code's notebook alone |

A rule written only in a prompt gets ignored on a busy day. So where a mistake repeated, the rule moved into code. Claude Code sessions on the server run 15 hook commands across 7 hook events. Some examples:

- **Wait guard.** Blocks a session from looping forever while waiting on something. Before it, three such loops were found, the oldest five days old.
- **Owner-confirm guard.** Stops the AI from typing my confirmation words itself on a send, sign, money or stock action.
- **Closeout.** Stops a chat ending without saying what is still open. It was built after I had to ask "what's left?" in 106 of 388 chats.
- **Database names.** When a query guesses a wrong table or column name, the real names are shown at once. In a 14-day sample, 64 of 851 direct queries had guessed wrong.
- **Draft lane, tool first and memory guard.** These block a script that would create outbound drafts without the right label, new drawing code where an installed tool exists, and edits that would push the memory index past the size Claude Code loads.
- **Compact carry.** When a long session is compacted, a hook reads the owner's messages and the deploys run straight from the transcript and adds them to the summary, so a model's summary cannot quietly drop an order.

Two further checks keep the written rules honest. A daily drift check flags any rule file that still talks about something retired as if it were alive. The trigger was an instruction file telling AIs to alert a chat channel removed a month earlier. A deploy gate fails if code calls a retired channel.

## 19. Testing before changes go live

- **One deploy script with gates.** Code for the core services goes live only through one deploy script. It refuses to start while the working tree has uncommitted changes, builds the images from the commit, and runs the full self-test suite in a throwaway container before touching anything in production. The last passing deploy on 20 December ran **7,187 self-test checks and 461 tray checks with no failures** and took about 13 minutes (27 on 15 December): a fast pre-check of compile errors and wiring now runs before the build, and the end-to-end lanes run in parallel copies. The pass floor is the previous passing count minus two, so a check cannot quietly disappear.
- **A lock against collisions.** Two deploys that overlapped in July 2026 swapped the containers twice in the middle of a scheduled job. Each deploy script now takes a file lock (`flock`) first. A second deploy waits in a queue or exits; it never runs alongside. The lock belongs to the running process, so a crash releases it and cannot leave a stale lock behind.
- **CI on every push.** Every push to the local Forgejo server runs the checks that need no live production, in a runner with no internet and no Docker access, plus the gitleaks scan. From 8 to 15 December there were 148 runs: 133 passed and 15 failed. Since 24 November a commit that passes CI deploys itself through the same deploy script.
- **What the gates stopped.** From 8 to 15 December the deploy script recorded 34 passing deploys and 33 that a failing check stopped. It also refused 62 attempts at the door because another session had uncommitted files (most were automatic retries every 20 minutes), and skipped 21 as already live.
- **A failing test first.** A bug fix starts with a test that reproduces the bug and fails. The code is then fixed until that test passes, without editing the test.
- **A second pair of eyes.** Before a change is called done, a separate verifier agent checks it in a fresh context and only reports. It never edits. If the verifier cannot run, for example because of a usage limit, the ticket stays open until it can. That rule came after a ticket was closed on the maker's own check and the late re-check found three gaps.

### 19.1 The nightly business test

Thousands of structural checks can be green while an invoice still cannot go out. So every night a separate test walks real business work end to end, through the real code, on copies of everything:

- The ERPNext database and Postgres are copied into throwaway databases with their own app container. LINE, email and file uploads are replaced by recorders. Temporal is off in the copy, and the network is limited to an allow list. After the run, a leak check searches the live system for the run's tag to prove nothing escaped.
- It walks the sales chain (quotation to receipt, with the organic certificate), the purchase chain (order, goods receipt with lot, supplier bill, payment voucher), partial payments, credit notes, the 1% withholding tax, corrections and voids, stock and contract mixing, LINE and email intake, the drop inbox, the approval desk, self-signing across 11 document kinds, PDFs of every document type, and report totals checked against the books.
- A registry must list every tool that writes and every kind of Temporal job, either as a lane in this test or as "not yet" with a reason. A new write path cannot slip in untested without someone writing down why.
- It runs at 01:05 Thai time as a Temporal job (58 runs by 15 December; Temporal keeps the last 18, from 2 to 20 December, and 5 of them passed every lane). Since 16 December it runs in three parallel copies. The run that night passed 28 of 28 lanes in about half an hour, down from about an hour run one after another. The lanes that need a large model (LINE and email) take turns, one each Monday, inside an API budget I capped at USD 1 a month.
- On its first rounds it caught real faults the other checks had missed. A delivery note could not be signed because the lot picker ignored stock reservations, and a document drafted from email lost its document number.

### 19.2 Keeping everything up to date by itself

The rule: **anything that has a version must have an updater.** Seven nightly updaters cover the whole server, between about 00:30 and 05:30 Thai time:

| Updater | Covers |
|---|---|
| Third-party images | Container images from outside, pinned by digest |
| Own images | Images the company builds, their Python packages, outside skills, the website's packages |
| Job images | Small self-built images that have no deploy script of their own |
| Host | Tools on the server itself (Docker engine, backup and security tools, document tools, Python environments). Ubuntu packages are left to unattended upgrades. |
| Local models | Models running on the server |
| Temporal | The workflow server, one minor version per night, plus renewal of its certificates |
| ERPNext | ERPNext and Frappe, inside the current major version only |

- New versions are found by Renovate, which opens a pull request on the infrastructure repository. An updater applies it only after that pull request's CI has passed.
- Every updater can roll back. A new job image runs as a candidate beside the old one until it passes its checks and a 60-second stability test. A Docker engine update must bring every previously healthy container back within five minutes. An ERPNext update is first rehearsed on a copy of the real database in an isolated container with no internet. It then swaps in with the old image labelled for rollback and a fresh database backup, and is checked afterwards (containers healthy, version right, row counts not lower, invoices and organic certificates still render). Downtime is about five minutes around 04:00.
- Some changes stay with me: a new major version of ERPNext or Temporal, a major version of an image that holds data, and the embedding model (changing it means re-embedding the whole vault).
- Since 8 December the nightly run also tries new major versions of the Python libraries, but a trial counts only if the checks actually exercise that library. That rule came after a major upgrade of the crash-reporting library passed every check while crash capture stayed silently broken for two weeks, because no check used it. On the first trial a PDF library's new major was refused because PDF rendering broke.
- Something with a version but no updater is caught. A guard lists any self-built image or binary that no updater owns, and the morning tray shows it until it is registered. Outside skills that changed upstream are held for me rather than overwritten, because they carry local edits.
- When an update fails, the live version stays untouched and the failure goes to the error tracker. On 16 December, for example, several image updates were waiting because their pull requests' CI was red.

## 20. Costs

| Item | Monthly cost | Source |
|---|---|---|
| Server: 4 cores, 24 GB, ARM | USD 0 (cloud free tier) | Shape measured; free-tier status from a note |
| Claude Max subscription for interactive use (Duet and Claude Code) | USD 100 | My plan |
| AI API usage by the automations | **USD 107.68** in November (71,624 calls); USD 36.53 for 1–15 December | Measured from the model gateway's spend log, priced per token |
| Image generation | USD 2.79 in December | Measured from the spend ledger |
| Backup storage on Backblaze B2 | about USD 1–3 | Estimate from storage notes; the Cloudflare R2 copy is in the Cloudflare row |
| ERPNext, Temporal, mail server, monitoring, search | USD 0 | Open source, self-hosted |
| Cloudflare: tunnel, Access, DNS, R2, Workers AI, Browser Rendering | USD 0 | Free allowances; R2 usage measured. Annual domain renewals not included |

Of November's API spend, about USD 79 went to Claude Sonnet and USD 29 to Claude Haiku. Everything else came to under USD 0.30. Bots in the system use an API key only, never the interactive subscription, in line with Anthropic's consumer terms. Private and customer data goes only to providers that do not train on it, and a deploy gate checks that.

The cash cost is small. The real cost is my time, covered in the next section.

## 21. Lessons

### 21.1 Overbuilding

When an AI writes the code, building feels free, so it gets built. On 20 December:

| Measure | Value |
|---|---:|
| Python in the main repository | 333,023 lines in 855 files (79,751 of them tests) |
| Python in the scripts repository | 91,609 lines |
| Commits to the main repository in the last 8 weeks | 1,585 |
| Scheduled jobs | 118 (3 paused) |
| Tools registered for the AI | 164 |
| Daily tray checks | 113 |
| Long-lived containers | 49 |

A business that changes slowly does not need 1,585 commits in eight weeks. A solo founder renting a dozen SaaS tools would never get here: the bills and the vendors would say no first. With an AI builder that never gets tired, nothing says no except me.

The countermeasure is a rule: **cut before adding.** A new scheduled job, tray check, AI tool or alert channel can only be added after retiring one in the same pile that carried no real work for 30 days. The first review, in October, looked at 119 jobs, 119 tray checks and 115 tools. It retired 3 jobs, 7 orphaned schedules, 3 tray checks and 6 tools. That is a start, and a small one. The next review is due in January.

### 21.2 Alert channel churn

Over about six months the way the system reached me changed again and again. Retired channels, roughly in order: Matrix, Rocket.Chat, Mattermost, Telegram, ntfy, Zoho Cliq, Pushover, browser Web Push, a self-built dashboard with a voice assistant, Slack, and a self-hosted Matrix stack with one chat room per story. That makes eleven. Each switch made sense on the day. Together they cost weeks, and each one left code to remove and habits to relearn. A small gate now blocks any route back to a retired channel.

What stuck is deliberately boring: one line on the phone, one app to work in, email as the fallback. The lesson is to pick one place for alerts and stay there.

A related lesson: a check that says every container is healthy tells you nothing about whether an invoice can go out. The system now runs a nightly end-to-end business test and judges health by a business report, not by green containers.

### 21.3 Measured hours

Claims of being faster with AI are usually a feeling, and the feeling can be wrong. A 2025 METR study found experienced developers 19% slower with AI tools while believing they were 20% faster. So the system counts my hours itself:

- Only messages I typed count. Scheduled and automatic sessions do not.
- Each message runs until my next message or until the AI finishes answering, with a 15-minute cap.
- Several chats open at once count as one clock.
- Each chat is classed as **business** (customers, suppliers, documents, money) or **system** (code, tools, fixes). A tie counts as system, so the business number is never flattered.

| Period (full weeks) | Hours / week | Business | System |
|---|---:|---:|---:|
| First 4 weeks (28 Sep – 25 Oct) | 58.4 | 10.0 h (17%) | 48.3 h (83%) |
| Latest 4 weeks (16 Nov – 13 Dec) | 59.5 | 14.6 h (25%) | 44.9 h (75%) |
| Busiest week (30 Nov) | 80.1 | 25.2 h | 54.9 h |

Paperwork is clearly faster: a quotation or invoice is now a sentence and a signature. But for every hour spent running the company, about three go into looking after the machine that runs it. That is the overbuilding lesson again, in hours. The business share is rising. The target is system hours falling much further.

One limit: the counter reads Claude Code session logs. Since I moved day-to-day work into the Claude app on 13 December, that work is not yet counted, so the newest weeks undercount business time.

### 21.4 Smaller lessons

- **Autonomy has to be earned with numbers, and the rule has to live in code.** People turn on auto-approve once they are used to a tool. A threshold in code does not get waved through on a busy day.
- **Rent before you build.** Build only where the business is unusual. Here that means invoicing by weight, organic lot tracing over five years, and LINE.
- **Prove it before calling it done.** A change counts as done when an end-to-end result shows it working and a separate verifier session, which did not make the change, agrees. An exit code of 0 is not proof.
- **An empty result is not "no data".** Read the success flag before the rows.
- **Write the "if I'm gone for 30 days" document before writing more code.**

## 22. If you want to build something like this

1. Put one system of record in the middle and let the AI write to it only through tools.
2. Keep a person on money, stock, signatures and outside messages, and enforce it in code.
3. Make every outward action a draft first, and bind the confirmation to the exact draft.
4. Let autonomy be earned per kind of action, with a public scoreboard, and lost on the first mistake.
5. Use one channel for alerts, with levels decided by code.
6. Restore your backups every month and check the business content, not the exit code.
7. Measure your own hours.
8. Let the AI on your phone hand a well-defined job to an agent on the server, get the answer back as a short packet, and rate it, so you can see where the agent falls short before building more.

## 23. Open-source parts: OwnersWord, OwnersAsk and MailThread

Some patterns in this system are general enough to share. They have been rewritten as small, generic code with no company data and published as their own repositories, all under the MIT licence.

**[OwnersWord](https://github.com/natthasithp/OwnersWord)** (`pip install ownersword`, first published 20 December 2026): guardrails that keep AI agents from acting without the owner's own word. It holds the send gate from section 16.1, the record-then-replay bridge from section 3, Claude Code guard hooks and a test suite, standard library only. Version 0.2.0 adds four hooks to the first five: `context_handoff` (past a context-size threshold, the agent writes a hand-off note and suggests a fresh session), `tool_first` (a script for a job that an installed tool already does is denied unless it says why the tool fails), `done_needs_proof` (a final "done" after code changed, with nothing run to check it, is blocked once) and `dead_dependency_guard` (code or commands that bring back a retired host, library or command are denied, with what to use instead).

**[OwnersAsk](https://github.com/natthasithp/OwnersAsk)** (`pip install ownersask`): an expensive agent hands a whole task to a cheaper model and gets back one small, capped packet with the answer, the missing facts, how sure the worker is and any drafts. The worker has no tools, so every draft comes back marked as not executed, and the daily dollar cap is LiteLLM's own per-key budget. Each result can be rated good or poor, and a weekly report shows which task types need a better route. It is the hand-off from lesson 8 above.

**[MailThread](https://github.com/natthasithp/MailThread)**: a self-hosted mail app for the browser and the phone home screen that shows mail as one chat per person, over ordinary JMAP, IMAP or POP3 accounts. Docker image: `ghcr.io/natthasithp/mailthread:0.9.0`.

---

*Pongpetch Corporation Company Limited · Driving the Organic Industry · info@pongpetch.com*

*This document describes a working system as of 20 December 2026. It contains no code, credentials, hostnames or customer data.*
