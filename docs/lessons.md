# Costs, hours and lessons

[Back to the main page](../README.md)

## Costs

The server runs in a free tier, and ERPNext, Temporal, the mail server, search and monitoring are open source on that server. What is paid for: a Claude
subscription for the work I do myself, the Claude API for the automations, some pictures, and backup storage.

The expensive models do few of the calls and cause most of the API bill. In the two weeks up to 30 December 2026:

| Model | Share of the calls | Share of the API bill |
|---|---:|---:|
| Claude Haiku | 27% | 10% |
| DeepSeek Flash | 24% | 0% |
| Gemini Flash-Lite | 17% | under 1% |
| bge-m3 (vectors) | 9% | 0% |
| Claude Sonnet | 7% | 67% |
| Claude Opus | 2% | 23% |
| All others | 13% | 0% |

Opus did no daily work in these weeks; those calls were comparisons and tests.

## Hours

The system counts my hours from the messages I typed. A message runs until the next one or until the AI has finished, at most 15 minutes, and several open chats
count as one clock. A chat that is half business counts as system work.

| Period in 2026 | Hours a week | Business | System |
|---|---:|---:|---:|
| 28 September to 25 October | 58.4 | 10.0 | 48.3 |
| 16 November to 13 December | 59.5 | 14.6 | 44.9 |

Paperwork is clearly faster. But for every hour of running the company, about three went into the machine that runs it. The counter reads Claude Code only. Since
13 December most daily work happens in the Claude app, so newer weeks cannot be compared and are not shown.

## Lessons

- **Building feels free when an AI writes the code, so too much gets built.** The code has grown to a size no company of this size needs. A weekly round now looks for
  parts that a ready-made tool can replace, and counts four weeks later whether it really helped.
- **One place for alerts.** I went through ten alert channels before settling on one line on the phone, one app, and mail as the fallback. Each change made
  sense on its day, and each left code to remove.
- **Green containers say nothing about invoices.** A nightly test now walks real business work from quotation to receipt.
- **Autonomy has to be earned with numbers**, and the threshold has to stand in code. People turn on auto-approve once they are used to a tool.
- **List what counts as a yes.** People phrase refusals and conditions in endless ways. A short list of accepted words is safer than a long list of
  forbidden ones.
- **An empty answer is not "no data".** Read the success flag before the rows.
- **A green test proves only what it calls.** Count the calls before you trust it with an upgrade.
- **Say what a number counts.** An older version of this page gave a number of drafts that was mostly rows from our own tests.
- **Do not describe a thing as in use before it was used.** An older version of this page did that too.
- **Give every job a stopping point.** Without one, an AI goes on checking and polishing long after the goal is met.
- **Write the 30-day document before you write more code.**

## If you want to build something like this

1. Put one system of record in the middle, and let the AI write to it only through tools.
2. Keep a person on money, stock, signatures and messages to outsiders, and enforce it in code.
3. Make every action towards the outside a draft first, and tie the order to that exact draft.
4. Let autonomy be earned for one kind of action at a time, and lost on the first mistake.
5. Restore your backups every month and look at the content.
6. Measure your own hours.
