# Student kit: Lesson 1.6, Choosing a model

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 6

This kit holds the lesson's files exactly as they were typed on the recording machine (2026-10-08), and the steps to run them in your own `quiz-forge` project from Lessons 0.3 to 1.5.

By the end of the lesson you can match the model to the job, list models and pin a version, and upgrade without breaking things.

**Quick check:** before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes.

## What's in the kit

| File | What it is |
|---|---|
| `quiz-forge/experiments/models.py` | `client.models.list()`: every model your key can use, newest first, with its line and its input and output limits. Then `models.retrieve("claude-haiku-4-5")` shows which snapshot the alias points to, and a call through the alias shows the model that answered |
| `quiz-forge/experiments/compare.py` | One quiz-question task sent to four models (Haiku 4.5, Haiku 5.5, Sonnet 5.5, Opus 5.5): seconds, input and output tokens, the cost from the pricing page's prices, and the question each one wrote |
| `quiz-forge/experiments/upgrade.py` | Two Haiku 4.5 habits (`temperature`, an assistant prefill) and the migrated request, sent to Haiku 4.5, Haiku 5.5 and a retired model, with the status code and error message for each |

## Steps (the lesson's order)

Open your `quiz-forge` project in VS Code and a terminal in the project folder.

1. **Activate the environment.**
   - Linux, macOS, WSL: `source .venv/bin/activate`
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
2. **List the models.** Create `experiments/models.py` (or copy it from the kit) and run `python experiments/models.py` (on macOS, use `python3` if `python` isn't found).
3. **Compare four models.** Create `experiments/compare.py` and run `python experiments/compare.py`.
4. **Check an upgrade.** Create `experiments/upgrade.py` and run `python experiments/upgrade.py`.
5. **Commit:** `git status --short`, `git add .`, `git commit -m "List models, compare four, check an upgrade"`, then `git log --oneline`.

The whole hands-on cost less than a cent on the recording machine. The 400 and 404 errors in `upgrade.py` aren't billed.

## What the lesson printed

`python experiments/models.py` (shortened; your list depends on your account and the date):

```
claude-haiku-5-5             haiku   1,000,000 in  128,000 out
claude-sonnet-5-5            sonnet  1,000,000 in  128,000 out
claude-opus-5-5              opus    1,000,000 in  128,000 out
...
claude-opus-4-5-20251101     opus      200,000 in   64,000 out
claude-haiku-4-5-20251001    haiku     200,000 in   64,000 out
claude-sonnet-4-5-20250929   sonnet    200,000 in   64,000 out

claude-haiku-4-5 is claude-haiku-4-5-20251001 | active
the reply came from: claude-haiku-4-5-20251001
```

Fourteen models on the recording machine. From the 4.6 generation on, the IDs have no date, and each one is still a pinned snapshot.

`python experiments/compare.py` (the questions are left out):

```
claude-haiku-4-5-20251001   2.77 s   31 in  127 out  $0.00067  ['text']
claude-haiku-5-5            1.00 s   46 in  123 out  $0.00007  ['text']
claude-sonnet-5-5           2.10 s   46 in  177 out  $0.00186  ['text']
claude-opus-5-5             2.00 s   46 in  154 out  $0.00326  ['text']
```

The same prompt counts 46 input tokens on the newer models and 31 on Haiku 4.5: the newer tokenizer produces more tokens for the same text.

`python experiments/upgrade.py` (the questions are shortened):

```
claude-haiku-4-5-20251001
  temperature  OK   # DNS Quiz Question What is the primary purpose of the DNS ...
  prefill      OK   What is the primary purpose of DNS (Domain Name System)?
  migrated     OK   # DNS Quiz Question Which DNS record type is used to map a domain name ...

claude-haiku-5-5
  temperature  400  `temperature` is deprecated for this model.
  prefill      400  This model does not support assistant message prefill. The conversation must end with a user message.
  migrated     OK   Which DNS record type maps a domain name to an IPv4 address?

claude-3-haiku-20240307
  temperature  404  model: claude-3-haiku-20240307
  prefill      404  model: claude-3-haiku-20240307
  migrated     404  model: claude-3-haiku-20240307
```

Your questions, timings and costs will differ. What should repeat: Haiku 5.5 fastest and cheapest of the four, the higher token count on the newer models, the two 400 errors on Haiku 5.5 for the old habits, and the 404 on a retired model.

## Key terms

| Term | Meaning |
|---|---|
| Model tier | Haiku (fastest, cheapest), Sonnet (speed and capability), Opus (most capable for agentic work) |
| Pinned snapshot | A model ID whose weights never change; dated before 4.6, dateless from 4.6 on |
| Alias | A short name (before 4.6) that points to the latest dated snapshot, e.g. `claude-haiku-4-5` |
| Deprecated / retired | Still callable, with a retirement date / gone: requests fail |
| Migration guide | The per-model list of breaking changes to make before you switch |

Pick the model by the job: start with the cheapest model that passes your evals, and step up only when it doesn't. Pin the ID you tested. Before you switch, read the new model's migration guide, rerun your evals, and recount your tokens.

## Sources (checked 2026-10-08)

- Choosing the right model: https://platform.claude.com/docs/en/about-claude/models/choosing-a-model
- Models overview: https://platform.claude.com/docs/en/models/overview
- Model IDs and versioning: https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions
- Model deprecations: https://platform.claude.com/docs/en/about-claude/model-deprecations
- List Models (API): https://platform.claude.com/docs/en/api/models/list
- Claude Haiku 5.5 migration guide: https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide
- Pricing: https://platform.claude.com/docs/en/about-claude/pricing
