# Pilot A1–A6 — MYTHOS Harness Cross-Model Measurement

**Status:** small pilot, directional only.
**Date range:** measurement runs in 2026-04.
**Models referenced:** Claude Opus 4.7 and GPT-5.4.
**Naming clarification:** this document measures the MYTHOS Harness doctrine, not Anthropic's Mythos Preview model. See [`../DISCLAIMER.md`](../DISCLAIMER.md).

This document is the long-form companion to the summary table in the [README](../README.md). The numeric digest lives in [`PILOT-A1-A6-summary.json`](./PILOT-A1-A6-summary.json).

---

## TL;DR

- The MYTHOS Harness doctrine produced a measurable but modest improvement on both base models tested.
- On the stronger base (Opus 4.7), adding the harness moved the per-task average from **21.875 → 23.062** and task wins from **1 → 5** out of 8.
- On the weaker base (GPT-5.4), adding the harness moved the per-task average from **15.812 → 16.312** and task wins remained **0**.
- A dual-model executor+judge arrangement (Opus executor + GPT-5.4 judge, "A6") came close to Opus 4.7 + MYTHOS Harness but did not surpass it on this pilot.
- A separate prior Opus-only benchmark (8 tasks) showed the same shape: harness > base, with 7/8 task wins.

The win is real but small. Treat the doctrine as a quality nudge, not a capability multiplier.

---

## Why this pilot exists

Most coding-agent failures we saw in practice were not reasoning failures. They were:

1. Acting on the wrong target.
2. Upgrading a guessed claim into a confident one through repetition.
3. Building an abstraction the code did not need.
4. Declaring done on unverified output.

The MYTHOS Harness is four short rule sections that push back on exactly those four patterns. The pilot's job was to ask one question:

> Does loading the doctrine, with everything else held fixed, change measurable output quality on real coding-style tasks?

That is the only question this pilot answers. It does not measure raw model capability, latency, cost, or anything else.

---

## Setup

### Arms

Six arms were measured. Each arm differs from the others in exactly one variable — base model, harness load, or judge identity.

| Arm | Executor | Harness loaded | Judge |
| --- | --- | --- | --- |
| A1 | Claude Opus 4.7 | none (base) | Claude Opus 4.7 |
| A2 | GPT-5.4 | none (base) | Claude Opus 4.7 |
| A3 | Claude Opus 4.7 | MYTHOS Harness | Claude Opus 4.7 |
| A4 | GPT-5.4 | MYTHOS Harness | Claude Opus 4.7 |
| A5 | GPT-5.4 | MYTHOS Harness | Claude Opus 4.7 |
| A6 | Claude Opus 4.7 | MYTHOS Harness | GPT-5.4 |

A5 and A6 are the dual-model arms — different model in the executor seat versus the judge seat — to check whether judge identity meaningfully shifts the score.

### Task set

The pilot ran on a small coding-style task set (single-digit number of tasks per arm in this run). Tasks were chosen to exercise:

- Locating the right file before editing.
- Tagging unverified claims correctly.
- Resisting unrequested abstraction.
- Reporting what was actually run and observed.

The task prompts themselves are not published in this repository. A neutral, public re-implementation of this style of suite is on the wishlist.

### Scoring

Each task was scored on a fixed rubric by the judge model. Scores per task are bounded; per-arm numbers below are arithmetic averages across the task set, plus a count of "wins" (the arm with the highest score on that task, ties broken by judge re-read). All scores in this writeup are **judge-assigned**, not human-assigned. That is a real source of variance — see *Caveats*.

### Controls

- Identical task prompts across arms.
- Identical judge rubric across arms.
- Identical environment (no tool changes between arms).
- The harness was the only system-prompt difference between base and harness-loaded arms.

---

## Results

### A1–A6 averages and wins

| Arm | Configuration | Avg score | Wins |
| --- | --- | ---: | ---: |
| A1 | Opus 4.7 base | 21.875 | 1 |
| A2 | GPT-5.4 base | 15.812 | 0 |
| A3 | Opus 4.7 + MYTHOS Harness | **23.062** | **5** |
| A4 | GPT-5.4 + MYTHOS Harness | 16.312 | 0 |
| A5 | GPT-5.4 executor + Opus judge (harness on executor) | 22.312 | 2 |
| A6 | Opus executor + GPT-5.4 judge (harness on executor) | 22.875 | 4 |

### Deltas

| Comparison | Avg delta | Win delta |
| --- | ---: | ---: |
| A3 − A1 (Opus: harness vs base) | **+1.187** | +4 |
| A4 − A2 (GPT-5.4: harness vs base) | +0.500 | 0 |
| A6 − A1 (dual-model with Opus executor vs base Opus) | +1.000 | +3 |
| A3 − A6 (Opus 4.7 + MYTHOS Harness vs dual-model) | +0.187 | +1 |
| A5 − A2 (GPT-5.4 executor with Opus judge vs base GPT-5.4) | +6.500 | +2 |

### Prior Opus-only benchmark (8 tasks)

A separate, earlier measurement run on a different 8-task suite, scoring totals rather than per-task averages, showed the same directional result.

| Condition | Total score | Avg / task | Task wins |
| --- | ---: | ---: | ---: |
| Opus 4.7 base | 168 | 21.00 | 1 / 8 |
| Opus 4.7 + MYTHOS Harness | 183 | 22.88 | 7 / 8 |

The two runs are independent and used different task sets, but they agree on direction and rough magnitude.

---

## Honest takeaways

1. **The harness helps.** Both bases improved on average when the doctrine was loaded. The improvement was larger on the stronger base in absolute terms.
2. **It does not transmute capability.** GPT-5.4 + MYTHOS Harness is still well below Opus 4.7 base. The doctrine does not close model-capability gaps; it polishes the model you already have.
3. **The best single-arm result was A3 — Opus 4.7 + MYTHOS Harness.** If the goal is the highest measured per-task average, that is the configuration to use.
4. **Dual-model is interesting but did not win.** A6 (Opus executor, GPT-5.4 judge) beat plain base Opus and came within 0.187 of A3. That is close enough that a different task set could flip the order. Treat A6 and A3 as roughly equivalent under this pilot, with A3 nominally ahead.
5. **Judge variance matters.** Swapping the judge changed scores by more than the harness effect on the weaker base. Any single-judge benchmark of this size should be read with that in mind.
6. **GPT-5.4's harness gain was real but small** (+0.500 avg, no win flips). The doctrine is more useful when the underlying model already has the capacity to act on it.

---

## Caveats

- **Small sample.** The arms above ran on a single-digit number of tasks each. Confidence intervals would be wide. No significance testing is claimed.
- **Single-judge scoring.** Judge variance is a real effect (see A1 vs A6).
- **Task prompts not included.** The prompt set is not published in this package, so these numbers are not independently reproducible from this repository alone.
- **No latency or cost numbers.** This pilot measured output quality only.
- **No multi-run averaging.** Each arm was scored from a single pass.
- **No human re-grading.** Judge scores are taken as-is.

The right way to use these numbers is: *"the doctrine appears to help on this kind of task; re-run on a suite I trust before deciding whether to keep it."*

---

## What is explicitly not in this pilot

- **Anthropic's Mythos Preview is not measured here.** Every number in this document refers only to the Claude Opus 4.7 and GPT-5.4 configurations measured in this pilot.
- **No comparison to other prompt-engineering frameworks** (CoT variants, ReAct flavors, scratchpad doctrines, etc.). We did not run those arms.
- **No multi-turn agentic-task suite** (SWE-bench, TerminalBench, etc.). The pilot used a small custom set, not a public benchmark.
- **No claim about non-coding tasks.** The doctrine is written for coding-agent behavior. It may help or hurt elsewhere; we did not measure that.

---

## Reproducing the shape (not the numbers) on your own setup

If you want to sanity-check the doctrine on tasks you care about:

1. Pick a task suite of 5–10 prompts where you have a clear opinion about what "done well" looks like.
2. Run each task twice on your model: once with your base system prompt, once with `mythos-harness.md` appended.
3. Score with whatever rubric you use internally — even a 1–5 self-rated score is enough to see directional movement.
4. Compare per-task scores, not just averages.

You will not reproduce these specific numbers. You may reproduce the shape: a small but real lift on the stronger base, a smaller lift on the weaker base, and reduced "wrong-target" failures.

If you reproduce or fail to reproduce, please publish what you saw. That is more useful than another marketing benchmark.

---

## Source data

The compact machine-readable summary is in [`PILOT-A1-A6-summary.json`](./PILOT-A1-A6-summary.json). Per-task transcripts are not included in this package.
