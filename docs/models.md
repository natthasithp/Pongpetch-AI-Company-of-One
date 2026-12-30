# Which model does which job

[Back to the main page](../README.md)

Each kind of job has a label, such as `reading-lite` or `doc-vision`. A self-hosted LiteLLM gateway maps the label to a model and to the models that step in when
it fails. Code asks for a label, so a model is exchanged in one file. The main exception is the event agent, whose models are named in its own code.

| Tier | Models | Jobs |
|---|---|---|
| Vectors | bge-m3 on Cloudflare; a copy on our own server steps in when that fails | search by meaning |
| Free | DeepSeek Flash, gpt-oss and Qwen on Groq, Gemini Flash-Lite, open models on Cloudflare | sorting messages, ranking search results, reading articles |
| Claude Haiku | | tool loops, monthly summaries, bank slips, and the last step behind many free models |
| Claude Sonnet | | documents and pictures, text a customer will read |
| Public text | Gemma 4, Gemini Flash, DeepSeek Flash | posts and website text. Nothing private goes here |
| Claude Opus | | judging the monthly comparison, where Sonnet is a candidate itself |
| With me | Claude in the app and in Claude Code | deciding, planning, writing code |

## When a model fails

Free models are often busy or change without notice. So each busy label has one main model and one to three behind it. The gateway goes on to the next by
itself. Message sorting, for example, goes from DeepSeek to Groq, then Cloudflare, then Haiku.

## Which data may go where

Every label is `public`, `private` or `customer`. A gate walks every step of every label and fails the deploy when private or customer text could reach a
provider that trains on it or keeps it for more than 55 days. The free Gemini tier and most free routes get public text only. Customers' names are masked
before any text goes to the free Gemini keys.

## How models are tested

| Test | When | What it does |
|---|---|---|
| Still alive | every night | calls each free label once. Picture labels read a made-up slip whose answer is known |
| Exam | every day, for three labels | fixed questions with fixed answers. A score under 0.75, or 0.25 below the usual, raises a warning |
| New version | every night, Gemini models | three real tasks. A newer version that passes and is not much slower takes over by itself |
| Comparison | monthly | 18 real requests per job, answered by every model of that label and scored blind |

A model moves up in the monthly comparison when it is more than one point of ten better, with at least 15 scored answers, and not much slower. A free
model that is just as good may replace a paid one without that point. Where the truth is known, as with email sorting or reading documents, the truth is the
judge. The first full comparison is due in January 2027, so there are no results yet.

A newer version of a Claude model we already use is taken over without a test of ours. The system asks me only when the price or the data terms change.

## Limits

- A model from a provider we do not use yet never enters by itself.
- When all steps of a label are down, the job waits or fails loudly.
