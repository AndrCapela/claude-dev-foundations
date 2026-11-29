# Lesson 1.2: Sampling and non-determinism

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 2 · 11:35

## Description

Send the same prompt five times and get five different questions. Set temperature to 0 and the question repeats. Try that on a newer model and you get a 400 error. See how Claude picks each token from a probability distribution, what temperature, top-k and top-p change, and why identical requests can still return different text. Read the rules in Anthropic's docs, including the newer models that fix sampling. Then build a check that accepts different wording on every run and still tests what must hold.

## Learning outcomes

By the end of this lesson you can:

1. Explain temperature, top-p and top-k.
2. Expect different outputs, and test for it.
3. Steer newer models without sampling parameters.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:41 | Why it matters |
| 01:25 | Sampling, one token at a time |
| 03:23 | Straight from the source |
| 05:55 | Hands-on: same prompt, five answers |
| 09:32 | Exam angle |
| 10:56 | Recap and quick check |

## Key terms

- **Sampling:** picking the next token at random, weighted by the model's probabilities.
- **Temperature:** reshapes the probabilities before the pick. Low is sharper and more predictable, high is flatter and more varied. The default is 1.
- **top_k:** sample only from the k most likely next tokens.
- **top_p** (nucleus sampling): sample from the smallest set of tokens whose probabilities add up to p.
- **Structured outputs:** constrain the reply to a JSON schema (`output_config.format`, or `messages.parse` with a Pydantic model).

## What you build

- `experiments/sampling.py`: one prompt sent three ways. Five calls to Claude Haiku 4.5 at the default temperature gave five different questions. Five calls at temperature 0 (sent in `extra_body`, because Python SDK v1.0 no longer takes it as an argument) gave the same question five times. One call to Claude Haiku 5.5 at temperature 0 returned `400: temperature is deprecated for this model.`
- `experiments/check_questions.py`: five calls to Claude Haiku 5.5 with `messages.parse` and a Pydantic `Question` model. Each run checks properties (four options, an answer index in range, a question mark at the end) instead of exact text: five different questions, five `PASS` lines.
- Both experiments, committed to `quiz-forge`.

Spend: 10 tiny Haiku 4.5 calls and 5 Haiku 5.5 calls of about 6,100 input tokens each, about half a cent. The rejected call is not billed. The student kit has both scripts and the steps.

On models released after Claude Opus 4.6, temperature can only be 1, top_p only 0.99 or more, and any top_k is a 400 error. Steer those models with the prompt, structured outputs and effort.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08)

- Claude docs, **Glossary**, "Temperature": https://platform.claude.com/docs/en/about-claude/glossary
- Claude docs, **Messages API reference** (`temperature`, `top_k`, `top_p`): https://platform.claude.com/docs/en/api/messages/create
- Claude docs, **Claude Haiku 5.5 migration guide**, "Remove sampling parameters": https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide
- Claude docs, **API release notes** (Python SDK v1.0): https://platform.claude.com/docs/en/release-notes/overview
- Claude docs, **Structured outputs**: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- **Claude Certified Developer – Foundations Exam Guide**, §6: skill D5.1, LLM Fundamentals (Model Selection and Optimization).

Model details change. Always confirm current details in the official docs.
