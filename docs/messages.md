# From a message to a finished draft

[Back to the main page](../README.md)

Work comes in by LINE, which is the usual messenger for business in Thailand, by email, and as files I drop into a folder.

```mermaid
sequenceDiagram
  autonumber
  participant X as Customer
  participant W as Webhook
  participant T as Temporal
  participant A as Event agent
  participant O as Me, in the app

  X->>W: message
  W->>T: one workflow for each sender
  T->>T: waits a moment for more
  T->>A: starts the agent
  A->>A: reads ERPNext, history and notes
  A->>A: records documents and a reply, runs none of them
  A->>O: one line on the phone, one card
  O->>O: I look, change, order
```

- **LINE.** The signature is checked and the message stored. One sender has one workflow, so a burst of five messages is answered once. If Temporal does not
  answer within five seconds, a second job picks the message up.
- **Email.** The mail server reports new mail, and a run every five minutes catches what was missed. The Message-ID keeps a mail from being worked on twice.
- **The agent** gets read tools that run and write tools that only record. Tools that sign, void or pay are not offered to it at all. It has a daily limit on what it
  may cost.
- **What it recorded** runs only on my order, through the same gates as everything else ([What the system may do by itself](approvals.md)).

Recordings from a voice recorder can come in the same way ([Pocket](pocket.md)).

## What reaches my phone

The phone gets one line of text, through the open-source push server Bark. A tap opens the app at that story. If the push fails, the line goes out as an email.

| Level | Example | Phone |
|---|---|---|
| Urgent | a customer waits for an answer, something about security | rings at once, also when the phone is set to quiet |
| Needs me | a decision that is due today or tomorrow | a normal push, held from midnight to 7:00 |
| Can wait | a document to sign with no date | the morning brief |
| For information | the system finished something | no push |

Code decides the level. The agent can only say that a message needs no answer, and then the story moves to the morning brief. Every call that rings has to state
whether it needs me, and a test fails when one does not.

## The morning checks

Every morning about a hundred small checks look for things that were forgotten: an overdue invoice, a certificate that is about to expire. They use no AI. A check
that finds something opens a card and closes it when the matter is settled.

## Weekly posts

The posts for Facebook and Instagram go out without my approval. A model writes the post. Before it goes out, the system looks at text, picture and tags and
repairs what is wrong. What cannot be repaired is left out, and the morning brief says so. The check looks at the picture since October 2026, when a post about
dried grain went out with a photo of young corn.

## Limits

- The agent knows what stands in our systems. What I agreed on the phone it learns only when I tell it.
- A message judged as "needs no answer" by mistake is seen in the next morning brief, not at once.
