# Lesson 1.3: REST, JSON and the Messages API

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 3 · 15:49

## Description

Underneath every SDK call is one HTTP request: a method, a URL, three headers and a JSON body. Send that request yourself with curl and get `HTTP 200`. Drop `max_tokens` and get a 400, empty the key and get a 401. Then send the same request with the Python SDK and with the TypeScript SDK, and see what the SDK adds: headers, types, retries, timeouts and typed errors. Read the API overview, the errors page and the Messages API reference in Anthropic's docs, and leave able to build a valid request from `model`, `max_tokens`, `system` and `messages`.

## Learning outcomes

By the end of this lesson you can:

1. Read an HTTP request and its status code.
2. Call Claude with curl, Python and TypeScript.
3. Build a valid Messages API request.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:45 | Why it matters |
| 01:29 | One request, piece by piece |
| 03:44 | Straight from the source |
| 06:30 | Hands-on: one request, three ways |
| 13:46 | Exam angle |
| 15:00 | Recap and quick check |

## Key terms

- **REST API:** an API you call with plain HTTP requests to URLs. Claude's is at `https://api.anthropic.com`.
- **HTTP request:** a method (`POST`), a URL (`/v1/messages`), headers (the key, the API version, the content type) and a JSON body.
- **Status code:** the three-digit result. 2xx means it worked, 4xx means fix your request, 5xx means the server had a problem.
- **JSON:** the text format of the request and response bodies: names and values inside curly braces.
- **SDK:** the official client library. It builds and sends the requests for you, with headers, typed objects, retries, timeouts, typed errors and streaming helpers.

## What you build

- `experiments/request.json` and `experiments/raw_call.sh`: the request body (`model`, `max_tokens`, `system`, `messages`) sent to `POST /v1/messages` with curl and three headers. The key is loaded from `.env` into the shell without printing it. `HTTP 200`, the reply saved to `runs/reply.json`, and the `request-id` header.
- The same request broken on purpose: without `max_tokens` it gets `400 invalid_request_error`, and with an empty key it gets `401 authentication_error`.
- `experiments/sdk_call.py`: the same request with the Python SDK. It prints the text, the stop reason, the usage (29 in, 52 out), the request id and `max_retries` (2), then calls a model that doesn't exist and catches the `NotFoundError` (404).
- Node.js installed with nvm, a `ts/` package with `@anthropic-ai/sdk`, and `ts/generate.ts`, the same request with the TypeScript SDK, run with `node --env-file=.env`.
- All of it committed to `quiz-forge`, with `runs/` and `node_modules/` in `.gitignore`.

Spend: three small Claude Haiku 4.5 calls, about a tenth of a cent. The 400, 401 and 404 errors are not billed. The student kit has every file and the steps for Windows, macOS and Linux.

A `system` prompt is a top-level parameter of the request, not a message with the role "system" in `messages`. A 4xx means fix the request, and sending the same request again won't help. Most examples send the key in `x-api-key`. The current API overview lists `Authorization: Bearer` first and calls `x-api-key` the legacy fallback. Both work.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08)

- Claude docs, **API overview** (the RESTful API at api.anthropic.com, the request headers, client SDKs): https://platform.claude.com/docs/en/api/overview
- Claude docs, **Errors** (HTTP error codes, the error shape): https://platform.claude.com/docs/en/api/errors
- Claude docs, **Create a Message** (`max_tokens`, `messages`, `model`, `system`): https://platform.claude.com/docs/en/api/messages/create
- Claude docs, **TypeScript SDK** (install, requirements, retries): https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript
- Claude docs, **Python SDK**: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python
- Node.js downloads: https://nodejs.org · nvm: https://github.com/nvm-sh/nvm
- **Claude Certified Developer – Foundations Exam Guide**, §6: skills D5.2, Technical Fundamentals; D2.3, Claude API Mechanics; D2.4, Software Engineering Foundations.

API details change. Always confirm current details in the official docs.
