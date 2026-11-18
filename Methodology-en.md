# Methodology: Hypotheses & ICE

[🇷🇺 Русский](Methodology) | 🇬🇧 English

> Sources: `docs/methodology-hypotheses.md`, `docs/methodology-ice.md`, `docs/methodology-double-diamond.md`. Skills: `.claude/skills/{hypothesis-check,decision-log,…}`.

## Double Diamond

```
Discover ──▶ Define ──▶ Develop ──▶ Deliver
 (problem)   (what)      (how)     (verify)
```

Left — divergence (research), right — convergence (focus). Hypotheses are born at the transitions: problem-hypotheses at the end of the first diamond, solution-hypotheses in the second.

## Hypothesis format (mandatory)

> **{AUDIENCE}** {is ready to do / is ready to pay for / will switch to} **{solution}**, if **{condition}**.

Two kinds:

| | Problem hypothesis | Solution hypothesis |
|---|---|---|
| Captures | segment pain + evidence | intervention + success criterion |
| Required | audience, observation, quote/number, source | audience, solution, measurable criterion |
| Verification | interviews / Metrika data / test | experiment / analytics |

**The UI blocks «Save»** until there are: ≥3 assumptions, ≥2 verification methods, traffic-light criteria (🟢🟡🔴 with thresholds), a deadline. Empty assumption/method rows neither block nor reach the API; findings in decisions are optional.

## ICE = I × C × E (product, not the mean)

| | | Scale 1–5 |
|---|---|---|
| **I** — Impact | on the 300-paid goal | 1 = negligible … 5 = decisive |
| **C** — Confidence | belief in the hypothesis (evidence!) | 1 = intuition … 5 = data |
| **E** — Effort | ease of verification (small = high score) | 5 = a day, 1 = a month |

- **Why a product**: the mean hides risk — 5/1/5 and 3/3/3 both average 3.67, but the product (25 vs 27) prevents «buying» confidence with impact. Rationale — ADR `docs/decisions/005-ice-product-vs-mean.md`.
- The kanban sorts by ICE; we take the top, not «by mood».

## Kanban stages

`Draft → In check → Confirmed / Partially confirmed / Rejected / Overdue`. Transitions in the card popup («View» → «Edit»).

## Decision Log — closing the loop

A decision without a record = not made. The decision form:

- **Hypothesis** (from the kanban) · **Date** · **Decision «what we do»** (required)
- **Method** (quantitative/qualitative/composite) · **Period** (days) · **Cut** («channel: tg» etc.)
- **Evidence**: quote/number + source (required, at least one row)
- **Outcome**: 🟢 green (criterion met) / 🟡 yellow / 🔴 red + **outcome rationale** (required)
- **Next step** (scale / iterate / kill) · **Decided by** (from the session)
- **Findings** — optional rows «finding + confidence»

## Traffic-light criteria

Every solution hypothesis defines thresholds: 🟢 success (≥ X), 🟡 partial (Y–X), 🔴 fail (< Y). A decision's outcome must reference these thresholds in its rationale.
