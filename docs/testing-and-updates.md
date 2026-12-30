# Tests, repairs and updates

[Back to the main page](../README.md)

## Before a change goes live

One script puts code live. It refuses to start with uncommitted files, builds from the commit, runs the tests in a throw-away container and only then exchanges the
running one. A file lock keeps two deploys from running at the same time. By day it picks the tests that belong to the change; the full round runs at night.

## At night

- **All tests** run on GitHub's machines, on a copy of the code without its history and with made-up names. If the scan of that copy finds anything real,
  nothing is uploaded and the night counts as failed.
- **Real work, end to end.** Another test walks business work through the real code on copies of the databases: quotation to receipt, order to payment,
  partial payments, credit notes, corrections, stock, tax. Mail and chat are replaced by recorders.
- **Do the tests notice a mistake?** Changed code for money, stock, signing and sending is made wrong on purpose. Where no test turns red, one is
  missing.

A night is not always green. On 28 December 2026 the full round passed. On 29 December the scan refused the upload, so it did not run, and two of the
27 business walks failed.

## Repairs without me

When a night, a job or a program fails, a Claude Code session is started to repair it. [OwnersFix](https://github.com/natthasithp/OwnersFix) judges the repair: old tests may
only be added to, and named files need a person.

- An ordinary repair goes live by itself once it passed.
- A repair of money, stock or document code must also give the same result for past documents, made again on a copy.
- A repair of signing, sending or permissions waits. I read a short summary in the app and type one line, and a program without AI puts it live.

## Updates

| What | How |
|---|---|
| Ready-made programs in containers | [OwnersUpdate](https://github.com/natthasithp/OwnersUpdate): finds the version, copies the data, updates, checks, goes back if needed |
| ERPNext | tried on a copy of the real database first. A new major must be 30 days old, migrate twice on the copy and go back once |
| Our own images and small job images | rebuilt with new libraries, tested, then exchanged |
| Tools on the server, local models, Python packages | an updater for each kind |

A new major of a Python library counts as tested only when the tests really call it, which [OwnersTrace](https://github.com/natthasithp/OwnersTrace) counts. I can hold
a program at its version, and a guard reports every container that no updater looks after.

## Weekly rounds

Every weekday a Claude Code session looks for one thing to improve. The records of the system pick it: what costs the most time. A change has to be measured as
better than what was there before, and it is counted again after four weeks. A change that fails its proof goes back by itself.

We started this at the end of December 2026. The first rounds ended with "nothing to change" or with a proposal for me, so there is no result to show yet.

New versions of our open-source packages go out the same way, first as a trial that runs here.

## Limits

- Green tests say that what they look at works, nothing more.
- New majors of ERPNext and Temporal are allowed to update themselves, but none has come since the rule was made.
