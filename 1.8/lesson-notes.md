# Lesson 1.8: Tokens and money

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 8 · 15:19

## Description

Half a cent per request sounds cheap, until a finished task takes two requests and costs a cent. Price a request from its `usage`: input times the input price plus output times the output price, with cache writes at 1.25 times and cache reads at a tenth of the input price. Count the tokens before you send and refuse a request that could cost too much, then log every request to a JSONL file. Write and check five quiz questions about a lesson file, and compare the cost per request with the cost per completed task. Then price one request six ways: the baseline, a cache write, a cache read, a shorter output, Claude Haiku 5.5, and low effort. The free wins come first (caching, trimming, batch for work that can wait); the tradeoffs (model tier, effort, output length) need your evals. Check the pricing, token counting, prompt caching and batch pages in Anthropic's docs.

## Learning outcomes

By the end of this lesson you can:

1. Count first, and log every request.
2. Price the finished task, not the call.
3. Pull the right lever.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:41 | Why it matters |
| 01:12 | From tokens to dollars |
| 02:46 | Straight from the source |
| 07:02 | Hands-on: count, log, price the task |
| 13:38 | Exam angle |
| 14:43 | Recap and quick check |

## Key terms

- **Usage:** the input, output, cache-write and cache-read tokens reported on every response.
- **Cost per completed task:** all spend, failures included, divided by the tasks that succeeded.
- **Prompt caching:** reuse a stable prefix; reads at a tenth of the input price, writes at 1.25 times.
- **Batch API:** half price for requests that can wait up to 24 hours.
- **Free win / tradeoff:** a lever that keeps quality vs one that trades quality for cost.

## What you build

- `experiments/usage.py`: the prices from the pricing page, the cache multipliers, a one-cent limit, `cost()` from a response's `usage`, and `call()`: count the tokens first, refuse any request that could cost more than the limit, send it, and append one JSON line per request to `runs/usage.jsonl`.
- `experiments/tasks.py`: five checked quiz questions about a 4,400-token lesson file, each one a write request and a check request (PASS or FAIL). Ten requests: $0.04946, $0.00495 per request. Five of five passed: $0.00989 per completed task.
- `experiments/levers.py`: one request priced six ways. Baseline $0.00622; cache write $0.00736; cache read $0.00217; a shorter output on top $0.00115; Haiku 5.5 $0.00098 (5,808 tokens for the same text); Haiku 5.5 at low effort $0.00077.
- All three, committed to `quiz-forge`; `runs/usage.jsonl` stays out of git.

Spend: about seven cents, sixteen Claude Haiku 4.5 and Haiku 5.5 requests, each with a 4,400-token lesson. Token counting is free. The student kit has every file and the steps for Windows, macOS and Linux.

The levers are one run each: they show the size of each saving, not whether quality holds. The cheaper model and the lower effort are tradeoffs, and only your evals can say they still pass (Lesson 2.6 and Module 7). Batch is named from the docs; no batch was sent.

## The exam link (CCDV-F v1.1 — Effective December 7, 2026)

- **Domain(s):** Domain 5: Model Selection and Optimization (12%)
- **Official v1.1 Skill(s) (§5):** Cost Diagnosis and Optimization
- **Exam format:** 70 items (60 scored + 10 unscored), 120 minutes, passing scaled score 720/1,000.
- **v1.1 Update Note (checked 2026-12-02):** See also Lesson 7.9 (new in v1.1) for layered and rolling prompt cache breakpoints.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08; v1.1 blueprint & notes checked 2026-12-02)

- Claude docs, **Optimizing for cost and intelligence** (compare models on cost per completed task): https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence
- Claude docs, **Pricing** (model prices, cache multipliers, batch discount): https://platform.claude.com/docs/en/about-claude/pricing
- Claude docs, **Prompt caching**: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Claude docs, **Token counting**: https://platform.claude.com/docs/en/build-with-claude/token-counting
- Claude docs, **Batch processing**: https://platform.claude.com/docs/en/build-with-claude/batch-processing
- Claude docs, **Effort**: https://platform.claude.com/docs/en/build-with-claude/effort
- **Claude Certified Developer – Foundations Exam Guide (Version 1.1, effective December 7, 2026)**, §5: Domain 5: Model Selection and Optimization (12%) — Cost Diagnosis and Optimization (checked 2026-12-02).

API details change. Always confirm current details in the official docs.

## Music and sound credits

Opening and closing music: "Biohazard" by Lesion X

```
Lesion X - Biohazard is under a YouTube Free license.
https://www.youtube.com/channel/UCwMU7NiWvoN6qPp1uMh3YAA
Music powered by BreakingCopyright: https://youtu.be/vDNi_P_B3ow
🔎 Find more music here: https://breakingcopyright.com
```

Background music comes from a relaxing jazzy solo piano mix by FreeSoundMusic. The pieces used are "A Slow Conversation", "Familiar Things" and "Afternoon light" by Howard Ramy, and "Across the Courtyard", "Afternoon Sun", "One Light Left" and "Blue Hour" by Lila Ardeen.

```
royalty free Music by FreeSoundMusic
https://freesoundmusic.eu
/ freemusicforyoutube   / freesoundmusic
original video: https://youtu.be/DQt2rL-OFmY
```

Sound effects (whoosh, bass impact, chime) come from Pixabay under the Pixabay Content License, which does not require attribution.
