# Student kit: Lesson 1.1, How an LLM produces text

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 1

This kit holds the lesson's two experiments exactly as they were typed on the recording machine (2026-10-07), and the steps to run them in your own `quiz-forge` project from Lesson 0.3.

By the end of the lesson you can explain tokens and next-token generation, treat the context window as one budget, and count tokens, knowing why the counts differ by model.

**Quick check:** before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes.

## What's in the kit

| File | What it is |
|---|---|
| `quiz-forge/experiments/count_tokens.py` | Counts a file's tokens on Claude Haiku 4.5 and Claude Haiku 5.5 with the free token counting API; prints characters, tokens, characters per token and the share of each model's context window |
| `quiz-forge/experiments/next_token.py` | Streams a reply from Claude Haiku 4.5 with `max_tokens=20`, printing each piece followed by a bar (`\|`), then the stop reason and the usage |
| `quiz-forge-library.zip` | The course library, the same zip the lesson unzips: `library/ccao-f/v1/` with 14 lesson files and `MANIFEST.json` |

The course library is also in this course's materials repository, in `library/ccao-f/v1/`. Put `quiz-forge-library.zip` in your Downloads folder, or copy that folder into your project as `library/ccao-f/v1/`.

## Steps (the lesson's order)

Open your `quiz-forge` project in VS Code and a terminal in the project folder.

1. **Activate the environment.**
   - Linux, macOS, WSL: `source .venv/bin/activate`
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
2. **Unzip the course library** into the project.
   - Linux, macOS, WSL: `unzip -q ~/Downloads/quiz-forge-library.zip`
   - Windows PowerShell: `Expand-Archive $HOME\Downloads\quiz-forge-library.zip -DestinationPath .`
   - Check it: `ls library/ccao-f/v1` lists 14 lesson files and `MANIFEST.json`.
3. **Count tokens.** Create `experiments/count_tokens.py` (or copy it from the kit) and run it on one lesson:
   `python experiments/count_tokens.py library/ccao-f/v1/L1.3.md` (on macOS, use `python3` if `python` isn't found). Token counting is free.
4. **Watch generation.** Create `experiments/next_token.py` and run it: `python experiments/next_token.py`. This one calls the model: one Haiku 4.5 call of at most 20 output tokens, a tiny fraction of a cent.
5. **Commit:** `git add .`, then `git commit -m "Add the course library and token experiments"`, then `git log --oneline`.

## What the lesson printed

```
15,287 characters
claude-haiku-4-5: 4,351 tokens, 3.5 characters each, 2.2% of the window
claude-haiku-5-5: 5,772 tokens, 2.6 characters each, 0.6% of the window
```

```
A language model generates| text by processing| your| input through|
stop_reason: max_tokens
usage: 20 in, 20 out
```

Your counts should match for the same file and model (a count is an estimate and can change when Anthropic updates a tokenizer). The streamed text will differ each run, but it still stops at 20 output tokens with `stop_reason: max_tokens`. A piece between bars can hold more than one token.

## Key terms

| Term | Meaning |
|---|---|
| Token | The unit a model reads and writes: a word, part of a word, a character or a byte; for Claude, about 3.5 English characters on average |
| Tokenizer | The fixed rule that cuts text into a model's tokens; Claude Opus 4.7 and later models (Haiku 5.5 included) use a newer one, about 30% more tokens for the same text |
| Next-token generation | The model predicts one next token from everything before it, appends it, and repeats until it finishes (`end_turn`) or reaches `max_tokens` |
| Context window | The model's working memory for one request, input and output together, in tokens: 200k for Haiku 4.5, 1M for Haiku 5.5, Sonnet 5.5 and Opus 5.5 |
| `max_tokens` | Your cap on one reply's length; thinking counts inside it |

## Sources (checked 2026-10-08)
- Glossary, Tokens: https://platform.claude.com/docs/en/about-claude/glossary
- Context windows: https://platform.claude.com/docs/en/build-with-claude/context-windows
- Token counting: https://platform.claude.com/docs/en/build-with-claude/token-counting
- Models overview: https://platform.claude.com/docs/en/models/overview
- Pricing: https://platform.claude.com/docs/en/about-claude/pricing
