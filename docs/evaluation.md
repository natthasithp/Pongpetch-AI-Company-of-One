# Evaluation

[Back to the main page](../README.md)

## Scope of the evaluation

This page reports operating cost and operator time and lists the design principles derived from operation. Results on other properties are documented with their subject:

| Property | Page |
|---|---|
| Resistance to prompt injection | [Security model](security.md#injection-test) |
| Retrieval quality | [Memory](memory.md#retrieval) |
| Nightly tests | [Testing and updates](testing-and-updates.md#nightly-tests) |
| Recoverability | [Backup and recovery](backups.md#restore-drills) |

## Cost

The server runs in a free tier. ERPNext, Temporal, the mail server, search and monitoring are open-source software on that server. Paid services are a Claude subscription for interactive work, the Claude API for automated
jobs, image generation, and backup storage.

Distribution of model usage in the two weeks up to 30 December 2026:

| Model | Share of calls | Share of API cost |
|---|---:|---:|
| Claude Haiku | 27% | 10% |
| DeepSeek Flash | 24% | 0% |
| Gemini Flash-Lite | 17% | under 1% |
| bge-m3 (embeddings) | 9% | 0% |
| Claude Sonnet | 7% | 67% |
| Claude Opus | 2% | 23% |
| All others | 13% | 0% |

Most of the API cost is caused by a small share of the calls. Claude Opus was not used in daily operation in this period; its calls were comparisons and tests.

## Operator time

**Method.** Time is derived from the messages typed by the owner in Claude Code. A message is counted until the next message or until the model has finished, up to a maximum of 15 minutes. Concurrent conversations are counted once. A
conversation that concerns business and system in equal parts is counted as system work.

| Period in 2026 | Hours per week | Business | System |
|---|---:|---:|---:|
| 28 September to 25 October | 58.4 | 10.0 | 48.3 |
| 16 November to 13 December | 59.5 | 14.6 | 44.9 |

For each hour of business work, about three to five hours were spent on the system.

**Validity.** The measurement covers Claude Code only. Since 13 December most daily work takes place in the Claude app, so later weeks are not comparable and are not reported.

## Not measured

| Property | Status |
|---|---|
| Quality of delegated tasks (`vm_ask`) | a few dozen tasks, insufficient for a statement |
| Monthly model comparison | first complete run scheduled for January 2027 |
| Effect of the improvement cycle | no measured effect available |
| Classification of real recordings | not measured |
| Automatic major updates of ERPNext, Temporal, Postgres and the mail server | none has occurred |
| Replay of past documents for repairs | no repair released through it yet |
| Recurring business checks | in operation since 27 December 2026, no measured result |

## Design principles

| Principle | Rationale |
|---|---|
| One system of record, written by models only through tools | gates apply to every write |
| Human authorization for payments, stock, signatures and messages to third parties, enforced in code | instructions in a prompt are not followed reliably |
| Every external action is first a draft, and an order refers to exactly that draft | prevents execution of content that was not reviewed |
| Autonomy is granted per action type by a numeric threshold and revoked at the first modification | users tend to enable automatic approval as they become accustomed to a tool |
| Accepted orders are defined by an allowlist | refusals and conditions have an unlimited number of phrasings |
| The success flag of a query is evaluated before its rows | an empty result does not imply absence of data |
| Library calls are counted before a test result is used to accept an upgrade | a passed test is evidence only for the code it executes |
| Business processes are tested end to end | the state of a container gives no information about the correctness of an invoice |
| One notification channel, one application, email as fallback | every additional channel adds code and maintenance |
| Every automated task has a termination condition | models continue checking and refining after the goal has been reached |
| Backups are restored monthly and verified by content | an exit code does not prove that data is usable |
| Every published figure states what it counts | figures without a definition can include test data |
| Existing tools are preferred over new code | generated code accumulates faster than it can be justified by use |
