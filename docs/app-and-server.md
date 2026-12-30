# The app, the server and the tools between them

[Back to the main page](../README.md)

I work in the Claude app, with an assistant I call Duet. It reaches the company's tools over MCP. Orders, receivables, replies, documents and signatures are all done there.

```mermaid
flowchart TB
  B["One line on the phone"] --> D["Duet<br/>Claude app"]
  D -->|a tool is enough| DONE["Draft, my order, done"]
  D -->|one job with several steps| VA["vm_ask<br/>agent on the server"]
  VA -->|short packet with drafts| D
  D -->|code, files, long work| CC["Claude Code<br/>session on the server"]
  CC -->|report| D
```

## A job for a cheaper agent

`vm_ask` hands over one job, for example "answer this customer and prepare the quotation". The agent on the server has ten minutes and limits for cost and
turns. It gets the same tools as the event agent: reading runs, writing is only recorded. Back comes a packet of at most 3,500 characters with the answer, what it
rests on, the drafts, what is missing and how sure the agent is. Duet makes each draft again through the normal gate.

I can rate a job as good or poor. On Mondays one line of the brief says which jobs went badly. The packet, the ratings and that line come from
[OwnersAsk](https://github.com/natthasithp/OwnersAsk).

## Work on the server

For code, files and long jobs Duet opens a Claude Code session on my order. It reports in a fixed form: result, evidence, what I have to do, risks. A session that
runs on a schedule and ends with a question sends that question to Duet by itself, once.

New code can also be written in a session in Claude's cloud, at most three at a time. Only a scanned copy leaves the server, and the code comes back through the
same checks. Code that decides about signing, sending or permissions is written on the server only, and so is every deploy.

Text inside the system is English, because models read it more reliably and it takes fewer tokens. What a person reads is Thai.

## The MCP server

| Way in | Who uses it | |
|---|---|---|
| Connector | Duet, and Claude Code on the server | over HTTP with a token; each token has its own list of tools |
| Bridge | the event agent and `vm_ask` | reads run, writes are recorded |
| Three small servers | files, messages, search | only inside the server. A program that reads web pages should not hold the keys to the mail |

- **Two ways to find a tool.** About sixty tools are announced by name, among them nearly all that can do damage, so that the app shows their real name before I
  confirm. The others are found by search. Listing them all had cost about 100,000 tokens at the start of each chat.
- **One path.** A call by name and a call through the search go through the same gates.
- **The description of a tool is checked.** The sentence that says whether the first call only drafts is written by the gate itself, and a test fails when the two
  differ.
- **Playbooks.** How we do a kind of work, such as a quotation or a reply on LINE, stands in playbooks that the app loads when they fit.
- **Long jobs.** Reading a large file runs as a task that the app can ask about or stop.

In May 2026 we had split the tools over seven servers. One door with the gates behind it turned out to be easier to keep safe, and three small ones are left.

## Tickets

| Kind | Where | Why there |
|---|---|---|
| Business | ERPNext | next to the documents |
| System | Forgejo | still works when ERPNext is down; a commit can close its ticket |

One module opens and changes both. A fault that an AI finds and does not repair at once becomes a ticket, and the nightly repair takes it from there
([Tests, repairs and updates](testing-and-updates.md)).

## Limits

- `vm_ask` has run a few dozen jobs. That is too few to say how good it is.
- The app cannot read files on my computer into the company's store. They go through the inbox folder.
