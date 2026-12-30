# Control model

[Back to the main page](../README.md)

## Overview

Four classes of actions require an order by the owner: payments, stock movements, signatures and messages to third parties. The requirement is enforced in code and does not depend on instructions in a
prompt. Exceptions are defined per action type.

## Two-phase execution

Tools that send, pay, move stock, void a document or change a contact execute in two calls.

| Call | Input | Effect |
|---|---|---|
| 1 | arguments of the action | stores a draft, returns its number and a preview |
| 2 | draft number, order typed by the owner, identical arguments | verifies the order, executes the action |

A draft executes at most once and expires after 24 hours. The following checks apply to the second call:

- [OwnersWord](https://github.com/natthasithp/OwnersWord) determines whether the text is an order for this draft. Questions, refusals and deferrals are rejected.
- In Claude Code, a hook verifies that the text was typed by the owner.
- Text from customers is never accepted as an order.
- [OwnersNumbers](https://github.com/natthasithp/OwnersNumbers) compares every figure of a draft with its sources. If the check fails to run, the draft is marked as not checked.

Signing is an exception to the two-call sequence. It requires the order of the owner and the confirmation dialog of the app, because sending the signed document is a separate action.

## Earned autonomy

An action type can be executed without an order after 20 consecutive drafts of that type were approved without modification.

```mermaid
stateDiagram-v2
  [*] --> Counting
  Counting --> Counting: approved unchanged (count + 1)
  Counting --> Counting: modified or discarded (count = 0)
  Counting --> Allowed: count = 20
  Allowed --> Counting: modified or discarded
  Allowed --> Off: disabled by the owner
  Off --> Counting: enabled by the owner
```

Payments and stock movements are excluded. None of the general sending types (mail, LINE messages, replies to customers) has reached the threshold. A small number of narrowly defined routine messages, such as
requests to confirm an order, is enabled by explicit order of the owner.

## Signing policy

The rules are defined in Open Policy Agent. The Agents API collects the evidence for each line of a document; the policy returns the decision. If the policy engine does not answer, no document is signed.

| Document | Signed by | Conditions verified on every document |
|---|---|---|
| Payment voucher | system | bank slip present, figures equal |
| Invoice | system | signed sales order, quantities within the order, all prices equal to the price list |
| Delivery note | system | derived from the invoice; mixed feed equal to its recipe |
| Goods receipt | system | signed purchase order and weighbridge ticket |
| Supplier bill | system | signed goods receipt with equal quantity and price |
| Stock adjustment by weight | system | within the weighing tolerance of the lot |
| Quotation, sales order, purchase order | owner | automatic signing is implemented and disabled |
| Credit note | owner | threshold of earned autonomy not reached |
| Receipt | owner | |

If the owner cancels a document signed by the system, automatic signing of that type stops immediately, unless the cancellation is declared as a change in the business transaction. If the cancellation history cannot be read, no document is
signed. Incorrect documents are voided and never deleted, which keeps the numbering continuous.

## Use of past edits

Every modification of a draft is stored. [OwnersEdit](https://github.com/natthasithp/OwnersEdit) selects the modifications available to the next draft: previous modifications for the same customer, and rules
derived from recurring modifications. Text belonging to one customer is not included in drafts for another.

## Limitations

- The gate verifies that an order was given. It does not evaluate the content of the decision.
- Most conditions compare documents with each other. An error present in all compared documents is not detected.
