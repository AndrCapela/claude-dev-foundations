# Lesson 1.7: Reasoning controls

Claude Certified Developer – Foundations (CCDV-F) · Module 1: Model & Technical Foundations · Lesson 7 · 14:57

## Description

Thinking costs tokens you may never see. Which model to use and how hard it reasons on one request are two separate choices. Turn reasoning into request fields: adaptive thinking (`thinking: {"type": "adaptive"}`), the thinking display, effort (`output_config.effort`) and `max_tokens` as the hard cap. Send an easy task and a hard puzzle to Claude Haiku 5.5 at low and high effort, and read the thinking blocks and the thinking tokens in `usage`, billed even when the display is omitted. Then translate the exam's older words: an extended-thinking budget (`budget_tokens`) works on Haiku 4.5 and is a target, not a cap, while Haiku 5.5 rejects it with a 400 that names today's controls. Fast mode buys faster output on Opus at a higher price, not a smarter answer. Check the thinking, effort and fast mode pages in Anthropic's docs.

## Learning outcomes

By the end of this lesson you can:

1. Tell choosing a model from choosing how hard it reasons.
2. Set thinking and effort, and read the cost.
3. Translate the exam's older terms.

## Chapters

| Time | Chapter |
|---|---|
| 00:00 | Preview and outcomes |
| 00:50 | Why it matters |
| 01:28 | Two dials, not one |
| 03:29 | Straight from the source |
| 07:46 | Hands-on: think, measure, translate |
| 13:01 | Exam angle |
| 14:17 | Recap and quick check |

## Key terms

- **Adaptive thinking:** the model decides per request whether to think and how much.
- **Effort:** `output_config.effort`, from low to max; soft guidance for all output tokens, thinking included.
- **Thinking tokens:** billed output tokens spent on reasoning (`usage.output_tokens_details.thinking_tokens`).
- **Extended thinking:** the older manual mode with a `budget_tokens` budget.
- **Fast mode:** the same Opus model with faster output, at a premium price (research preview).

## What you build

- `experiments/thinking.py`: counts the puzzle's right answer by brute force (480), then sends an easy task and the puzzle to Claude Haiku 5.5 with adaptive thinking. The easy task: no thinking at either effort. The puzzle: a thinking block and about 800 to 900 thinking tokens, answer 480. With the display omitted, no thinking text comes back, and 751 thinking tokens are still billed.
- `experiments/budget.py`: the puzzle three ways on two models. Haiku 4.5 with `budget_tokens: 2000` thinks for 3,453 tokens in 39.55 s and answers 252 (wrong); adaptive thinking and effort get a 400. Haiku 5.5 rejects the budget with a 400 that says to use `thinking.type.adaptive` and `output_config.effort`; adaptive thinking answers 480.
- Both, committed to `quiz-forge`.

Spend: about two cents, most of it the Haiku 4.5 budget call's thinking tokens. The 400 errors aren't billed. The student kit has every file and the steps for Windows, macOS and Linux.

One run proves nothing: timings, token counts and even the answers change from run to run (Lesson 1.2). Fast mode is named from the docs only; no call was made with it.

## The exam link (CCDV-F v1.1 — Effective December 7, 2026)

- **Domain(s):** Domain 5: Model Selection and Optimization (12%)
- **Official v1.1 Skill(s) (§5):** Generation Mechanics and Model Options
- **Exam format:** 70 items (60 scored + 10 unscored), 120 minutes, passing scaled score 720/1,000.
- **v1.1 Update Note (checked 2026-12-02):** Late-2026 update: `opus-4-8` fast mode was removed; rely on `thinking: {"type": "adaptive"}` and `output_config.effort` on active Claude 4.5/5.5 models, with `max_tokens` as the hard ceiling.

## Quick check

Before you move on, take this lesson's quick check. It's a few short questions, and it takes a couple of minutes. The exam-angle item in this lesson is original, written for this course against the official blueprint. It's never a copy of the real exam.

## Sources (all checked 2026-10-08; v1.1 blueprint & notes checked 2026-12-02)

- Claude docs, **Building with thinking** (adaptive thinking, the display, thinking tokens in `usage`): https://platform.claude.com/docs/en/build-with-claude/thinking
- Claude docs, **Steering thinking and cost**: https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost
- Claude docs, **Effort**: https://platform.claude.com/docs/en/build-with-claude/effort
- Claude docs, **Extended thinking** (budget tokens): https://platform.claude.com/docs/en/build-with-claude/extended-thinking
- Claude docs, **Fast mode**: https://platform.claude.com/docs/en/build-with-claude/fast-mode
- **Claude Certified Developer – Foundations Exam Guide (Version 1.1, effective December 7, 2026)**, §5: Domain 5: Model Selection and Optimization (12%) — Generation Mechanics and Model Options (checked 2026-12-02).

API details change. Always confirm current details in the official docs.

## Music and sound credits

Opening and closing music: "Biohazard" by Lesion X

```
Lesion X - Biohazard is under a YouTube Free license.
https://www.youtube.com/channel/UCwMU7NiWvoN6qPp1uMh3YAA
Music powered by BreakingCopyright: https://youtu.be/vDNi_P_B3ow
🔎 Find more music here: https://breakingcopyright.com
```

Background music comes from a relaxing jazzy solo piano mix by FreeSoundMusic. The pieces used are "Afternoon Sun", "Tea or Coffee", "Light on the Floor", "Open Windows" and "The Street Below" by Lila Ardeen, and "The Comfort of Small Things" and "When the Kettle Sings" by Howard Ramy.

```
royalty free Music by FreeSoundMusic
https://freesoundmusic.eu
/ freemusicforyoutube   / freesoundmusic
original video: https://youtu.be/DQt2rL-OFmY
```

Sound effects (whoosh, bass impact, chime) come from Pixabay under the Pixabay Content License, which does not require attribution.
