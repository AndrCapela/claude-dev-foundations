# Student kit: Lesson 1.3, REST, JSON and the Messages API

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 3

This kit holds the lesson's files exactly as they were typed on the recording machine (2026-10-08), and the steps to run them in your own `quiz-forge` project from Lessons 0.3 to 1.2.

By the end of the lesson you can read an HTTP request and its status code, call Claude with curl, Python and TypeScript, and build a valid Messages API request.

**Quick check:** before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes.

## What's in the kit

| File | What it is |
|---|---|
| `quiz-forge/experiments/request.json` | The request body: `model`, `max_tokens`, `system` and `messages` |
| `quiz-forge/experiments/raw_call.sh` | Sends a JSON file to `POST https://api.anthropic.com/v1/messages` with curl and the three headers; saves the response headers to `runs/headers.txt`, the body to `runs/reply.json`, and prints the status code |
| `quiz-forge/experiments/no_max_tokens.json` | The same request without `max_tokens`, made on camera with `grep -v` (it gets a 400) |
| `quiz-forge/experiments/sdk_call.py` | The same request with the Python SDK: prints the text, the stop reason, the usage, the request id and `max_retries`, then calls a model that doesn't exist and catches the `NotFoundError` (404) |
| `quiz-forge/ts/generate.ts` | The same request with the TypeScript SDK |
| `quiz-forge/ts/package.json`, `package-lock.json` | The `ts/` package: `"type": "module"` and `@anthropic-ai/sdk` 0.132.0 |

## Steps (the lesson's order)

Open your `quiz-forge` project in VS Code and a terminal in the project folder.

1. **Activate the environment** and make a folder for the responses.
   - Linux, macOS, WSL: `source .venv/bin/activate`, then `mkdir runs` and `echo "runs/" >> .gitignore`
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`, then `mkdir runs` and `Add-Content .gitignore "runs/"`
2. **The request.** Create `experiments/request.json` and `experiments/raw_call.sh` (or copy them from the kit).
3. **Send it with curl.** Load the key from `.env` into this terminal without printing it, then send the file:
   - Linux, macOS, WSL:
     ```bash
     set -a; source .env; set +a
     bash experiments/raw_call.sh experiments/request.json
     grep -i request-id runs/headers.txt
     ```
   - Windows PowerShell (`curl.exe` ships with Windows 10 and 11; `raw_call.sh` needs bash, so the same command is written out):
     ```powershell
     Get-Content .env | ForEach-Object { if ($_ -match '^\s*([^#=]+)=(.*)$') { Set-Item "env:$($matches[1].Trim())" $matches[2].Trim() } }
     curl.exe -s https://api.anthropic.com/v1/messages -H "content-type: application/json" -H "x-api-key: $env:ANTHROPIC_API_KEY" -H "anthropic-version: 2023-06-01" -d "@experiments/request.json" -D runs/headers.txt -o runs/reply.json -w "HTTP %{http_code}\n"
     Select-String -Pattern request-id runs/headers.txt
     ```
   You should see `HTTP 200`. Open `runs/reply.json` and format it (Shift+Alt+F on Windows, Ctrl+Shift+I on Linux, Shift+Option+F on macOS).
4. **Break it on purpose.**
   - Without `max_tokens`: `grep -v max_tokens experiments/request.json > experiments/no_max_tokens.json` (PowerShell: `Select-String -NotMatch max_tokens experiments/request.json | ForEach-Object Line | Set-Content experiments/no_max_tokens.json`), send that file the same way, then `python -m json.tool runs/reply.json`. You get `HTTP 400` and `invalid_request_error`, `max_tokens: Field required`.
   - With an empty key, for one command only: `ANTHROPIC_API_KEY= bash experiments/raw_call.sh experiments/request.json`, then `python -m json.tool runs/reply.json`. You get `HTTP 401` and `authentication_error`, `x-api-key header is required`. In PowerShell, set `$env:ANTHROPIC_API_KEY = ""`, run the `curl.exe` line, then load `.env` again with the first line of step 3.
5. **The Python SDK.** Create `experiments/sdk_call.py` and run it: `python experiments/sdk_call.py` (on macOS, use `python3` if `python` isn't found).
6. **Node.js.**
   - Linux, macOS, WSL (the lesson's way, with nvm):
     ```bash
     curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash
     source ~/.bashrc
     nvm install --lts
     node --version
     ```
     On macOS with zsh, run `source ~/.zshrc` instead of `source ~/.bashrc`.
   - Windows: download the LTS installer (Node.js 24) from https://nodejs.org, run it with the default options, then open a new PowerShell window and run `node --version`.
7. **The TypeScript SDK.**
   ```bash
   mkdir ts && cd ts
   npm init -y
   npm pkg set type=module
   npm install @anthropic-ai/sdk
   cd ..
   ```
   Create `ts/generate.ts`, then run it from the project folder: `node --env-file=.env ts/generate.ts`. Node 24 runs TypeScript files directly, and `--env-file` reads the key from `.env`.
8. **Commit:** `echo "node_modules/" >> .gitignore` (PowerShell: `Add-Content .gitignore "node_modules/"`), `git status --short`, `git add .`, then `git commit -m "Call the Messages API with curl, Python and TypeScript"`, then `git log --oneline`.

The whole hands-on cost about a tenth of a cent on the recording machine: three small Claude Haiku 4.5 calls. The 400, 401 and 404 errors are not billed.

## What the lesson printed

curl, `runs/reply.json` (formatted, shortened):

```
"model": "claude-haiku-4-5-20251001",
"content": [ { "type": "text", "text": "Which HTTP status code indicates that a request was successful and the server has returned the requested data?\n\nA) 201 Created\nB) 200 OK\nC) 204 No Content\nD) 206 Partial Content" } ],
"stop_reason": "end_turn",
"usage": { "input_tokens": 29, ... }
```

`python experiments/sdk_call.py`:

```
Which HTTP status code indicates that a request was successful and the server has returned the requested data?

a) 201 Created
b) 200 OK
c) 204 No Content
d) 202 Accepted
stop_reason: end_turn
usage: 29 in, 52 out
request id: req_...
retries: 2
404: model: claude-haiku-4-6
```

`node --env-file=.env ts/generate.ts`: the same kind of question, `stop_reason: end_turn`, `usage: 29 in, 52 out`, and a request id.

Your question will be worded differently. The status codes, the error messages and the input token count (29) are what should repeat.

## Key terms

| Term | Meaning |
|---|---|
| REST API | An API you call with plain HTTP requests to URLs |
| HTTP request | A method, a URL, headers and a body, sent to a server |
| Status code | The three-digit result: 2xx worked, 4xx fix your request, 5xx the server's side |
| JSON | Text data: names and values inside curly braces |
| SDK | A library that builds and sends the requests for you: headers, typed objects, retries, timeouts, typed errors, streaming helpers |

A `system` prompt is a top-level parameter of the request, not a message with the role "system" in `messages`: that gets a 400. A 4xx means fix the request; sending the same request again won't help. Most examples send the key in `x-api-key`; the current API overview lists `Authorization: Bearer` first and calls `x-api-key` the legacy fallback. Both work.

## Sources (checked 2026-10-08)

- API overview (RESTful API at api.anthropic.com, the request headers, client SDKs): https://platform.claude.com/docs/en/api/overview
- Errors (HTTP error codes, error shape): https://platform.claude.com/docs/en/api/errors
- Create a Message (`max_tokens`, `messages`, `system`): https://platform.claude.com/docs/en/api/messages/create
- TypeScript SDK (install, requirements, retries): https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript
- Python SDK: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python
- Node.js downloads: https://nodejs.org · nvm: https://github.com/nvm-sh/nvm
