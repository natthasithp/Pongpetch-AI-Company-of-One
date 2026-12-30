# Voice recordings

[Back to the main page](../README.md)

## Overview

The recording intake can accept transcripts and audio from a Pocket voice recorder, classify them and pass business content to the [event agent](messages.md).

## Processing

1. **Intake.** Pocket calls a webhook when a recording is ready. The call must carry a valid signature. A separate job queries for missed recordings. Each recording is accepted once.
2. **Storage.** Transcript and audio are written to the file store. Private recordings are stored in a separate folder.
3. **Classification.** The classes are private, quotation, phone call, appointment, agreement and no action. A keyword spoken in the first ten seconds takes precedence, followed by keywords
   in the summary; neither step uses a model. A recording longer than 20 minutes without a keyword is divided into segments, and a model labels each segment as work, casual conversation or
   private. An uncertain segment is treated as private.
4. **Dispatch.** Private recordings and segments are stored and not processed further. The remaining content is passed to one run of the event agent, in which write operations are recorded and
   not executed. The intake has its own daily limit.

A recording can result in a draft. It cannot trigger a message, a signature or a calendar entry.

## Test coverage

The tests use synthetic recordings. They cover invalid, expired and modified signatures, duplicate delivery, deleted recordings, empty transcripts, classification, long recordings and
the daily limit.

## Limitations

- Classification accuracy on real meetings with background noise and several speakers has not been measured.
- The transcript is produced by Pocket. Transcription errors are carried over.
