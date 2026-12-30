# Running a company of one with AI

How one person runs a trading company in Thailand with an AI system on one server: how it is built, what it may do alone, and what went wrong.

I own Pongpetch Corporation Company Limited. We sell animal feed and human food, conventional and organic, and buy for each order instead of keeping stock. Two colleagues
look after food customers in the field. The office is me: quotations, invoices, delivery notes, purchases, mail and chat in two languages, organic
certificates, accounts. That is too much paper for one person, and a wrong invoice or a message to the wrong customer costs more than a late one.

So the system prepares nearly everything, and code decides what it may finish. Money, stock, signatures and messages to outsiders wait for my order,
except for the kinds I have opened, and those are checked on every document.

This repository is documentation. There is no code in it. The parts that are useful to others are [published as packages](#the-owners-packages).

## What it does

- Reads messages from customers and suppliers as they come in, looks up what belongs to them, and drafts the reply and the documents.
- Makes the documents from quotation to receipt and from purchase order to payment, and signs six kinds of them after checking each against the one before.
- Keeps every organic lot traceable from the supplier's certificate to the delivery.
- Writes, checks and publishes the weekly posts.
- Watches itself: tests at night, repairs, updates, backups and a monthly restore.

It does not decide prices, look for new customers or close a deal.

## Example

A customer asks on LINE for the same goods as last time. The names and the case are made up.

1. The message is stored, and the agent reads the last order, the price list and the open documents.
2. It records a sales order and a reply. The delivery date is missing, so the reply asks for it.
3. My phone shows one line. I open the app, change a word and order it to go out.
4. When the customer has confirmed and I have signed the sales order, the system makes the invoice. Its prices must be those of the price list and its
   quantities within the order. Then it signs.
5. The delivery note is copied from the invoice, and the lot is filled in.
6. The mail with the documents is a draft again until I order it.

## How it works

```mermaid
flowchart LR
  C["Customers and suppliers<br/>LINE · email"] --> T["Temporal<br/>one workflow per sender"]
  T --> EA["Event agent<br/>reads live, records writes"]
  EA --> API["Tools<br/>gates in code"]
  API <--> ERP[("ERPNext<br/>documents, prices, stock")]
  API <--> OPA["Open Policy Agent<br/>may this be signed?"]
  API <--> V[("Shared notes")]
  API --> P["One line on my phone"] --> D["Claude app<br/>I look and order"]
  D --> API
  D --> CC["Claude Code<br/>on the server"]
  CC --> API
```

| Page | What is in it |
|---|---|
| [Architecture](docs/architecture.md) | the programs on the server and the way in from the internet |
| [From a message to a finished draft](docs/messages.md) | LINE, email, what reaches my phone, morning checks, weekly posts |
| [Voice recordings](docs/pocket.md) | recordings from a Pocket recorder |
| [The app, the server and the tools](docs/app-and-server.md) | Claude app, Claude Code, MCP server, tickets |
| [What the system may do by itself](docs/approvals.md) | drafts, orders, earned rights, which documents it signs |
| [Documents, lots, tax documents and files](docs/documents.md) | document chains, invoicing by weight, organic lots, e-Tax |
| [Memory and reading](docs/memory.md) | shared notes, and what the system reads at night |
| [Which model does which job](docs/models.md) | tiers, backups, data rules, tests of models |
| [Security](docs/security.md) | text that gives orders, keys, personal data |
| [Tests, repairs and updates](docs/testing-and-updates.md) | before a change goes live, at night, every week |
| [Backups and handover](docs/backups.md) | copies, restore drills, what happens when I am gone |
| [Costs, hours and lessons](docs/lessons.md) | what is paid for, my hours, what I would do differently |

## Limits

- **It costs time.** In the last weeks we could measure, about three of every four hours I worked went into the system ([hours](docs/lessons.md#hours)).
- **It is built for one owner.** Every gate ends with one person. A team would need rights and roles that are not there.
- **It is one server.** When it is down, nothing is worked on until it is back.
- **Its code is far bigger than a company of this size needs.** We are taking parts out where a ready-made tool does the job.
- **These pages rest on our own records**: the code, the logs and the tests of this system.

## Measured

Counted on 30 December 2026:

| | |
|---|---:|
| containers | 47 |
| jobs on a schedule | 111 |
| tools the AIs can call | 165 |
| checks in the last full night of tests that passed | 10,900 |
| lines of Python in our two largest repositories, tests included | 590,000 |

The last two are rounded down. Other pages give the date next to their numbers.

## How these pages stay true

Every Sunday, and after each release of a package, a job counts these numbers again. When a thing the pages describe changes, such as the documents the system
may sign or a program that came or went, a Claude Code session reads the code and rewrites the sentences that are wrong. Dead links, a figure without a source,
or a name, address or key on a page stop the update. I read the first edition; later updates go out without me.

## The Owners packages

Each one installs and works on its own.

- [OwnersAsk](https://github.com/natthasithp/OwnersAsk): hands a whole task to a cheaper model and returns one small packet
- [OwnersEdit](https://github.com/natthasithp/OwnersEdit): picks which past edits the next AI draft may see
- [OwnersFix](https://github.com/natthasithp/OwnersFix): checks a fix an AI made by itself before it goes in
- [OwnersMask](https://github.com/natthasithp/OwnersMask): turns a database dump into a copy with made-up people in it
- [OwnersNumbers](https://github.com/natthasithp/OwnersNumbers): checks that every figure in a text stands in its sources
- [OwnersRead](https://github.com/natthasithp/OwnersRead): turns books and documents into checked, searchable notes
- [OwnersSecret](https://github.com/natthasithp/OwnersSecret): hides secret values in what an AI coding agent reads back
- [OwnersTrace](https://github.com/natthasithp/OwnersTrace): counts the library functions your tests really call
- [OwnersUpdate](https://github.com/natthasithp/OwnersUpdate): updates a Docker Compose service, and rolls it back with its data when the check fails
- [OwnersWord](https://github.com/natthasithp/OwnersWord): lets an AI agent act only on an order the owner typed

We run all ten in this system; the page of each package says where. [MailThread](https://github.com/natthasithp/MailThread), a mail app that shows mail as chats, is
also ours, but our own webmail is another program.
