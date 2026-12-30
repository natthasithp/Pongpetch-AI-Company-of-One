# Model routing

[Back to the main page](../README.md)

## Overview

Each type of job has a label, for example `reading-lite` or `doc-vision`. A self-hosted LiteLLM gateway maps a label to a primary model and to its fallback models. Application code refers to labels only, so a
model is replaced in one file. The main exception is the event agent, whose models are defined in its own code.

## Tiers

| Tier | Models | Jobs |
|---|---|---|
| Embeddings | bge-m3 on Cloudflare; a local copy as fallback | vector search |
| Free | DeepSeek Flash, gpt-oss and Qwen on Groq, Gemini Flash-Lite, open models on Cloudflare | message classification, reranking of search results, reading of articles |
| Claude Haiku | | tool loops, monthly summaries, payment slips, final fallback of many free labels |
| Claude Sonnet | | documents and images, text addressed to customers |
| Public text | Gemma 4, Gemini Flash, DeepSeek Flash | posts and website text; no private data |
| Claude Opus | | judge of the monthly comparison, in which Sonnet is a candidate |
| Interactive | Claude in the app and in Claude Code | decisions, planning, software development |

## Fallback

Free models are frequently overloaded or changed without notice. Each heavily used label therefore has one primary model and one to three fallbacks, and the gateway advances automatically. Message
classification, for example, uses DeepSeek, Groq, Cloudflare and Haiku in this order.

## Data classes

Every label has the class `public`, `private` or `customer`. A deployment gate evaluates every model of every label and fails if private or customer text could reach a provider that trains on it or retains it for
more than 55 days. The free Gemini tier and most free routes receive public text only. Customer names are masked before text is sent with the free Gemini keys.

## Model tests

| Test | Frequency | Method |
|---|---|---|
| Availability | nightly | one call per free label; image labels read a synthetic payment slip with a known answer |
| Fixed-question test | daily, three labels | questions with known answers. A score below 0.75, or 0.25 below the usual value, raises a warning |
| New version | nightly, Gemini models | three production-type tasks. A newer version that passes without being much slower replaces its predecessor automatically |
| Comparison | monthly | 18 real requests per job, answered by every model of the label and scored blind |

In the monthly comparison a model is promoted if it scores more than one point of ten higher, with at least 15 scored answers and without being much slower. A free model of equal quality may replace a paid model without
the one-point margin. Where the correct answer is known, as in email classification and document reading, it replaces the judge. The first complete comparison is scheduled for January 2027; no results are available.

New versions of Claude models already in use are adopted without a separate test. Changes in price or data terms require approval by the owner.

## Limitations

- Models from providers that are not yet in use are never adopted automatically.
- If all models of a label are unavailable, the job waits or reports an error.
