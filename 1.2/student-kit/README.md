# Student kit: Lesson 1.2, Sampling and non-determinism

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 2

This kit holds the lesson's two experiments exactly as they were typed on the recording machine (2026-10-07), and the steps to run them in your own `quiz-forge` project from Lessons 0.3 and 1.1.

By the end of the lesson you can explain temperature, top-p and top-k, expect different outputs from identical requests and test for it, and steer newer models without sampling parameters.

**Quick check:** before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes.

## What's in the kit

| File | What it is |
|---|---|
| `quiz-forge/experiments/sampling.py` | One prompt, three experiments: five calls to Claude Haiku 4.5 at the default temperature, five at temperature 0, and one call to Claude Haiku 5.5 at temperature 0, which is rejected with a 400 error and prints the message |
| `quiz-forge/experiments/check_questions.py` | Asks Claude Haiku 5.5 five times for a multiple-choice question about the library's `L1.3.md`, as structured output (`messages.parse` with a Pydantic model), and checks properties: four options, an answer index in range, a question mark at the end |

`check_questions.py` reads `library/ccao-f/v1/L1.3.md`, the course library you unzipped in Lesson 1.1 (it's also in this course's materials repository, in `library/ccao-f/v1/`).

## Steps (the lesson's order)

Open your `quiz-forge` project in VS Code and a terminal in the project folder.

1. **Activate the environment.**
   - Linux, macOS, WSL: `source .venv/bin/activate`
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
2. **Same prompt, three ways.** Create `experiments/sampling.py` (or copy it from the kit) and run it: `python experiments/sampling.py` (on macOS, use `python3` if `python` isn't found). That's ten tiny Haiku 4.5 calls and one rejected Haiku 5.5 call.
3. **Check properties.** Create `experiments/check_questions.py` and run it: `python experiments/check_questions.py`. Each run sends the whole lesson file (about 6,100 input tokens) to Haiku 5.5; all five cost well under a cent. `pydantic` is already installed: it came with the `anthropic` package.
4. **Commit:** `git add .`, then `git commit -m "Add the sampling experiments"`, then `git log --oneline`.

The whole hands-on cost about half a cent on the recording machine.

## What the lesson printed

```
Haiku 4.5, default temperature:
  What is the primary function of a token in the context of large language models like GPT?
  What is the primary function of a token in the context of language models and API usage?
  What is the primary purpose of tokens in the context of large language models like GPT?
  What is the primary function of access tokens in authentication systems?
  What is the primary purpose of tokens in the context of language models and AI?
Haiku 4.5, temperature 0:
  What is the primary function of tokens in the context of large language models like GPT?
  (the same question, five times)
Haiku 5.5, temperature 0:
  400: `temperature` is deprecated for this model.
```

```
1 PASS In the lesson's hands-on test, why did the course's rule pick Sonnet over Haiku for the job of writing 30 plain-English lesson-card lines?
2 PASS In Lesson 1.3, which model does the rule recommend starting with for a one-off, high-stakes job ...
3 PASS In Lesson 1.3, which model does the rule recommend starting with for a one-off job ...
4 PASS In the lesson's practice scenario, a legal operations lead must review one 60-page supplier contract ...
5 PASS In the lesson's practice scenario, a legal operations lead must review one 60-page supplier contract ...
```

Your questions will be worded differently, and that's the point of the lesson. At temperature 0 Haiku 4.5 usually repeats itself, but not always: in the rehearsal, temperature 0 gave a different wording from the recorded run. The 400 on Haiku 5.5 and the five PASS lines are what should repeat.

## Key terms

| Term | Meaning |
|---|---|
| Sampling | Picking the next token at random, weighted by the model's probabilities |
| Temperature | Reshapes the probabilities before the pick: low is sharper and more predictable, high is flatter and more varied; default 1 |
| top_k | Sample only from the k most likely next tokens |
| top_p (nucleus sampling) | Sample from the smallest set of tokens whose probabilities add up to p |
| Structured outputs | Constrain the reply to a JSON schema (`output_config.format`, or `messages.parse` with a Pydantic model) |

On models released after Claude Opus 4.6 (Haiku 5.5 included), temperature can only be 1, top_p only 0.99 or more, and any top_k is a 400 error. Steer them with the prompt, structured outputs and effort instead. Python SDK v1.0 removed the three parameters from the Messages methods, which is why `sampling.py` sends them in `extra_body`.

## Sources (checked 2026-10-08)
- Glossary, Temperature: https://platform.claude.com/docs/en/about-claude/glossary
- Messages API reference (temperature, top_k, top_p): https://platform.claude.com/docs/en/api/messages/create
- Claude Haiku 5.5 migration guide, Remove sampling parameters: https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide
- API release notes (Python SDK v1.0): https://platform.claude.com/docs/en/release-notes/overview
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
