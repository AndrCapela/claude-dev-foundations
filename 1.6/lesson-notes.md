# Lesson 1.6: Choosing a model

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 6 · 14:54

## Description

One quiz question, four models: Haiku 5.5 answers in a second for a fraction of a cent, Opus 5.5 takes twice as long and costs over forty times as much. Which one is right depends on the job. Match a model tier to the quality, latency, cost and volume a feature needs: start efficiency-first with a Haiku and step up when your evals say so, or start capability-first and step down. List the models your key can use with the Models API, see which snapshot an alias points to, and pin the ID you tested. Then follow a model's lifecycle from active to retired, and run an upgrade check: two Haiku 4.5 habits that Haiku 5.5 rejects with a 400, the migrated request that works, and a retired model that answers 404. Check the model selection, model ID, deprecation and migration pages in Anthropic's docs.

## Learning outcomes

By the end of this lesson you can:

1. Match the model to the job.
2. List models and pin a version.
3. Upgrade without breaking things.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:43 | Why it matters |
| 01:21 | Pick, pin, plan for change |
| 03:29 | Straight from the source |
| 07:39 | Hands-on: list, compare, upgrade |
| 13:04 | Exam angle |
| 14:13 | Recap and quick check |

## Key terms

- **Model tier:** Haiku (fastest, cheapest), Sonnet (speed and capability), Opus (most capable for agentic work).
- **Pinned snapshot:** a model ID whose weights never change; dated before the 4.6 generation, dateless from 4.6 on.
- **Alias:** a short name (before 4.6) that points to the latest dated snapshot, for example `claude-haiku-4-5`.
- **Deprecated / retired:** still callable, with a retirement date / gone: requests fail.
- **Migration guide:** the per-model list of breaking changes to make before you switch.

## What you build

- `experiments/models.py`: `client.models.list()` prints every model the key can use, newest first, with its line and its input and output limits (fourteen on the recording machine). `models.retrieve("claude-haiku-4-5")` shows the alias points to `claude-haiku-4-5-20251001`, `active`, and a call through the alias is answered by that snapshot.
- `experiments/compare.py`: one quiz-question task on Haiku 4.5, Haiku 5.5, Sonnet 5.5 and Opus 5.5, with seconds, tokens and cost. Haiku 5.5: 1.00 s, $0.00007. Opus 5.5: 2.00 s, $0.00326. The same prompt is 46 input tokens on the newer models and 31 on Haiku 4.5.
- `experiments/upgrade.py`: `temperature` and an assistant prefill work on Haiku 4.5 and get a 400 on Haiku 5.5; the migrated request works on both; the retired `claude-3-haiku-20240307` answers 404.
- All three, committed to `quiz-forge`.

Spend: less than a cent. The 400 and 404 errors aren't billed. The student kit has every file and the steps for Windows, macOS and Linux.

`compare.py` is one run of one prompt: it shows the trade-off, it isn't an eval. Choosing for real takes your own evals (Lesson 2.7 and Module 7). Prices are from the pricing page on 2026-10-08; the Haiku 5.5 price is for prompts up to 100,000 tokens.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08)

- Claude docs, **Choosing the right model** (the criteria, efficiency-first and capability-first, the selection matrix): https://platform.claude.com/docs/en/about-claude/models/choosing-a-model
- Claude docs, **Models overview** (the compare table; every model ID is a pinned snapshot): https://platform.claude.com/docs/en/models/overview
- Claude docs, **Model IDs and versioning**: https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions
- Claude docs, **Model deprecations** (active, legacy, deprecated, retired; the status table): https://platform.claude.com/docs/en/about-claude/model-deprecations
- Claude API reference, **List Models**: https://platform.claude.com/docs/en/api/models/list
- Claude docs, **Claude Haiku 5.5 migration guide**: https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide
- Claude docs, **Pricing**: https://platform.claude.com/docs/en/about-claude/pricing
- **Claude Certified Developer – Foundations Exam Guide**, §6: skills D5.3 and D2.6.

API details change. Always confirm current details in the official docs.
