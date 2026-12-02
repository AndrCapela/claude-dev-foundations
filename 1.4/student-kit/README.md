# Student kit: Lesson 1.4, Reading the response, and conversations

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 4

This kit holds the lesson's files exactly as they were typed on the recording machine (2026-10-08), and the steps to run them in your own `quiz-forge` project from Lessons 0.3 to 1.3.

By the end of the lesson you can read a response (content, stop reason, usage, request ID), handle every stop reason, and hold a conversation on a stateless API.

**Quick check:** before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes.

## What's in the kit

| File | What it is |
|---|---|
| `quiz-forge/experiments/read_response.py` | One call; saves the whole message as JSON in `runs/message.json`, then prints each content block with its type, `stop_reason`, `usage` and the request id (`message._request_id`) |
| `quiz-forge/experiments/stop_reasons.py` | `handle()`: a `match` on `stop_reason` with a case for every value (`end_turn`, `stop_sequence`, `max_tokens`, `model_context_window_exceeded`, `tool_use`, `pause_turn`, `refusal`). `ask()` sends one prompt four ways: plain, `max_tokens=15`, `stop_sequences=["B)"]`, and a forced tool call (`tool_choice`) |
| `quiz-forge/experiments/chat.py` | A three-turn conversation: the `messages` list grows with every user turn and every assistant reply, and the whole list is sent on every call. Then a fresh call without the history |

## Steps (the lesson's order)

Open your `quiz-forge` project in VS Code and a terminal in the project folder. The `runs/` folder and its `.gitignore` line come from Lesson 1.3; if you skipped it, run `mkdir runs` and add `runs/` to `.gitignore`.

1. **Activate the environment.**
   - Linux, macOS, WSL: `source .venv/bin/activate`
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
2. **Read a whole response.** Create `experiments/read_response.py` (or copy it from the kit) and run `python experiments/read_response.py` (on macOS, use `python3` if `python` isn't found). Then open `runs/message.json` in the editor and read it from top to bottom.
3. **Every stop reason.** Create `experiments/stop_reasons.py` and run `python experiments/stop_reasons.py`. Four calls, one after another.
4. **A conversation.** Create `experiments/chat.py` and run `python experiments/chat.py`.
5. **Commit:** `git status --short`, `git add .`, `git commit -m "Read responses, handle stop reasons, keep a conversation"`, then `git log --oneline`.

The whole hands-on cost less than half a cent on the recording machine: nine small Claude Haiku 4.5 calls.

## What the lesson printed

`python experiments/read_response.py`:

```
[text block]
# HTTP Status Codes Quiz

**Question:** What does the HTTP status code 429 indicate?

A) The server is temporarily unavailable for maintenance
B) The request has been rejected due to rate limiting
C) The requested resource has permanently moved to a new URL
D) The client request is missing required authentication credentials

**Correct Answer:** B) The request has been rejected due to rate limiting
stop_reason: end_turn
usage: 20 in, 92 out
request id: req_...
```

`runs/message.json` (shortened): `"id": "msg_..."`, `"content": [ { "citations": null, "text": "...", "type": "text" } ]`, `"model": "claude-haiku-4-5-20251001"`, `"role": "assistant"`, `"stop_details": null`, `"stop_reason": "end_turn"`, `"stop_sequence": null`, `"type": "message"`, `"usage": { ... "input_tokens": 20, "output_tokens": 92, ... }`. The message id (`msg_...`) and the request id (`req_...`) are different values: the request id comes from the `request-id` response header.

`python experiments/stop_reasons.py`:

```
--- plain: end_turn, 20 in, 108 out
    finished: use the text
    '**Correct Answer: B) Too Many Requests**'
--- tiny cap: max_tokens, 20 in, 15 out
    truncated: raise max_tokens or continue, never save it as complete
    'estion:** What does the HTTP status code'
--- stop sequence: stop_sequence, 20 in, 43 out
    stopped at 'B)': use the text
    'imely response from an upstream server\n\n'
--- tool: tool_use, 669 in, 84 out
    run the tool, then send back a tool_result
    {'question': 'Which HTTP status code indicates that a resource has been permanently moved to a new URL?\nA) 301 Moved Permanently\nB) 302 Found\nC) 304 Not Modified\nD) 307 Temporary Redirect'}
```

The tool definition counts as input, which is why the last call has 669 input tokens. `refusal` and `pause_turn` aren't triggered in the lesson (a refusal needs a request that trips a safety classifier; `pause_turn` needs a server tool such as web search, which comes later in the course); `handle()` has a case for each, and the docs show them.

`python experiments/chat.py` (shortened):

```
> Write one quiz question about HTTP status codes. Reply with the question only, no options.
What does an HTTP 429 status code indicate, and in what scenario would a server send this response to a client?
  [25 in, 28 out]

> Make it harder. Same format.
Explain the difference between HTTP status codes 307 (Temporary Redirect) and 303 (See Other) ...
  [63 in, 55 out]

> What was your first question? Quote it.
"What does an HTTP 429 status code indicate, and in what scenario would a server send this response to a client?"
  [130 in, 29 out]

Fresh call, no history: I don't have access to information about what your first question to me was. ...
```

Your questions will be worded differently. What should repeat: the stop reasons, `max_tokens` with exactly 15 output tokens, the jump in input tokens when a tool is defined, input tokens that grow with every turn, and a fresh call that can't quote the first question.

## Key terms

| Term | Meaning |
|---|---|
| Content block | One typed piece of the reply's `content` list: `text`, `tool_use`, `thinking`, and more |
| stop_reason | Why Claude stopped: `end_turn`, `max_tokens`, `stop_sequence`, `tool_use`, `pause_turn`, `refusal`, `model_context_window_exceeded` |
| usage | The tokens the call used: `input_tokens`, `output_tokens`, and the cache fields |
| Request ID | The `request-id` response header (`_request_id` in the Python SDK): quote it to support |
| Stateless API | The server keeps no conversation: every call sends the whole history in `messages` |

Check `stop_reason` before you trust the text. On `max_tokens`, raise the cap or continue the response, and never save it as complete. A `refusal` is a normal HTTP 200 response, not an error: read `stop_details` (`category`, `explanation`; display the explanation, don't parse it) and retry on a fallback model or change the request. Stop reasons belong to successful responses; errors are HTTP 4xx and 5xx.

## Sources (checked 2026-10-08)

- Stop reasons and fallback (quick reference, refusal, pause_turn, stop reasons vs. errors): https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
- Refusals and fallback (`stop_details`): https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
- Working with the Messages API ("The Messages API is stateless"): https://platform.claude.com/docs/en/build-with-claude/working-with-messages
- Create a Message (the response object): https://platform.claude.com/docs/en/api/messages/create
- Errors (the `request-id` header): https://platform.claude.com/docs/en/api/errors
