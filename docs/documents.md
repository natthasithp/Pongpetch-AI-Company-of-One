# Documents, lots, tax documents and files

[Back to the main page](../README.md)

Every sale and purchase is a chain of ERPNext documents, each linked to the one before.

| Chain | Documents |
|---|---|
| Sales | quotation → sales order → invoice → delivery note, with the organic certificate where needed → receipt |
| Purchase | purchase order → goods receipt, where the lot number begins → supplier bill → payment voucher |

When a document is signed, the system drafts the next one and the message that carries it to the customer.

## Invoicing by weight

Feed and grain are sold by the kilogram, and what really arrives is known only after the truck was weighed. So the invoice takes the delivered weight. A goods
receipt takes its quantity from the weighbridge ticket at the origin. It may go over the order only with such a ticket and only up to a fixed limit, and one
ticket is good for one receipt.

## Lots and item codes

Organic certification needs every lot to be traceable from the supplier's certificate to the delivery, and the records to be kept for five years.

- An item code has four digits. Organic items count up from 0 and conventional ones down from 9, so the two versions of a product stand side by side. Old codes
  are translated.
- A lot number has 12 digits: the kind of purchase, year and month, the item code and a running number. If the supplier's certificate cannot be read, the lot
  gets the more cautious digit.
- A delivery takes the lot that was bought for that job. What is missing is filled from the lot that expires first, and when it is not clear which lot it was,
  the system asks.

## Electronic tax documents (e-Tax)

One module turns a receipt or credit note from ERPNext into the XML of the Thai standard for electronic tax documents. It can:

- build a receipt (type T03) and a credit note (type 81), with VAT-exempt lines and buyers without a tax number
- check the file against the official schema and rule files
- sign it (XAdES-BES) and verify the signature

It only reads. It writes nothing to ERPNext and sends nothing. The tests cover address codes, tax numbers, building, checking, signing and verifying, with a test
certificate and made-up documents.

## Files

ERPNext holds the documents. Every other file (signed PDFs, certificates, slips, photos) is in one object store with a numbered folder layout. A small table
translates Thai words into folders. Files that I drop into an inbox folder are picked up every ten minutes. A model reports what it reads in the file, and fixed code
decides what kind of document it is.

System files that leave the server are encrypted first. The upload is read back and compared, and only then is the local copy deleted.
