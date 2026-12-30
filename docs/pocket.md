# Voice recordings from a Pocket recorder

[Back to the main page](../README.md)

The system can take in recordings from a Pocket voice recorder.

1. Pocket calls a webhook when a recording is ready. The call must carry a valid signature. A job also asks for recordings that were missed. The same
   recording is never taken in twice.
2. The transcript and the sound go into the file store. Private recordings have a folder of their own.
3. The kind of recording is decided: private, quotation, phone call, appointment, agreement or nothing to do. A word spoken in the first ten seconds comes first,
   then words in the summary; neither needs an AI. A recording over 20 minutes without such a word is cut into parts, and a model marks each part as work,
   idle talk or private. When it is unsure, the part counts as private.
4. Private recordings and parts are stored and go no further. The rest becomes one run of the [event agent](messages.md), whose writes are only recorded. It has a daily
   limit of its own.

A recording can lead to a draft, never to a message, a signature or an entry in the calendar.

## Tested

The tests use made-up recordings. They cover wrong, old and changed signatures, the same recording sent twice, a deleted recording, a transcript that is still
empty, the sorting, long recordings, and the daily limit.

## Limits

- How well the sorting does on real meetings, with noise and several speakers, is not measured.
- The transcript comes from Pocket. What it misheard is wrong here too.
