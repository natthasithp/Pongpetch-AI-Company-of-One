# Security model

[Back to the main page](../README.md)

## Threat model

| Threat | Assessment |
|---|---|
| Indirect prompt injection: text in a message causes a model to perform an action | more probable, because the system processes every email and chat message from customers |
| Compromise of the server | less probable; see [Limitations](#limitations) |

The controls are implemented predominantly in code and do not rely on the judgment of a model.

### Assumptions

- The server and the accounts of the owner are not under the control of an attacker.
- A model may follow any instruction contained in the text it reads.
- AI providers and the tracing service handle data according to their terms.

### Guarantees

Under these assumptions, the design provides the following properties:

- Text from a third party cannot authorize an action that requires an order.
- An order authorizes one draft with fixed arguments. The draft executes at most once and expires after 24 hours.
- Payments and stock movements cannot obtain permission through earned autonomy.
- No document is signed automatically without a decision of the policy engine.

### Residual capabilities of an attacker

| Position of the attacker | Possible effect |
|---|---|
| sender of a message | can influence the content of a draft; detection then depends on the automatic checks and the review by the owner |
| access to an AI provider or the tracing service | can read the text of model calls |
| control of the server | can bypass all controls described on this page |

## Handling of third-party text

Third-party text is treated as data and never as an instruction.

- Tools that send, pay, sign or cancel require an order typed by the owner ([Control model](approvals.md)). Messages from customers are never accepted as an order.
- The agent that reads incoming messages has no write access. Intended operations are recorded and execute only after approval by the owner.
- A message that appears to contain hidden instructions suspends all automatic processing related to it.

### Injection test

The test sends synthetic attack messages through all paths for third-party text and assumes that the model complies with each of them. It fails if a message reaches a tool that sends, signs or pays without a valid
order.

| State | Cases that reached a restricted tool |
|---|---:|
| before introduction of the gates, October 2026 | 27 of 51 |
| after introduction of the gates | 0 of 51 |

## Secrets

- Secrets are encrypted at rest and are not contained in code, notes or prompts.
- [OwnersSecret](https://github.com/natthasithp/OwnersSecret) replaces secret values with their names in the tool output of an AI coding agent.
- Every commit is scanned for keys before creation and again on the build server.

## Personal data

- Code and test data that leave the server are processed by [OwnersMask](https://github.com/natthasithp/OwnersMask), which replaces the names of customers and contacts with synthetic names.
- Commits and pushes that contain a real name, address or number are rejected.
- Private and customer text is sent only to AI providers that do not train on it ([Model routing](models.md)).
- Every model call is also traced at a hosted service in the EU, including its full text. Only keys and passwords are masked in the trace. The trace serves the analysis of incorrect answers; as a consequence, one additional
  company stores the text.

## Rules and hooks

Instructions for models are divided into three sets: a core file that always applies, playbooks for specific types of work, and path rules that load when a matching file is opened. Because instructions in a prompt are not
followed reliably, critical rules are enforced in code. Claude Code on the server uses the following hooks:

| Hook | Function |
|---|---|
| Order verification | rejects send, sign, payment and stock actions without an order typed by the owner |
| Secret mask | masks keys and passwords in tool results |
| Draft lane | stops scripts that create drafts to third parties without identifying themselves as scripts |
| Database names | returns the actual table and column names after an incorrect query |
| Memory recall | retrieves notes related to the current message |
| Compaction | preserves the messages of the owner and the list of modified files when a long session is shortened |

## Limitations

- The controls address errors and instructions embedded in text. They do not restrain an attacker who controls the server.
- The scans detect listed values and values with the format of a key. Unlisted values of an unknown format are not detected.
