# Backup and recovery

[Back to the main page](../README.md)

## Backup architecture

```mermaid
flowchart LR
  subgraph VM
    M[("ERPNext<br/>MariaDB")]
    P[("Postgres")]
    F["Settings · volumes ·<br/>mail · git"]
  end
  M -->|"WAL-G: full daily,<br/>changes every 15 min"| O1[("External backup")]
  P -->|"pgBackRest: full weekly,<br/>incremental daily"| O1
  F -->|"restic every night<br/>7 daily · 4 weekly · 3 monthly"| O1
  M & P & F -->|"core data, every day<br/>7 · 4 · 12"| O2[("Second external backup")]
```

The server and the file store are operated by the same provider, so no backup is stored there. The primary backups are stored with a second provider, and a reduced copy of the core data with a third.

## Restore drills

A drill runs on the third day of every month. It restores the backups into disposable containers without network access and verifies the content in addition to the exit code.

| Subject | Verification |
|---|---|
| ERPNext | debits equal credits in the ledger |
| Postgres | tickets are present |
| Temporal | schema and workflow runs are present |
| Mail | data of the mail server is present |
| Git repositories | every repository is complete, including branches |
| Point-in-time recovery of both databases | row counts match and no record is later than the target time |
| Handover document | every referenced path and link exists |

| Date | Result | Finding |
|---|---|---|
| 21 October 2026 | pass | |
| 3 November 2026 | pass | |
| 3 December 2026 | failed, then passed the same day | all technical components were restored; the handover document referenced a retired login page |
| 26 December 2026 | failed, then passed the same day | the point-in-time recovery of ERPNext failed in the first run |

## Handover

One document describes the procedure for an absence of the owner of 30 days. It is written in Thai for readers without programming knowledge and covers the first day, stopping the automation, the location of company data, outstanding
documents, contacts, emergency access and accounting. A single switch stops the automation: every action with an external effect is then stored as a draft.
