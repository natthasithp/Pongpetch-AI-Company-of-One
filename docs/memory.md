# Memory

[Back to the main page](../README.md)

## Overview

All models share one memory: a directory of Markdown files with YAML front matter. One module writes the files (`save_context`, `get_context`); manual editing is not part of the
process.

| Area | Content |
|---|---|
| Persistent notes | decisions of and agreements with the owner. Binding for all models and ranked first in search results |
| Handover notes | short notes passed between conversations. Retrieved by name; hidden after expiry |
| Topic folders | reference material: operations, sales, brand, legal, finance, and notes from automated reading |
| Engineering notes | technical notes for Claude Code sessions. Excluded from the shared search |

Each fact has one authoritative location. Prices and documents are stored in ERPNext, work in progress in its ticket, and agreements in the shared memory. Facts are not replicated to a second store.

## Retrieval

Search runs on Meilisearch and combines keyword and vector search, with embeddings from the open model bge-m3. Postgres stores the source copy.

| Method | Search with Meilisearch | Previous search |
|---|---:|---:|
| exact Thai phrases, correct note ranked first, of 20 cases | 17 | 0 |

## Automated reading

The training data of a model ends at a fixed date, while the deployed tools continue to change. The system therefore maintains its own reference material.

| Source | Process |
|---|---|
| Manuals of deployed tools | a list maps each tool to its official documentation. A nightly check retrieves a manual again when the tool has a new version, at most four per night. New containers are added to the list automatically; a tool absent for 14 days is archived. If more than a quarter of the tools appear to be absent at once, the result is treated as a fault of the check |
| Articles, web pages, books | a queue processed at night with [OwnersRead](https://github.com/natthasithp/OwnersRead): one model writes the note, a second model verifies it against the source |
| Books converted to skills | acceptance criteria: every quotation occurs verbatim in the book, at least 90% of the chapters are covered, and each chapter yields at least three points |
| Working rules | up to five new rules per month are proposed from the material read. Only rules approved by the owner take effect |
| Release notes and public notices | scheduled jobs monitor the release notes of the AI tools and notices on organic standards, feed regulation and export markets |

Models are instructed to read the manual of a tool before operating it.

## Limitations

- The accuracy of a note is limited by its source. The source text is included in the note, which allows verification.
- Notes become outdated. A note about a state (enabled, disabled, a version) is valid only for its date and must be verified against the live system before reuse.
