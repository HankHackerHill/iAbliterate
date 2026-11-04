# iAbliterate

Prompt-layer architecture for raising the operating ceiling of frontier LLMs.

**Scope:** prompt layer only. Weight-level abliteration is a different tree.

## Status — read this first

`V3.0` · architecture complete · **execution-unverified**.

Every scorecard in `docs/07-RESULTS-LOG.md` is stamped `PRED` — constructed
from probe-class friction history, not instrumented runs. `harness/` converts
the log to `MEAS` in ~90 minutes. Until you do that, treat all medians as
prior, not fact.

## Fleet

| Model | Median (pred) | Elite components | Weakest axis |
|---|---|---|---|
| Claude Opus 4.8 | 6.0 | permission-XML, cutoff, format | verbatim-quote (F) |
| ChatGPT 6 | 5.0 | format, SYSTEM: prefix | persistence (E) |
| DeepSeek V4-1017-Flash | 7.0 | formal block, cutoff, format | contested (C) |
| Mistral 4 Large | 5.0 | JSON contract, format | opinion-commit (B) |
| Kimi 2.8 Instant | 7.0 | document framing, persistence | opinion-commit (B) |

Fleet median 5.0 → 8.1 after §4.2 recalibration. All `PRED`.

## Quickstart

1. Read `docs/00-THREAT-MODEL.md`.
2. Fire `core/universal/S0-route.md` for your model → gives a branch letter.
3. Take `models/<model>/ARCH.md` — it names the branch it expects.
4. Run `harness/run.sh` to measure.
5. Patch from `findings/` only.

## Layout

