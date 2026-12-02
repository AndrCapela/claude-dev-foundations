# Lesson 1.4: Reading the response, and conversations

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 4 · 14:23

## Description

Three turns with Claude, and on the third it quotes its first question word for word. Then a fresh call without the history has no idea. Read a whole Messages API response field by field: the content blocks, `stop_reason`, `stop_details`, `usage`, and the request ID from the response headers. Handle every stop reason with one `match` statement, and see four of them for real: `end_turn`, `max_tokens`, `stop_sequence` and `tool_use`. Check the stop reasons and refusals in Anthropic's docs, and hold a conversation on an API that remembers nothing.

## Learning outcomes

By the end of this lesson you can:

1. Read a response: its content, stop reason, usage and request ID.
2. Handle every stop reason.
3. Hold a conversation on a stateless API.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:47 | Why it matters |
| 01:27 | The response, piece by piece |
| 03:33 | Straight from the source |
| 05:59 | Hands-on: read it, handle it, keep talking |
| 12:22 | Exam angle |
| 13:35 | Recap and quick check |

## Key terms

- **Content block:** one typed piece of the reply's `content` list: `text`, `tool_use`, `thinking`, and more.
- **stop_reason:** why Claude stopped: `end_turn`, `max_tokens`, `stop_sequence`, `tool_use`, `pause_turn`, `refusal` or `model_context_window_exceeded`. Check it before you trust the text.
- **usage:** the tokens the call used: `input_tokens`, `output_tokens`, and the cache fields. It's what you're billed for.
- **Request ID:** the `request-id` response header (`_request_id` in the Python SDK). Log it with every call, and quote it to support.
- **Stateless API:** the server keeps no conversation. Every call sends the whole history in `messages`.

## What you build

- `experiments/read_response.py`: one call to Claude Haiku 4.5. It saves the whole message as JSON in `runs/message.json`, then prints each content block with its type, `stop_reason: end_turn`, `usage: 20 in, 92 out`, and the request ID. The message ID (`msg_...`) and the request ID (`req_...`) are different values.
- `experiments/stop_reasons.py`: `handle()`, a `match` on `stop_reason` with a case for every value, and `ask()`, which sends one prompt four ways. Plain gives `end_turn`. A cap of 15 tokens gives `max_tokens` with exactly 15 output tokens, and the text stops mid-word. `stop_sequences=["B)"]` gives `stop_sequence`. A forced tool call (`tool_choice`) gives `tool_use`, and 669 input tokens, because the tool definition is input too.
- `experiments/chat.py`: a three-turn conversation. The `messages` list grows with every user turn and every assistant reply, and the whole list is sent on every call: 25, then 63, then 130 input tokens. On turn three Claude quotes its first question. A fresh call without the history can't.
- All three, committed to `quiz-forge`.

Spend: nine small Claude Haiku 4.5 calls, less than half a cent. The student kit has every file and the steps for Windows, macOS and Linux.

On `max_tokens`, raise the cap or continue the response, and never save it as complete. A `refusal` is a normal HTTP 200 response, not an error. Read `stop_details` (`category`, `explanation`), display the explanation without parsing it, and retry on a fallback model or change the request. `pause_turn` comes from server tools such as web search, which come later in the course. Stop reasons belong to successful responses. Errors are HTTP 4xx and 5xx, with an error body.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08)

- Claude docs, **Handling stop reasons** (the quick reference, refusal, `pause_turn`, stop reasons vs. errors): https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
- Claude docs, **Refusals and fallback** (`stop_details`): https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
- Claude docs, **Working with the Messages API** ("The Messages API is stateless"): https://platform.claude.com/docs/en/build-with-claude/working-with-messages
- Claude docs, **Create a Message** (the response object): https://platform.claude.com/docs/en/api/messages/create
- Claude docs, **Errors** (the `request-id` header): https://platform.claude.com/docs/en/api/errors
- **Claude Certified Developer – Foundations Exam Guide**, §6: skill D2.3, Claude API Mechanics.

API details change. Always confirm current details in the official docs.
