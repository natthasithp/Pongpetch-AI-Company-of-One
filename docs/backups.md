# Backups and handover

[Back to the main page](../README.md)

```mermaid
flowchart LR
  subgraph VM
    M[("ERPNext<br/>MariaDB")]
    P[("Postgres")]
    F["Settings · volumes ·<br/>mail · git"]
  end
  M -->|"WAL-G: full daily,<br/>changes every 15 min"| O1[("Outside backup")]
  P -->|"pgBackRest: full weekly,<br/>incremental daily"| O1
  F -->|"restic every night<br/>7 daily · 4 weekly · 3 monthly"| O1
  M & P & F -->|"the core, every day<br/>7 · 4 · 12"| O2[("Second outside backup")]
```

The server and the file store are at one provider, so no backup is kept there. The main backups go to a second company and a smaller copy of the core to a
third one.

## Restore drills

On the 3rd of every month a drill restores into throw-away containers without a network, and looks at the content, not only at the exit code.

| Restored | Looked at |
|---|---|
| ERPNext | do debits equal credits in the ledger |
| Postgres | are the tickets there |
| Temporal | schema and runs are there |
| Mail | the mail server's data |
| Every git repository | complete, with its branches |
| Both databases to a point in time | row counts match, and nothing is later than that point |
| The handover document | every path and link in it still exists |

| Run | Result |
|---|---|
| 21 October 2026 | pass |
| 3 November 2026 | pass |
| 3 December 2026 | failed, then passed the same day |
| 26 December 2026 | failed, then passed the same day |

On 3 December every machine part came back. The handover document failed: it pointed to a login page that had been retired days before. In an emergency that
would have been a dead end at the first step. On 26 December the point-in-time restore of ERPNext failed at first.

## If I am gone for 30 days

One document says what to do, written in plain Thai for somebody who cannot code. It covers the first day, how to stop the automation, where the company's data is,
which papers still have to go out, who is who, emergency access, and accounting. Stopping is a single switch: every action towards the outside then becomes a
draft.
