# Documents and lots

[Back to the main page](../README.md)

## Document chains

Every sale and purchase is a chain of ERPNext documents. Each document references its predecessor.

| Chain | Sequence |
|---|---|
| Sales | quotation → sales order → invoice → delivery note, with organic certificate where required → receipt |
| Purchase | purchase order → goods receipt (creates the lot number) → supplier bill → payment voucher |

Signing a document causes the system to draft the next document and the message that delivers it to the customer.

## Weight-based invoicing

Feed and grain are sold by the kilogram, and the delivered quantity is determined by weighing the truck. The invoice therefore uses the delivered weight. A goods receipt uses the quantity on the weighbridge ticket
issued at the origin. The quantity may exceed the order only if such a ticket exists and only up to a fixed limit. Each ticket is valid for one receipt.

## Lots and item codes

Organic certification requires traceability of every lot from the supplier certificate to the delivery, and retention of the records for five years.

| Identifier | Format |
|---|---|
| Item code | four digits. Organic items are numbered upward from 0 and conventional items downward from 9, which places both variants of a product side by side. Retired codes are translated |
| Lot number | 12 digits: purchase type, year and month, item code, sequence number. If the supplier certificate cannot be read, the more restrictive type digit is assigned |

A delivery uses the lot purchased for that order. Missing assignments are filled with the lot that expires first. If the lot cannot be determined unambiguously, the system requests it from the owner.

## Electronic tax documents (e-Tax)

One module converts a receipt or credit note from ERPNext into the XML format of the Thai standard for electronic tax documents. Supported functions:

- creation of receipts (type T03) and credit notes (type 81), including VAT-exempt lines and buyers without a tax number
- validation against the official schema and rule files
- signature (XAdES-BES) and signature verification

The module has read-only access to ERPNext and transmits nothing. The tests cover address codes, tax numbers, creation, validation, signature and verification, using a test certificate and
synthetic documents.

## File storage

ERPNext stores the business documents. All other files (signed PDFs, certificates, payment slips, photographs) are stored in one object store with a numbered folder hierarchy. A lookup table maps Thai terms to
folders. An inbox folder is processed every ten minutes: a model extracts the content of a file, and deterministic code assigns the document type.

System files transferred off the server are encrypted first. The local copy is deleted only after the uploaded file has been read back and compared.
