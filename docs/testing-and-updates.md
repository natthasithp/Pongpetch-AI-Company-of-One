# Testing and updates

[Back to the main page](../README.md)

## Deployment

All deployments use one script. It rejects uncommitted files, builds from the commit, runs the tests in a disposable container and replaces the running container only after they pass. A file lock serializes deployments. During
the day the script selects the tests related to the change; the complete set runs at night.

## Nightly tests

| Test | Method |
|---|---|
| Complete test set | runs on GitHub-hosted machines, on a copy of the code without history and with synthetic names. If the scan of the copy finds real data, nothing is uploaded and the run counts as failed |
| Business scenarios | end-to-end execution of the production code on database copies: quotation to receipt, order to payment, partial payments, credit notes, corrections, stock, tax. Mail and chat are replaced by recorders |
| Mutation tests | defects are introduced into changed code for money, stock, signing and sending. A defect that no test detects indicates a missing test |

Results of two consecutive nights:

| Date | Result |
|---|---|
| 28 December 2026 | the complete test set passed |
| 29 December 2026 | the complete test set did not run because the scan rejected the upload; 2 of 27 business scenarios failed |

## Automated repair

Repairs are carried out by Claude Code sessions, by day and by night. [OwnersFix](https://github.com/natthasithp/OwnersFix) evaluates each repair: existing tests may only be extended, and changes to protected files
require a person.

### Repair queue

| Property | Rule |
|---|---|
| Sources | failed nightly runs, jobs, programs and checks; faults reported as a ticket by any AI of the system that does not read third-party text |
| Order | one repair at a time. Outages first, then failed jobs and errors, then failed checks, then reported faults; older open tickets last. Urgent reported faults rank with failed jobs |
| Confirmation | a report is treated as a claim. The session reproduces or measures the fault before it changes anything; a fault that no longer exists is closed without a change |
| Recurring problems | a problem whose ticket was closed and reopened at least three times within 7 days gets one run that searches for the root cause, at most once in 30 days |
| Result | a line in the morning brief; a push notification if the repair is blocked |

### Release of a repair

| Area of the repair | Additional condition | Release |
|---|---|---|
| General | none | automatic after passing |
| Payments, stock, documents: files and functions whose tests were found sufficient | new test and replay, see below | automatic after passing |
| Payments, stock, documents: all other code | review of a summary by the owner | after an order typed by the owner, executed by a program without a model |
| Signing, sending, permissions | review of a summary by the owner | after an order typed by the owner, executed by a program without a model |

A repair of payment, stock or document code is released automatically only if all of the following conditions are met. Otherwise it waits for an order by the owner.

- The changed functions are on a fixed list. The list was derived from a test in which defects were introduced into each file and the undetected ones were counted. Functions that sign, send or decide permissions are excluded.
- The repair contains a new test that fails on the previous code and passes on the new code.
- Past documents are recreated on two disposable copies, one with the previous and one with the new code. Fields, ledger entries, stock and lots are identical, except for differences declared with their exact values before the
  first replay.
- The replay executed every changed function.

The queue for reported faults has been in operation since 29 December 2026, the replay since 30 December 2026. No repair has been released through the replay yet; in its first use in a repair, on 30 December 2026, the replay did not run to
completion and the repair was stopped. No measured result is available for either.

## Updates

| Subject | Method |
|---|---|
| Third-party containers | [OwnersUpdate](https://github.com/natthasithp/OwnersUpdate): version selection, data copy, update, check, restore on failure |
| ERPNext | trial on a copy of the production database, then update, check, restore on failure |
| Own images and job images | rebuilt with current libraries, tested, replaced |
| Host tools, local models, Python packages | one updater per type |

A new major version of a Python library counts as tested only if the tests execute it, which is measured with [OwnersTrace](https://github.com/natthasithp/OwnersTrace). Programs can be pinned to a version. A guard reports every
container that is not covered by an updater.

### Major versions

New major versions are installed automatically after a waiting period. A version that fails is not installed.

| Program | Waiting period | Trial before the update | Way back |
|---|---|---|---|
| ERPNext | 30 days | on a copy of the production database; the migration runs twice | restored on the copy in the same trial: previous database and previous version |
| Postgres, main database | 7 days, and not before the first bug-fix release (x.1) | all databases are loaded into a disposable server of the new version and compared with the originals | the new version receives a new volume; the previous volume stays unchanged for at least 14 days |
| Temporal | 14 days, also for minor versions; no minor version is skipped | complete update on a copy of its databases | previous version and database copy, restored if the check fails |
| Mail server | 7 days, also for minor versions | on a copy of its data | a forced failure on the copy must restore the previous version |
| Other containers | 7 days | on a copy where the program can run in isolation | previous image, and the data copy where the program stores data |

For ERPNext and the mail server, the way back is executed on the copy with each new major version before the production system is updated. For Postgres and Temporal it was tested in drills and is not repeated for each version. The
database and the caches of ERPNext receive only fixes of their present version line. Programs without data of the company, such as the web proxy, are updated without a trial if they cannot start in isolation.

### Scheduling

Resource-intensive automatic jobs take turns by day and by night: one at a time, in order of arrival. A shorter job may precede a longer one that would not finish before the next fixed job. Backups and other jobs with a fixed time start on time;
short jobs run immediately. A job also waits for running deployments. After three hours of waiting it runs regardless, and a daily check reports this. The rule has been in operation since 29 December 2026; its effect on load has not been
measured.

## Improvement cycle

On every weekday one Claude Code session examines one possible improvement.

| Step | Rule |
|---|---|
| Selection | a script without a model ranks the subjects by the estimated minutes per month they consume, using operating records: repairs, corrections by the owner, job and deployment times, code growth |
| Coverage | five areas (system tools, business tools, manual confirmations, own code, speed), each at least once a month, and one Owners package a week |
| Priority | repairs go first. After two reverted changes or two failed deployments within 7 days, the cycle pauses |
| Replacement of own code | an existing tool replaces own code only after a comparison with measured values: no lost test, no increase in failures, maintenance, cost or manual steps, and a clear gain in at least one of these, in passed tests or in resource use |
| Verification | a change whose proof fails is reverted automatically; the operating records are counted again after four weeks |

The following always require an order by the owner: changes to payments, stock, signing and sending to customers, paid tools, new accounts or terms, new public packages, and the replacement of a tool that holds company data.

The cycle has been in operation since the end of December 2026, the ranking by records since 30 December 2026. The first four rounds ended without a change or with a proposal to the owner; no measured effect is available.

### Code size

The goal is that the own code is smaller at the end of each week than at the beginning. Tests are counted separately and are not deleted for this purpose. The goal does not block a repair, a deployment or an ordered task. If it is missed, the
code that grew is ranked higher in the following rounds.

| Seven days up to | Change in lines, tests excluded | Result |
|---|---:|---|
| 23 December 2026 | +12,567 | before the goal was set |
| 30 December 2026 | +20,780, to 343,398 | missed |

Method: committed Python, shell, JavaScript, TypeScript and HTML files in five repositories, counted on 30 December 2026. The regular count takes place every Sunday.

## Releases of the Owners packages

A new version of an existing package is released without an order by the owner, in this sequence:

1. The tests of the version pass on GitHub.
2. A scan of the history and the built files finds no keys, names or company data.
3. The version is published as a trial version (release candidate), which package managers do not install by default.
4. This system installs the trial version and runs its regular tests. Where a package has a measurement on operating data, the result must not be worse.
5. After a second scan the same code is published as the final version. If a problem occurs, a corrected trial version follows.

A new package, the withdrawal of a package and a trial version that changes a protective function of this system beyond defined limits require an order by the owner. The procedure has been in operation since 29 December 2026.

## Limitations

- A passed test is evidence only for the behavior it exercises.
- The replay covers only functions that past documents reach. A repair of other functions waits for the owner.
- Automatic major updates of ERPNext, Temporal, Postgres and the mail server are permitted, but none has occurred since the rule was introduced.
