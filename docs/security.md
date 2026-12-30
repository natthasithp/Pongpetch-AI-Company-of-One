# Security

[Back to the main page](../README.md)

Two attacks matter here: somebody breaks into the server, or somebody's message talks an AI into doing something. The system reads every customer's mail and chat
message, so the second is the likelier one. Most defences are therefore code and do not rely on the good judgement of a model.

## Text from outside is data, not an order

- A tool that sends, pays, signs or cancels needs my own words ([What the system may do by itself](approvals.md)). A message of a customer never counts.
- The agent that reads incoming messages cannot write. What it wants to do is recorded, and runs only after I approved it.
- A message that looks as if it holds hidden instructions stops everything automatic about it.
- A drill sends made-up attack messages down the paths that outside text takes and assumes that the model falls for each of them. If one reaches a tool that
  sends, signs or pays without a real order, the test round fails. When the gates were added in October 2026, the count went from 27 of 51 to 0 of 51.

## Keys and passwords

- They are encrypted at rest and stand in no code, note or prompt.
- [OwnersSecret](https://github.com/natthasithp/OwnersSecret) replaces secret values by their names in what an AI coding agent reads back from its tools.
- Every commit is scanned for keys before it is made and again on the build server.

## Personal data

- Code and test data that leave the server go through [OwnersMask](https://github.com/natthasithp/OwnersMask) first. The names of customers and contacts become made-up ones.
- A commit or push that holds a real name, address or number is refused.
- Private and customer text goes only to AI providers that do not train on it ([Which model does which job](models.md)).
- Every model call is also traced at a hosted service in the EU, with its full text. Only keys and passwords are masked there. We chose that to be able to look
  into bad answers, and it means one more company holds the text.

## Rules for the AIs, and hooks

A core file holds the rules that always apply. Playbooks describe single kinds of work, such as a quotation or an emergency. A third set loads only when a matching file is
opened. A rule in a prompt gets forgotten on a busy day, so what matters is enforced in code. Claude Code has hooks on the server for this:

| Hook | What it does |
|---|---|
| Owner's word | refuses a send, sign, money or stock action that I did not type an order for |
| Secret mask | hides keys and passwords in what a tool returns |
| Draft lane | stops a script that would write drafts to outsiders without saying that a script did it |
| Database names | shows the real table and column names after a wrong guess |
| Memory recall | brings up notes that fit my message |
| Compact carry | keeps my words and the changed files when a long session is shortened |

In December we took out the hooks that watched how an AI works: how it waits, how it ends a chat, how often it checks itself. They cost more than they
prevented.

## Limits

- These are nets against mistakes and against text that tries to give orders. They do not hold a person who has the server.
- The scans find what is on their lists and what looks like a key. Something new can pass.
