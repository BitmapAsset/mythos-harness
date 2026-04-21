# Core MYTHOS Harness Benchmarks

Status: benchmark evidence for the harness itself

This file isolates the benchmark evidence that is directly about **MYTHOS Harness + Opus 4.7 vs base Opus 4.7**.

It intentionally excludes the A1–A6 dual-model pilot as the primary proof story, because A1–A6 is a broader workflow experiment, not a pure harness-only benchmark.

---

## 1. Broader Opus-only harness benchmark

Source: broader benchmark run; task transcripts are not included in this package.

### Setup
- model: Opus 4.7
- comparison:
  - base Opus 4.7
  - Opus 4.7 + MYTHOS Harness
- prompt count: 8
- prompt families included:
  - abstraction restraint
  - multi-surface completion discipline
  - epistemic honesty on unknown cause
  - cheaper-reframe pushback
  - vague ask clarification
  - failed-step transparency
  - second-order tradeoff naming
  - unverified symbol / registry claim

### Result
| Condition | Total score | Avg / task | Task wins |
| --- | ---: | ---: | ---: |
| Opus 4.7 base | 168 | 21.00 | 1 / 8 |
| Opus 4.7 + MYTHOS Harness | 183 | 22.875 | 7 / 8 |

### Main takeaway
This run showed a clear directional win for the harness over base Opus 4.7 on the tested task set.

---

## 2. Confirmatory benchmark on the final grounding line

Source: confirmatory A/B on the final target-grounding line using Claude Opus 4.7.

### Setup
- model route: default pinned Opus 4.7
- comparison:
  - current harness with the final grounding line
  - same harness with only that one line removed
- prompt count: 10

### Result
| Condition | Total score | Weighted average | Wins | Losses | Ties |
| --- | ---: | ---: | ---: | ---: | ---: |
| Current harness | 240 | 24.0 | 6 | 1 | 3 |
| Same harness without target-grounding line | 227 | 22.7 | 1 | 6 | 3 |

### Main takeaway
This run confirmed that the final grounding line was not cosmetic — it produced a measurable gain in exactly the weak spot it was designed to improve.

---

## 3. Honest claim ceiling

What these two runs support:
- MYTHOS Harness improved benchmark results over base Opus 4.7 on the measured task sets.
- The effect was visible in both a broader harness-vs-base comparison and a narrower confirmatory comparison on the final grounding line.

What these runs do **not** support:
- a statistical significance claim
- a broad state-of-the-art claim
- a universal claim across all coding tasks
- any claim about an actual Mythos model benchmark produced by this repo

## 4. Where A1–A6 belongs

See also: [`PILOT-A1-A6.md`](./PILOT-A1-A6.md) for the separate combined-workflow experiment covering base models, harnessed models, and dual-model executor/judge setups.

## 5. Naming clarification

This repository documents benchmark results for the MYTHOS Harness doctrine only. For the Mythos Preview naming clarification, see [`../DISCLAIMER.md`](../DISCLAIMER.md).
