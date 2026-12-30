# Message processing

[Back to the main page](../README.md)

## Overview

Input arrives through three channels: LINE, the prevalent business messenger in Thailand, email, and files placed in an inbox folder. Each event is processed by the event agent, which
produces drafts and no external effects.

```mermaid
sequenceDiagram
  autonumber
  participant X as Customer
  participant W as Webhook
  participant T as Temporal
  participant A as Event agent
  participant O as Owner

  X->>W: message
  W->>T: signal to the workflow of the sender
  T->>T: aggregation interval
  T->>A: start
  A->>A: read ERPNext, history and notes
  A->>A: record documents and reply
  A->>O: push notification and card
  O->>O: review, modify, order
```

## Input channels

| Channel | Delivery | Duplicate and loss handling |
|---|---|---|
| LINE | webhook with verified signature; the message is stored before processing | one workflow per sender, so consecutive messages are answered together. If Temporal does not answer within five seconds, a second job processes the message |
| Email | notification by the mail server | a run every five minutes collects missed mail; the Message-ID prevents repeated processing |

Recordings from a voice recorder can be accepted in the same way ([Voice recordings](pocket.md)).

## Event agent

- Read tools execute. Write tools record the intended operation and its arguments.
- Tools that sign, void or pay are not offered to the agent.
- The cost of the agent is capped per day.
- Recorded operations execute only on an order by the owner and pass the same gates as all other calls ([Control model](approvals.md)).

## Notifications

A notification is one line of text sent through the open-source push server Bark. It links to the corresponding case in the app. If the push fails, the line is sent by email.

| Level | Example | Delivery |
|---|---|---|
| Urgent | a customer awaits an answer; a security event | immediate, also when the phone is silenced |
| Action required | a decision due today or tomorrow | normal push, held from midnight to 7:00 |
| Deferred | a document to sign without a date | morning brief |
| Informational | a completed operation | no push |

The level is determined by code. The agent can only classify a message as requiring no answer, which moves the case to the morning brief. Every call that issues a notification must declare
whether action by the owner is required; a test fails if the declaration is missing.

## Daily checks

About a hundred deterministic checks run every morning and detect omissions such as overdue invoices or expiring certificates. They use no model. A check with a finding opens a card and closes it
once the condition no longer holds.

## Recurring business checks

These checks run without an order. They report findings to the owner; they send nothing and change no document.

| Check | Interval | Method | Output |
|---|---|---|---|
| Supplier bills | daily | each bill is compared with its purchase order and with the last price paid for the item | line in the morning brief if they differ |
| Purchase prices | weekly | the last price paid for main raw materials is compared with the collected market price | line in the morning brief if the difference is relevant |
| Alternative suppliers | monthly | web search for sellers of main raw materials, including an estimate of freight | card with new sellers and a draft price request |
| Findability of the websites | monthly | fixed questions to a search service and to two models without web access | card with positions and proposed page descriptions |
| AI use cases | weekly | search for one application of AI to recurring work of the company | at most one proposal in the brief on Monday; none if nothing suitable is found |

A price request is sent, a website changed and a proposal implemented only on an order by the owner. The first four checks have been in operation since 27 December 2026, and the first use case is due on 4 January 2027. No measured result is available.
The first run of the two monthly checks, on 27 December 2026, did not store its results, so the following run has no previous month for comparison.

## Posts and video clips

Posts and video clips for Facebook and Instagram are published without approval by the owner. A model writes the text. Before publication the system inspects the result and repairs defects:

| Format | Inspected | Repair |
|---|---|---|
| Picture post | text in both languages, image, tags; compared with the source, the brand rules and recent posts | text rewritten or image replaced, then inspected again |
| Video clip | one frame about every second, printed words, caption; sound, silence, black frames, length and aspect ratio are measured | caption rewritten; the clip is rebuilt with a corrected script or other footage at most twice, then inspected again |

A post or clip that cannot be repaired is omitted, and the morning brief reports the omission. Content ordered by the owner is not rewritten. Image inspection has been part of the check since October 2026, the inspection of clips since 28
December 2026. No measured result is available for clips.

## Limitations

- The agent has access only to information stored in the system. Agreements made by telephone must be entered by the owner.
- A message incorrectly classified as requiring no answer becomes visible in the next morning brief, not immediately.
- The content of the music in a video clip is not inspected.
