# Student kit: Lesson 1.5, Streaming, async and websockets

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 5

This kit holds the lesson's files exactly as they were typed on the recording machine (2026-10-08), and the steps to run them in your own `quiz-forge` project from Lessons 0.3 to 1.4.

By the end of the lesson you can stream a reply event by event, recover a stream that breaks partway, and run many calls at once with a limit.

**Quick check:** before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes.

## What's in the kit

| File | What it is |
|---|---|
| `quiz-forge/experiments/stream_request.json` | Lesson 1.3's `request.json` with one more field: `"stream": true` |
| `quiz-forge/experiments/stream.py` | `client.messages.stream(...)`: prints `text_stream` as it arrives, times the first text, then `get_final_message()` for the assembled message (`stop_reason`, blocks, output tokens) |
| `quiz-forge/experiments/resume.py` | A stream that breaks on purpose after 13 chunks (a stand-in `ConnectionError`), keeps the partial text, and resumes by sending it back as the start of the assistant turn (the path for Claude 4.5 and earlier) |
| `quiz-forge/experiments/many.py` | `AsyncAnthropic`, `asyncio.Semaphore(3)` and `asyncio.gather` over six topics: at most three calls in flight, each one done lets the next start |

`experiments/raw_call.sh` comes from Lesson 1.3; it posts a JSON file with curl and saves `runs/headers.txt` and `runs/reply.json`.

## Steps (the lesson's order)

Open your `quiz-forge` project in VS Code and a terminal in the project folder.

1. **Activate the environment.**
   - Linux, macOS, WSL: `source .venv/bin/activate`
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
2. **The raw stream.** `cp experiments/request.json experiments/stream_request.json`, add `"stream": true` (or copy the kit's file), then:
   - `bash experiments/raw_call.sh experiments/stream_request.json` (Windows: run it in Git Bash or WSL)
   - `grep -i content-type runs/headers.txt`
   - `head -n 14 runs/reply.json`, then `tail -n 9 runs/reply.json`
3. **Stream with the SDK.** Create `experiments/stream.py` and run `python experiments/stream.py` (on macOS, use `python3` if `python` isn't found).
4. **Recover a broken stream.** Create `experiments/resume.py` and run `python experiments/resume.py`.
5. **Many calls at once, with a limit.** Create `experiments/many.py` and run `python experiments/many.py`.
6. **Commit:** `git status --short`, `git add .`, `git commit -m "Stream replies, resume a broken stream, run calls at once"`, then `git log --oneline`.

The whole hands-on cost less than a cent on the recording machine: ten small Claude Haiku 4.5 calls.

## What the lesson printed

`bash experiments/raw_call.sh experiments/stream_request.json` printed `HTTP 200`, and `runs/headers.txt` holds `content-type: text/event-stream; charset=utf-8`. `runs/reply.json` is a list of events, each an `event:` line and a `data:` line (shortened):

```
event: message_start
data: {"type":"message_start","message":{"model":"claude-haiku-4-5-20251001","id":"msg_...", ... "content":[], ... "usage":{"input_tokens":29, ... "output_tokens":1, ...}}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: ping
data: {"type": "ping"}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" HTTP status code indicates"}}
...
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn","stop_sequence":null, ...},"usage":{"input_tokens":29, ... "output_tokens":51}}

event: message_stop
data: {"type":"message_stop"}
```

`python experiments/stream.py` (the question is shortened):

```
# HTTP Status Codes Quiz
**Question:** Which HTTP status code indicates that a request was successful and the server has returned the requested data?
A) 301 Moved Permanently
...
first text after 6.07 s, whole reply after 7.30 s
stop_reason: end_turn | blocks: 1 | output tokens: 138
```

`python experiments/resume.py` (shortened):

```
# HTTP Status Code Quiz
**Question: What does HTTP status code 429 indicate?**
A) The requested resource has permanently moved to a new URL
--- stream broke: the network dropped; kept 141 characters ---
B) The server is temporarily unable to handle the request due to maintenance
C) The client has made too many requests in a given time period
D) The request lacks valid authentication credentials
...
--- resumed: end_turn, 125 more tokens ---
```

`python experiments/many.py`:

```
 0.00 s  start  HTTP status codes
 0.02 s  start  JSON
 0.02 s  start  REST
 1.26 s  done   HTTP status codes (1.26 s)
 1.26 s  start  TCP
 1.33 s  done   JSON (1.31 s)
 1.33 s  start  DNS
 1.37 s  done   REST (1.34 s)
 1.37 s  start  TLS
 2.06 s  done   TLS (0.70 s)
 2.09 s  done   DNS (0.76 s)
 2.20 s  done   TCP (0.94 s)

6 calls, 6.31 s of waiting, 2.20 s on the clock
```

Your questions and timings will differ. What should repeat: the event order, `stop_reason` and the cumulative `usage` in `message_delta`, a resumed reply that picks up where the partial text ended, three calls starting at once with each finished call letting the next one start, and wall time well under the total waiting.

## Key terms

| Term | Meaning |
|---|---|
| SSE (server-sent events) | One HTTP response that stays open and carries `event:` and `data:` lines, one way, server to client (`text/event-stream`) |
| Stream event | One typed message in the stream: `message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta`, `message_stop`, `ping`, `error` |
| Async client | `AsyncAnthropic`: one program waits on many calls at once with `async` and `await` |
| Semaphore | A counter that caps how many calls run at the same time |
| WebSocket | One connection that stays open both ways; polling asks again on a timer |

When a stream breaks: keep the partial text and send a continuation. Claude 4.5 and earlier: the partial reply as the start of the assistant turn, with no trailing whitespace. Claude 4.6 and later: a user message that contains the partial reply and asks to continue. Tool use and thinking blocks can't be resumed partway; resume from the most recent text block. Cap concurrency so a burst doesn't turn into 429s; a 429 names the limit and carries a `retry-after` header.

## Sources (checked 2026-10-08)

- Streaming messages (event flow, error recovery): https://platform.claude.com/docs/en/build-with-claude/streaming
- Python SDK (sync and async clients): https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python
- Rate limits (429, `retry-after`): https://platform.claude.com/docs/en/api/rate-limits
- Errors (`rate_limit_error`, `overloaded_error`): https://platform.claude.com/docs/en/api/errors
