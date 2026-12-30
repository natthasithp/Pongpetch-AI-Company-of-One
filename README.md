# Company-of-One: an approval-gated AI operations system for a small trading company

## Abstract

Company-of-One is the operations system of Pongpetch Corporation Company Limited, a trading company in Thailand in which one person performs all office functions.
Language models read incoming messages, prepare replies and business documents, and maintain the system itself. Deterministic code and a policy engine decide which of the
prepared actions may be executed. Payments, stock movements, signatures and messages to third parties require an order typed by the owner. Exceptions are defined per
action type; the conditions for documents are verified on every document. The system runs on a single server, uses ERPNext as the system of record and Temporal for durable execution, and
exposes its functions to models through one gated tool dispatcher. This repository documents the architecture, the control model, the security model, the evaluation and
the known limitations. It contains no source code; reusable components are [published as separate packages](#the-owners-packages).

## Scope

The company sells animal feed and human food, conventional and organic, and purchases per order without holding stock. Two employees serve food customers in the field and
do not approve transactions. The design assumes that an incorrect document or a message to the wrong recipient is more costly than a delayed one.

| In scope | Out of scope |
|---|---|
| intake of LINE messages, email and files | price decisions |
| sales documents from quotation to receipt, purchase documents from order to payment | acquisition of customers |
| signing of six document types under policy control | closing of deals |
| traceability of organic lots from supplier certificate to delivery | |
| drafting, checking and publication of weekly posts and video clips | |
| recurring checks of supplier bills, purchase prices, suppliers and websites | |
| nightly tests, repairs, updates, backups and monthly restore drills | |

## Terminology

| Term | Definition |
|---|---|
| owner | the single person with approval authority |
| draft | a stored, unexecuted action with fixed arguments and a number |
| order | a text typed by the owner that authorizes one specific draft |
| gate | code that blocks an action unless its conditions are met |
| third party | any recipient outside the company |

## Architecture

```mermaid
flowchart LR
  C["Customers and suppliers<br/>LINE · email"] --> T["Temporal<br/>one workflow per sender"]
  T --> EA["Event agent<br/>executes reads, records writes"]
  EA --> API["Agents API<br/>tool dispatcher and gates"]
  API <--> ERP[("ERPNext<br/>documents, prices, stock")]
  API <--> OPA["Open Policy Agent<br/>signing policy"]
  API <--> V[("Shared memory")]
  API --> P["Push notification"] --> D["Claude app<br/>review and order"]
  D --> API
  D --> CC["Claude Code<br/>on the server"]
  CC --> API
```

All components run as containers on one ARM server, except Claude Code, which runs on the host. Every tool call
passes the dispatcher of the Agents API. Details: [Architecture](docs/architecture.md).

## Components and interfaces

| Component | Responsibility | Interface | Reference |
|---|---|---|---|
| ERPNext | system of record for documents, prices, stock and ledger | tools of the Agents API | [Documents and lots](docs/documents.md) |
| Agents API | tool dispatcher, gates, draft store | MCP over HTTP | [Interfaces](docs/app-and-server.md) |
| Temporal | scheduled jobs, one workflow per conversation | webhooks, schedules | [Message processing](docs/messages.md) |
| Event agent | processing of incoming events | read tools execute, write tools record | [Message processing](docs/messages.md) |
| Open Policy Agent | signing policy, permissions of automatic jobs | policy query per document | [Control model](docs/approvals.md) |
| LiteLLM | model gateway with fallback chains and data classes | job labels | [Model routing](docs/models.md) |
| Shared memory | decisions, handover notes, reference material | `save_context`, `get_context`, search | [Memory](docs/memory.md) |
| Recording intake | can accept recordings from a Pocket recorder | signed webhook | [Voice recordings](docs/pocket.md) |

## Control model

Every action belongs to one of three classes:

| Class | Actions | Authorization |
|---|---|---|
| Unrestricted | reading, analysis, drafting, internal records | none |
| Conditional | six signed document types, enabled routine messages, weekly posts and video clips | permission per action type; document conditions verified on every document |
| Restricted | payments, stock movements, all other signatures and messages to third parties, voiding, changes to contacts | an order by the owner |

Enforcement is implemented in code and does not depend on prompt instructions:

- **Two-phase execution.** The first call stores a draft. The second call must carry the draft number, the order and identical arguments. A draft executes at most once and
  expires after 24 hours.
- **Order verification.** The order must be typed by the owner and must refer to that draft. Content received from third parties is never accepted as an order.
- **Earned autonomy.** An action type can become conditional after 20 consecutive drafts approved without modification. A modified or discarded draft revokes the permission.
  Payments and stock movements are excluded.
- **Fail-closed policy.** If the policy engine does not answer, no document is signed.

The complete rules are in [Control model](docs/approvals.md).

## Data flow

The sequence for a repeat order received on LINE:

1. The webhook verifies the signature and stores the message. Temporal assigns it to the workflow of the sender.
2. The event agent reads the previous order, the price list and the open documents.
3. The agent records a sales order and a reply. A missing delivery date is requested in the reply, not assumed.
4. The owner receives a push notification, reviews the draft and orders its execution.
5. After the customer has confirmed and the sales order is signed by the owner, the system creates the invoice. The policy requires prices equal to the price list and quantities
   within the sales order.
6. The delivery note is derived from the invoice and the lot is assigned.
7. The email with the documents is stored as a draft and requires a separate order.

Details: [Message processing](docs/messages.md) and [Documents and lots](docs/documents.md).

## Security model

Two threats are considered: compromise of the server, and indirect prompt injection [1] through incoming messages. The second is treated as the more probable one, because the system processes
every message received from customers.

| Control | Mechanism |
|---|---|
| Separation of reading and writing | the agent that reads third-party text can record writes but cannot execute them |
| Authorization | restricted actions require an order typed by the owner |
| Secrets | encrypted at rest; masked in tool output |
| Personal data | replaced with synthetic values before code or test data leave the server |
| Model providers | private and customer text is routed only to providers that do not train on it |

Every model call is also traced at a hosted service in the EU with its full text; only keys and passwords are masked there. Details: [Security model](docs/security.md).

## Evaluation

System size, counted on 30 December 2026. The last two values are rounded down.

| Metric | Value |
|---|---:|
| containers | 47 |
| scheduled jobs | 111 |
| tools callable by models | 165 |
| checks passed in the last complete nightly test run | 10,900 |
| lines of Python in the two largest repositories, tests included | 590,000 |

Measured properties:

| Property | Method | Result |
|---|---|---|
| Resistance to prompt injection | synthetic attack messages on all paths for third-party text, with the model assumed to comply | restricted tools reached in 27 of 51 cases before the gates (October 2026), in 0 of 51 after |
| Retrieval | exact Thai phrases, rank of the correct note | first in 17 of 20 cases; previous search: 0 of 20 |
| Recoverability | monthly restore into isolated containers with content checks | 21 October and 3 November 2026: pass; 3 and 26 December 2026: failed, then passed the same day |
| Business scenarios | nightly end-to-end execution on database copies | 29 December 2026: 2 of 27 failed |
| Operator time | typed messages in Claude Code, 16 November to 13 December 2026 | 59.5 hours a week: 14.6 business, 44.9 system |

Methods, further results and properties that have not been measured are described in [Evaluation](docs/evaluation.md), [Testing and updates](docs/testing-and-updates.md) and
[Backup and recovery](docs/backups.md).

## Limitations

- **Operating effort.** In the last measured period, about three of every four hours were spent on the system and not on the business ([operator time](docs/evaluation.md#operator-time)).
- **Single approver.** Every gate ends with one person. Roles and delegated rights for a team are not implemented.
- **Single server.** There is no failover. Processing stops while the server is unavailable.
- **Code size.** The code base is far larger than a company of this size requires. Components are being replaced by existing tools where these cover the function.
- **Evidence.** All statements rest on the code, logs and tests of this system.

## Documentation

| Page | Content |
|---|---|
| [Architecture](docs/architecture.md) | components, network ingress |
| [Message processing](docs/messages.md) | LINE, email, notification levels, daily and recurring checks, posts and video clips |
| [Voice recordings](docs/pocket.md) | intake and classification of recordings from a Pocket recorder |
| [Interfaces](docs/app-and-server.md) | Claude app, Claude Code, MCP server, tickets |
| [Control model](docs/approvals.md) | drafts, orders, earned autonomy, signing policy |
| [Documents and lots](docs/documents.md) | document chains, weight-based invoicing, organic lots, e-Tax, files |
| [Memory](docs/memory.md) | shared notes and automated reading |
| [Model routing](docs/models.md) | tiers, fallback chains, data classes, model tests |
| [Security model](docs/security.md) | threats, controls, hooks |
| [Testing and updates](docs/testing-and-updates.md) | deployment, nightly tests, repair queue, updates, improvement cycle, package releases |
| [Backup and recovery](docs/backups.md) | backups, restore drills, handover |
| [Evaluation](docs/evaluation.md) | cost, operator time, design principles |

### Maintenance of this documentation

The system metrics are recounted every Sunday and after each package release. When a described property changes, such as the set of documents under automatic signing or the list of
running programs, a Claude Code session compares the pages with the code and corrects the affected sentences. Publication is blocked by dead links, by figures without a source, and by names,
addresses or keys. Updates are published without manual review.

## The Owners packages

Each one installs and works on its own.

- [OwnersAsk](https://github.com/natthasithp/OwnersAsk): delegates a task to a lower-cost model and returns one size-capped, draft-only packet
- [OwnersEdit](https://github.com/natthasithp/OwnersEdit): selects which past edits the next AI draft may use, separated by recipient
- [OwnersFix](https://github.com/natthasithp/OwnersFix): checks a fix generated by an AI agent for weakened tests and protected paths before it is merged
- [OwnersMask](https://github.com/natthasithp/OwnersMask): replaces personal data in PostgreSQL and MariaDB dumps with consistent synthetic values
- [OwnersNumbers](https://github.com/natthasithp/OwnersNumbers): verifies that every figure in a text occurs in its sources
- [OwnersRead](https://github.com/natthasithp/OwnersRead): converts books and documents into source-checked, searchable notes
- [OwnersSecret](https://github.com/natthasithp/OwnersSecret): masks secret values in the tool output of an AI coding agent
- [OwnersTrace](https://github.com/natthasithp/OwnersTrace): counts the library functions that a test run executes
- [OwnersUpdate](https://github.com/natthasithp/OwnersUpdate): updates a Docker Compose service and restores version and data when a check fails
- [OwnersWord](https://github.com/natthasithp/OwnersWord): permits agent actions only on an order typed by the owner

All ten packages are used in this system; the page of each package describes where. [MailThread](https://github.com/natthasithp/MailThread), a mail client that displays mail as conversations, is
maintained by the same author and is not part of this system.

## References

1. K. Greshake et al., [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173)
2. [Model Context Protocol, specification](https://modelcontextprotocol.io/specification)
3. [Open Policy Agent, documentation](https://www.openpolicyagent.org/docs)
4. [Temporal, workflows](https://docs.temporal.io/workflows)
5. [ERPNext, documentation](https://docs.frappe.io/erpnext)
6. [LiteLLM, documentation](https://docs.litellm.ai/)
7. [Meilisearch, documentation](https://www.meilisearch.com/docs)
8. [M3-Embedding (bge-m3)](https://arxiv.org/abs/2402.03216)
9. [Claude Code, hooks](https://code.claude.com/docs/en/hooks)
