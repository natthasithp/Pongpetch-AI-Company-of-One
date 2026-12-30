# What the system may do by itself

[Back to the main page](../README.md)

Four things wait for my order: money, stock, signatures and anything sent to an outsider. Code enforces that, not a sentence in a prompt.

## Draft first, then one order

A tool that sends, pays, moves stock, voids a document or changes a contact runs in two calls. The first stores a draft and shows it. The second runs it, and it
must carry the number of the draft and my own words. Its content must be exactly what was drafted. A draft runs once and expires after 24 hours.

- [OwnersWord](https://github.com/natthasithp/OwnersWord) decides whether my words are an order for this draft. A question, a refusal or a "later" is none.
- In Claude Code a hook checks that I typed the words myself.
- A customer's message can never count as my order.
- [OwnersNumbers](https://github.com/natthasithp/OwnersNumbers) looks up every figure of a draft in its sources. A check that crashed marks the draft as "not
  checked".
- Signing is the exception to two calls: my order and the approval button of the app are enough, because sending the signed document is a step of its own.

## Earning the right to act

A kind of action may stop asking me after 20 drafts in a row that I approved without a change.

```mermaid
stateDiagram-v2
  [*] --> Counting
  Counting --> Counting: approved unchanged (one more)
  Counting --> Counting: edited or discarded (back to zero)
  Counting --> Allowed: 20 in a row
  Allowed --> Counting: edited or discarded
  Allowed --> Off: I switch it off
  Off --> Counting: only I switch it on again
```

Money and stock can never earn this. None of the general kinds of sending (mail, LINE messages, replies to customers) has earned it so far. A few narrow
routine messages, such as asking for a confirmation of an order, go out because I switched them on by order.

## Documents the system signs

The rules stand in one policy engine, Open Policy Agent. Our code collects the evidence for each line of a document, and the policy decides. If the engine does not
answer, nobody signs.

| Document | Who signs | Checked on every document |
|---|---|---|
| Payment voucher | system | the bank slip is there and its numbers match |
| Invoice | system | a signed sales order, quantities within it, every price from the price list |
| Delivery note | system | copied from the invoice; a mixed feed must match its recipe |
| Goods receipt | system | a signed purchase order and a weighbridge ticket |
| Supplier bill | system | a signed goods receipt with the same quantity and price |
| Stock adjustment by weight | system | within the weighing tolerance of that lot |
| Quotation, sales order, purchase order | me | the system may sign these again once I switch them back on |
| Credit note | me | it has to earn it first |
| Receipt | me | |

When I cancel a document the system signed, that kind stops at once, unless I say the business changed. If that history cannot be read, nothing is signed. A
wrong document is voided, never deleted, so numbers do not skip.

## Learning from my edits

Each edit of a draft is kept. [OwnersEdit](https://github.com/natthasithp/OwnersEdit) picks which of them the next draft may see: earlier edits for the same
customer, and rules that came up again and again. One customer's words never reach a draft for another.

## Limits

- The gate knows whether I gave the order, not whether the order was wise.
- Most of the checks compare documents with each other. A mistake that stands in all of them passes.
