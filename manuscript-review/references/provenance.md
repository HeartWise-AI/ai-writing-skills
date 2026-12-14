# manuscript-review: provenance, rationale, companion files, validation

## Provenance

- Canonical name: `manuscript-review`
- Category: Manuscripts and Scientific Communication
- Status: Working
- Primary source: `HeartWise-AI/ai-writing-skills` → `manuscript-review/SKILL.md`
- Original import: 2026-09-04 (main @ `cc9e8af`)
- 2026-09-17: Step 0.5 length and information-density gate (PR [#6](https://github.com/HeartWise-AI/ai-writing-skills/pull/6))
- 2026-09-17: QC hardening after automated review, 10 findings (PR [#7](https://github.com/HeartWise-AI/ai-writing-skills/pull/7), main @ `58c26e6`)
- Body fidelity: complete source body preserved, including the 17-item reviewer-pattern checklist.
- 2026-11-08: G2 objectivity gate added, detecting author attachment and advocacy framing and rewriting it in place. G3 mandatory `no-ai-slop` pass added as the final step of every review. Merged into main via PR [#10](https://github.com/HeartWise-AI/ai-writing-skills/pull/10) (main @ `8b5050b`).
- 2026-11-08: G1 synced to main @ `c30c1ca` (PR #9): corrected PTB-XL, MIMIC-IV-ECG, CODE-15%, CODE-II, eICU-CRD, and CHUM expansions, per-section first-use rule, lowercase units, and numeric-expression exclusions.
- 2026-11-13: G4 clinical-meaning gate, `systematic_review.md`, and checklist items for self-contained estimates, guideline-mapped comparators, comparator tables, synonymous metrics, overlapping intervals, and strengths before limitations. Source: Robert's 13 comments on a retinal-imaging cardiovascular meta-analysis draft, where the recurring request was what the result means clinically (who uses it, in which workflow, how many more patients). G2 now permits "numerically higher, with overlapping 95% CIs", his own wording; "numerically superior" stays banned. Merged into main via PR [#11](https://github.com/HeartWise-AI/ai-writing-skills/pull/11) (main @ `7708e55`).

## Why HeartWise needs this

The pre-submission gate for the lab's own drafts and the checklist used when reviewing for journals.

**Step 0.5 runs first and blocks.** Over-length is the defect that actually arrives in AI-assisted drafts, and no other checklist here detects it. It carries hard word budgets, the compression method that keeps every fact and deletes only the explaining, and a keep/cut test for negative statements. Calibration comes from Robert's own tracked edits on DeepECG Harvard-Emory v2.0, where Methods and Results ran 3x to 11x over budget.

Then the section-by-section pass/fail criteria, then a 17-item reviewer-pattern sweep covering the objections that actually arrive: foundation-model overclaiming, label noise, unit-of-analysis drift, fairness strata, threshold reporting, and correlation presented as agreement. The Forbidden Patterns table is the fastest way to catch F1 scores, accuracy as a headline metric, three-decimal AUROCs, and prose that justifies what was not done.

## Companion files

- `scripts/length_budget_qc.py` — measures every unit against budget, flags negative-space sentences, reports entities described in more than one section. Run this first. Takes `--abstract-limit N` for the target journal.
- `scripts/typography_qc.py` — typography, value-aware decimal precision, and abbreviation audit.
- `scripts/test_qc.py` — 40 contract tests for both scripts, stdlib only. Run after changing either.
- `templates/label_noise_sensitivity_template.md`
- `templates/failure_mode_panel_template.md`
- `templates/failure_mode_panel_template.ipynb`
- `templates/consort_flow_table1_template.md`

## Validation performed

- `python manuscript-review/scripts/test_qc.py` passes 40 contracts from a clean clone of main.
- Both scripts executed against the real DeepECG v2.0 manuscript.
- `length_budget_qc.py` reproduces the author's hand-marked targets (Statistical analysis 10.4x, Results 4.5x, Discussion 2.1x) with section attribution matching the original hand counts.
- Negative-space detector verified against the exact sentences the author deleted, with required negatives correctly retained.
- Counts exclude tables and figure legends, and handle structured abstracts whose `BACKGROUND:` and `METHODS:` run-in labels would otherwise open phantom sections.
- Markdown tables and headings validated; no em dashes.
