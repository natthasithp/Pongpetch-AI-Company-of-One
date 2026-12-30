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

A failed nightly run, job or program starts a Claude Code session that prepares a repair. [OwnersFix](https://github.com/natthasithp/OwnersFix) evaluates the repair: existing tests may only be extended, and changes to protected files
require a person.

| Area of the repair | Additional condition | Release |
|---|---|---|
| General | none | automatic after passing |
| Payments, stock, documents | identical results for past documents, recreated on a copy | automatic after passing |
| Signing, sending, permissions | review of a summary by the owner | after an order typed by the owner, executed by a program without a model |

## Updates

| Subject | Method |
|---|---|
| Third-party containers | [OwnersUpdate](https://github.com/natthasithp/OwnersUpdate): version selection, data copy, update, check, restore on failure |
| ERPNext | trial on a copy of the production database. A major version must be at least 30 days old, migrate twice on the copy and be reverted once |
| Own images and job images | rebuilt with current libraries, tested, replaced |
| Host tools, local models, Python packages | one updater per type |

A new major version of a Python library counts as tested only if the tests execute it, which is measured with [OwnersTrace](https://github.com/natthasithp/OwnersTrace). Programs can be pinned to a version. A guard reports every
container that is not covered by an updater.

## Improvement cycle

On every weekday one Claude Code session examines one possible improvement, selected from operating records by the time it consumes. A change is retained only if measurements show an improvement over the previous state, and it is measured again after
four weeks. A change whose proof fails is reverted automatically. The cycle has been in operation since the end of December 2026. The first runs ended without a change or with a proposal to the owner; no measured effect is available.

New versions of the published packages follow the same process and are first deployed on this system as release candidates.

## Limitations

- A passed test is evidence only for the behavior it exercises.
- Automatic major updates of ERPNext and Temporal are permitted, but none has occurred since the rule was introduced.
