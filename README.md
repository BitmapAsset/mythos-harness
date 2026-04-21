# MYTHOS Harness

> A small, opinionated prompt layer that makes coding agents name the target before they act, say what they haven't checked, and finish what they start.

MYTHOS Harness is a one-file doctrine you paste into an agent's system prompt (or load as a rule file in a harness like Claude Code, Codex CLI, or your own orchestrator). It does not ship a model, a runtime, or an SDK. It ships a set of constraints that move the agent from "sounds confident" to "named the target, tagged the uncertainty, finished or reverted."

It is model-agnostic in principle. It has been measured on Claude Opus 4.7 and GPT-5.4 in a small pilot (see `benchmarks/`). Gains on those setups were real but modest and setup-dependent — no magic, just fewer wrong-target actions.

---

## Why you might want this

Most coding-agent failures in practice are not reasoning failures. They are:

- Acting on the wrong target (wrong file, wrong caller, wrong symptom).
- Upgrading a guessed claim into a confident one by repeating it.
- Building an abstraction the code did not need.
- Declaring done on unverified output.

MYTHOS Harness is four short sections that push back on exactly those four patterns. No config, no knobs. Copy the file, paste it in, done.

---

## Install

The public doctrine file is: [`mythos-harness.md`](./mythos-harness.md).

### Claude Code

Drop the file into `~/.claude/rules/` (or your project's rules directory). It will load alongside your other rules. No restart required for most setups.

```bash
cp mythos-harness.md ~/.claude/rules/
```

### Codex CLI / generic agent harnesses

Append the contents to your system prompt, or load it as an additional rule file if your harness supports rule layering.

### Custom orchestrator

Treat it as a system-prompt suffix. It is additive — it assumes your base prompt already covers tool use, safety posture, and working style.

No install script, no dependency tree, no lockfile. That is intentional.

---

## What it contains

Four short sections:

1. **Strategic depth** — name the second-order effect, surface cheaper reframes, state the tradeoff you are accepting.
2. **Epistemic honesty** — tag claims as known / inferred / guessed; unverified symbols stay unverified until checked this session.
3. **Abstraction restraint** — prefer duplication over an abstraction you cannot name precisely; new interfaces need two real callers.
4. **Clean execution** — finish or revert; before declaring done, list what was run, what was observed, what was not checked.

Full text: [`mythos-harness.md`](./mythos-harness.md).

---

## Measured results (summary)

There are **two different benchmark stories** in this package:

1. **Core harness benchmarks** — the clean evidence for MYTHOS Harness itself versus base Opus 4.7.
2. **Combined-workflow pilot** — a broader A1–A6 experiment involving base models, harnessed models, and dual-model executor/judge workflows.

The core harness benchmark is the main proof artifact for the doctrine itself.

Full writeups:
- [`benchmarks/CORE-HARNESS-BENCHMARKS.md`](./benchmarks/CORE-HARNESS-BENCHMARKS.md)
- [`benchmarks/PILOT-A1-A6.md`](./benchmarks/PILOT-A1-A6.md)

**Core harness benchmarks (the main story):**

| Condition | Total score | Avg / task | Task wins |
| --- | ---: | ---: | ---: |
| Opus 4.7 base | 168 | 21.00 | 1 / 8 |
| Opus 4.7 + MYTHOS | 183 | 22.88 | 7 / 8 |

**Combined-workflow pilot (separate context, not the core harness proof):**

| Arm | Configuration | Avg | Wins |
| --- | --- | ---: | ---: |
| A1 | Opus 4.7 base | 21.875 | 1 |
| A2 | GPT-5.4 base | 15.812 | 0 |
| A3 | Opus 4.7 + MYTHOS | **23.062** | **5** |
| A4 | GPT-5.4 + MYTHOS | 16.312 | 0 |
| A5 | GPT-5.4 + MYTHOS executor + Opus judge | 22.312 | 2 |
| A6 | Opus executor + GPT-5.4 judge | 22.875 | 4 |

Honest read of the numbers:

- The **core harness benchmarks** are the strongest evidence that MYTHOS Harness improves Opus 4.7 on the measured task sets.
- The combined-workflow pilot is useful context, but it is a broader systems experiment, not the cleanest proof artifact for the harness itself.
- A dual-model executor+judge arrangement (A6) beat plain base Opus, but did not beat Opus + MYTHOS on this pilot.
- The win is real but modest. This package supports a narrow claim of **observed gains in these benchmark runs**, not a statistical or state-of-the-art claim.
- Re-run it on your own suite if you want stronger confidence.

---

## What this is not

- **Not a model.** This repository ships a prompt doctrine, not Anthropic's Mythos Preview model. See [`DISCLAIMER.md`](./DISCLAIMER.md) for the naming clarification.
- **Not an evaluation framework.** It is four pages of constraints. Measurement lived in a separate pilot harness.
- **Not a replacement for a good system prompt.** It is additive. If your base prompt is weak, MYTHOS will not fix that.
- **Small-sample pilot evidence.** The package summarizes two harness-favoring benchmark runs in [`benchmarks/CORE-HARNESS-BENCHMARKS.md`](./benchmarks/CORE-HARNESS-BENCHMARKS.md), but there is still no statistical significance test, no public reproducibility package, and no third-party replication.
- **Not affiliated** with Anthropic, OpenAI, or any other company. See [`DISCLAIMER.md`](./DISCLAIMER.md).

---

## Design principles

- **Small surface.** One file, four sections. If you cannot read it in two minutes, it is too big.
- **Additive, not prescriptive.** It does not override your existing rules on tool use, safety, or voice.
- **Honest about epistemics.** "Haven't checked X" beats "X should work." That rule applies to this README too.
- **Forkable.** MIT licensed. Rewrite the sections in your own voice if that fits your team better.

---

## License

[MIT](./LICENSE).

Chosen over Apache-2.0 because:

- The contribution is text and methodology, not code with patent surface.
- MIT is shorter, universally understood, and maximally permissive for forking and embedding in proprietary prompts.
- We explicitly want people to copy, rewrite, and re-ship this doctrine inside their own agent frameworks without ceremony.

If you need Apache-2.0-style patent protection for your use case, fork and relicense your derivative — MIT allows it.

---

## Fork, rewrite, ship

The fastest way to improve this is to fork it, rewrite one section in your own words, run it against a task suite you care about, and publish what you saw. If you change the doctrine in a way that clearly helps, we want to read it.

Issues, PRs, and "here is what broke on my setup" notes are all welcome.

---

## Files in this package

- [`mythos-harness.md`](./mythos-harness.md) — the doctrine file.
- [`README.md`](./README.md) — this file.
- [`DISCLAIMER.md`](./DISCLAIMER.md) — non-affiliation and benchmark-scope notice.
- [`LICENSE`](./LICENSE) — MIT.
- [`benchmarks/CORE-HARNESS-BENCHMARKS.md`](./benchmarks/CORE-HARNESS-BENCHMARKS.md) — harness-focused benchmark evidence.
- [`benchmarks/PILOT-A1-A6.md`](./benchmarks/PILOT-A1-A6.md) — separate combined-workflow pilot.
- [`benchmarks/PILOT-A1-A6-summary.json`](./benchmarks/PILOT-A1-A6-summary.json) — machine-readable summary of the combined-workflow pilot.
- [`site/`](./site/) — optional dark landing page.
