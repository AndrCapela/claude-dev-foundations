# Lesson 1.1: How an LLM produces text

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 1 · 10:03

## Description

The same lesson file counts as 4,351 tokens on Claude Haiku 4.5 and 5,772 on Claude Haiku 5.5. Find out why. See what a token is, how Claude writes a reply one token at a time until it finishes or hits `max_tokens`, and why the context window is one budget shared by the system prompt, messages, tools, documents and the reply. Read it all in Anthropic's docs. Then count a real lesson on two tokenizers with the free token counting API, and watch a 20-token cap cut a streamed reply off mid-sentence.

## Learning outcomes

By the end of this lesson you can:

1. Explain tokens and next-token generation.
2. Treat the context window as one budget.
3. Count tokens, and know why counts differ by model.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:39 | Why it matters |
| 01:13 | Tokens, one at a time |
| 02:58 | Straight from the source |
| 04:51 | Hands-on: count before you send |
| 07:56 | Exam angle |
| 09:26 | Recap and quick check |

## Key terms

- **Token:** the unit a model reads and writes. For Claude, a token is about 3.5 English characters on average.
- **Tokenizer:** the fixed rule that cuts text into a model's tokens. Claude Opus 4.7 and later models use a newer one.
- **Next-token generation:** the model predicts one next token from everything before it, appends it, and repeats.
- **Context window:** the model's working memory for one request, input and output together, counted in tokens.
- **max_tokens:** the cap you set on one reply's length. Thinking counts inside it.

## What you build

- `experiments/count_tokens.py`: counts a file on Claude Haiku 4.5 and Claude Haiku 5.5 with `messages.count_tokens`. On the library's `L1.3.md` (15,287 characters) the lesson got 4,351 tokens on Haiku 4.5 (3.5 characters each, 2.2% of its 200,000-token window) and 5,772 on Haiku 5.5 (2.6 characters each, 0.6% of its 1,000,000-token window): a third more tokens for the same text.
- `experiments/next_token.py`: streams a reply from Claude Haiku 4.5 with `max_tokens=20`. The reply arrives in pieces, stops mid-sentence, and reports `stop_reason: max_tokens` and usage 20 in, 20 out.
- The course library (`library/ccao-f/v1/`, 14 lesson files and a manifest), committed with both experiments.

Spend: one 20-token Haiku call, a small fraction of a cent. Token counting is free. The student kit has both scripts, the library zip, and the steps for Linux, macOS, WSL and Windows.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08)

- Claude docs, **Glossary**, "Tokens": https://platform.claude.com/docs/en/about-claude/glossary
- Claude docs, **Context windows** (what counts, sizes by model, overflow behavior): https://platform.claude.com/docs/en/build-with-claude/context-windows
- Claude docs, **Token counting** (supported models, the newer-tokenizer note, pricing and rate limits): https://platform.claude.com/docs/en/build-with-claude/token-counting
- Claude docs, **Models overview** and **Pricing**.
- **Claude Certified Developer – Foundations Exam Guide**, §6: skill D5.1, LLM Fundamentals (Model Selection and Optimization).

Model details change. Always confirm current details in the official docs.
