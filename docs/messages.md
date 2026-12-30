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

## Weekly posts

Posts for Facebook and Instagram are published without approval by the owner. A model writes the post. Before publication the system inspects text, image and tags and repairs defects. A
post that cannot be repaired is omitted, and the morning brief reports the omission. Image inspection has been part of the check since October 2026.

## Limitations

- The agent has access only to information stored in the system. Agreements made by telephone must be entered by the owner.
- A message incorrectly classified as requiring no answer becomes visible in the next morning brief, not immediately.
