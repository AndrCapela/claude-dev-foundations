# Lesson 1.5: Streaming, async and websockets

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 5 · 16:06

## Description

A reply stops halfway through a quiz question: the stream broke. Then the rest picks up mid-line, as if nothing happened. Read a Messages API stream as raw server-sent events, from `message_start` to `message_stop`, and let the Python SDK assemble them into the final message. Break a stream on purpose, keep the partial text, and resume it. Then run six calls at once with the async client and a semaphore that keeps three in flight, so a burst doesn't turn into 429s. Check the streaming, SDK and rate-limit pages in Anthropic's docs, and compare SSE, WebSockets and polling for a realtime feature.

## Learning outcomes

By the end of this lesson you can:

1. Stream a reply, event by event.
2. Recover a stream that breaks partway.
3. Run calls at once, with a limit.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:43 | Why it matters |
| 01:30 | One reply, many events |
| 04:16 | Straight from the source |
| 06:42 | Hands-on: stream it, break it, run many |
| 14:14 | Exam angle |
| 15:24 | Recap and quick check |

## Key terms

- **SSE (server-sent events):** one HTTP response that stays open and carries `event:` and `data:` lines, one way, server to client (`text/event-stream`).
- **Stream event:** one typed message in the stream: `message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta`, `message_stop`, `ping`, or `error`.
- **Async client:** `AsyncAnthropic`. One program waits on many calls at once with `async` and `await`.
- **Semaphore:** a counter that caps how many calls run at the same time.
- **WebSocket:** one connection that stays open both ways. Polling asks again on a timer.

## What you build

- `experiments/stream_request.json`: Lesson 1.3's request with `"stream": true`, sent with `raw_call.sh`. The reply is `HTTP 200` with `content-type: text/event-stream`, and `runs/reply.json` holds the events: `message_start` with empty content, `content_block_start`, `ping`, the `content_block_delta` events with the text, `content_block_stop`, `message_delta` with `stop_reason` and the cumulative `usage`, and `message_stop`.
- `experiments/stream.py`: `client.messages.stream(...)` prints the text as it arrives, then `get_final_message()` gives the assembled message: first text after 6.07 s, the whole reply after 7.30 s, `end_turn`, one block, 138 output tokens.
- `experiments/resume.py`: the stream breaks after 13 chunks (a stand-in `ConnectionError`, because a real drop can't be produced on cue), keeps 141 characters, and resumes by sending the partial reply back as the start of the assistant turn. The rest picks up mid-line: `end_turn`, 125 more tokens.
- `experiments/many.py`: `AsyncAnthropic`, `asyncio.Semaphore(3)` and `asyncio.gather` over six topics. Three start at once, and each one that finishes lets the next start: 6 calls, 6.31 s of waiting, 2.20 s on the clock.
- All four, committed to `quiz-forge`.

Spend: ten small Claude Haiku 4.5 calls, less than a cent. The student kit has every file and the steps for Windows, macOS and Linux.

The resume path depends on the model. Claude 4.5 and earlier: the partial reply as the start of the assistant turn, with no trailing whitespace. Claude 4.6 and later: a user message that contains the partial reply and asks to continue. Tool use and thinking blocks can't be resumed partway, so resume from the most recent text block. WebSockets and polling are compared, not built: the Messages API streams over SSE, and a WebSocket or polling sits between your own server and your users.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08)

- Claude docs, **Streaming messages** (`"stream": true`, the event flow, cumulative usage, error events, error recovery): https://platform.claude.com/docs/en/build-with-claude/streaming
- Claude docs, **Python SDK** (sync and async clients): https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python
- Claude docs, **Rate limits** (429 with `retry-after`): https://platform.claude.com/docs/en/api/rate-limits
- Claude docs, **Errors** (`rate_limit_error`, `overloaded_error`): https://platform.claude.com/docs/en/api/errors
- **Claude Certified Developer – Foundations Exam Guide**, §6: skills D5.2 (Technical Fundamentals), D2.3 and D2.4.

API details change. Always confirm current details in the official docs.
