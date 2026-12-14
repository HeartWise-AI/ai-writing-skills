# manuscript-review: Step 0.5 compression method and QC script notes

### Compress by deleting the explaining, not the facts

Concision is not omission. Every reportable fact survives compression: cohort counts, date ranges, sampling rates, statistical tests, confidence-interval methods, suppression thresholds, harmonization decisions. What gets deleted is the prose wrapped around them.

Delete on sight:

- **Rationale for a standard method.** "AUROC, which suits comparison across cohorts" becomes "AUROC".
- **Pedagogy.** Explaining what AUPRC means against its no-skill baseline, or why scoring two models on identical recordings induces correlation, belongs in a textbook, not in Methods.
- **Pre-emptive defence against an imagined reviewer.** If the point is real it belongs in Limitations, in one sentence.
- **Meta-commentary on the authors' own approach.** "Fairness was addressed by measurement rather than intervention" adds nothing the next sentence does not already say.
- **Restatement across sections.** Any model, dataset, or concept described in the Introduction is not re-described in Methods or Discussion. Pick one location, cite it from the other.

Compress by chaining retained facts with semicolons inside one sentence, rather than giving each fact its own sentence. A 400-word fairness-methods passage compresses to one 150-word sentence with zero information loss.

### Report what you did, not what you did not

Delete negative-space sentences whose only function is to justify an absence:

- "No sample size calculation was performed."
- "We do not report F1, which varies with prevalence and has no direct clinical interpretation."
- "Ethics approval was not required and was not obtained."
- "No waiver was sought. Patient consent is not applicable."
- "Both tables are computed from the analyzed cohort itself."

Keep a negative only when it is a required reporting element that changes how a reader interprets the result:

- No correction for multiple comparisons, stated alongside the p values.
- Missing-data handling.
- No fairness constraint, reweighting, or group-specific threshold applied, when fairness is being measured.
- Absence of prospective validation, in Limitations.

**Test:** if the sentence would be equally true of a paper whose authors never considered the issue, delete it. If its absence would let a reader over-read the result, keep it.

### Merge, and route detail to the Supplement with a citation

- Adjacent subsections describing the same object get merged. Data source and eligibility criteria are one paragraph, not two subsections.
- Detail removed from the main text goes to a named supplementary table or section, and the main text cites it **at the exact point the detail was removed**. "Mapping is given in Supplementary Table S4" is the compressed form of three paragraphs of mapping.
- Never delete a fact without a destination. Compression that loses information is a failed review, not a successful one.

### Calibration

Author-marked targets against a submitted AI-assisted draft (DeepECG Harvard-Emory v2.0, September 2026). Word counts are main text only, with tables and figure legends excluded:

| Unit | Draft | Author target | Overshoot |
|------|-------|---------------|-----------|
| Statistical analysis subsection | 1,348 words | 10 lines | 11x |
| Models and inference subsection | 482 words | 4 to 5 lines | 8x |
| Data sources plus Participants | 535 words | 5 lines, merged | 9x |
| Results section | 3,371 words | 1 to 1.5 pages | 4.5x |
| Discussion section | 1,862 words | Half | 2x |
| Prior-validation paragraph, Introduction | 140 words | 1 sentence | 5x |
| Development-data paragraph | 85 words | 1 sentence | 3x |

An AI-assisted draft that has not been through this gate typically runs 5 to 10x over budget in Methods and Results. Assume it does until measured.

## Executable check: what the script counts and what it does not

What it counts and what it does not:

- Tables, table titles, and figure legends are excluded, because the budgets are main text only. A draft measured with them included will read several thousand words heavier than it is.
- `--abstract-limit` takes the target journal's word limit. Without it the Abstract is reported but not enforced, since there is no universal limit to enforce.
- The 130-word subsection budget fails the gate in Methods only. Subsections elsewhere are reported for information and answer to their section and paragraph budgets.
- Verbatim cross-section repetition fails the gate. The entity pass (the same model or dataset described in two sections) is advisory, because a model must legitimately be named in more than one place.
- Structured abstracts are handled: a standalone `BACKGROUND:` or `METHODS:` label inside the Abstract is not treated as the start of that section.
