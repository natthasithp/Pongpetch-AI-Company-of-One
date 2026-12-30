# Memory and reading

[Back to the main page](../README.md)

There is one shared memory: a folder of Markdown files with YAML front matter. Every AI on the system reads it, and one module writes it
(`save_context`, `get_context`). Nobody edits the files by hand.

| Area | What is in it |
|---|---|
| Lasting notes | decisions and agreements with me. Every AI has to follow them, and the search shows them first |
| Handover notes | short notes from one chat to the next. Read by name, and hidden once they expire |
| Topic folders | know-how: operations, sales, brand, legal, finance, and the notes from reading |
| Code's notebook | engineering lessons for Claude Code sessions. Kept out of the shared search |

The search runs on Meilisearch and looks for words and for meaning, with vectors from the open model bge-m3. Postgres holds the source copy. In the
trial before we switched, exact Thai phrases found the right note first in 17 of 20 cases, against 0 of 20 with the search we had.

One fact has one home. Prices and documents live in ERPNext, work in progress lives on its ticket, agreements live in this memory. Nothing is copied into a
second store.

## Reading every night

A model's training ends at a date, and the tools on the server keep changing after it. So the system reads.

- **Manuals of the tools we run.** A list names each tool with the address of its official documentation. A nightly check fetches a manual again when the
  tool has a new version, at most four a night. A new container is added to the list by itself, and a tool that is gone for 14 days moves to the
  archive. If more than a quarter of the tools seem to vanish at once, that counts as a fault of the check. Before an AI touches a tool, it reads that
  folder.
- **Articles, web pages and books.** A queue is read at night with [OwnersRead](https://github.com/natthasithp/OwnersRead): one model writes the note, a
  second one checks it against the source.
- **Books as skills.** Some books become a skill an AI can load. Every quotation must stand in the book word for word, at least 90% of the chapters must be
  covered, and each chapter must give at least three points.
- **Working rules.** Once a month the system may propose up to five new rules from what it read. Only those I approve are used.
- **Watchers.** Small jobs follow the release notes of the AI tools and public notices on organic standards, feed rules and export markets.

## Limits

- A note is as good as the text it came from. The original text stands in it, so an answer can be checked.
- Notes get old. A note about a state (on, off, a version) counts only for its date, and has to be checked live before anyone repeats it.
