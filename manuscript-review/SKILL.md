---
name: manuscript-review
description: Comprehensive checklist for reviewing academic medical AI manuscripts, beginning with blocking General Comments (every abbreviation, including dataset names such as PTB-XL, MIMIC-IV-ECG and CODE-15%, must be expanded at first use; author advocacy and emotional framing are detected and rewritten in place into objective, evidence-matched language), then a length and information-density gate, objective identification, Background, Methods, Results, Tables, Discussion, and Abstract sections with success criteria for each. A clinical-meaning gate requires the user, workflow step, guideline comparator, and counts per 1,000 behind every headline metric, and a companion file covers systematic reviews and meta-analyses. Enforces hard word budgets, compression without information loss, and two-decimal metric reporting, and always finishes with a no-ai-slop editing pass. Use when reviewing, compressing, or evaluating a manuscript draft.
metadata:
  notion_page_id: 3d10855e-87b6-8145-952b-e360d900d1a0
---

# Claude Code Skill: AI Manuscript Section Reviewer

This skill iterates through each section of a medical AI manuscript and outputs a success checklist based on predefined criteria.

---

## Usage

```
Review my manuscript for [SECTION_NAME] compliance
```

or

```
Run full manuscript checklist
```

Both commands run General Comments, including the abbreviation gate, the objectivity gate, and the G4 clinical-meaning gate, before the requested checklist, and both finish with the G3 `no-ai-slop` pass. A section review uses `section_review()`, not the section checklist alone.

If the manuscript is a systematic review or meta-analysis, read `systematic_review.md` before Step 0.

Reusable assets in this skill:

- `scripts/length_budget_qc.py`: section and subsection word-budget audit, negative-space sentence detector, and cross-section redundancy check. Run this first
- `scripts/test_qc.py`: contract tests for both QC scripts. Run after changing either one
- `scripts/typography_qc.py`: regex-based typography, metric-precision, and abbreviation audit for pre-submission drafts
- `systematic_review.md`: what changes when the manuscript is a systematic review or meta-analysis of prediction models
- `templates/label_noise_sensitivity_template.md`: reviewer-ready label-noise sensitivity analysis template
- `templates/failure_mode_panel_template.md`: supplementary failure-mode panel template
- `templates/failure_mode_panel_template.ipynb`: executable failure-mode panel notebook skeleton
- `templates/consort_flow_table1_template.md`: CONSORT-style flow and Table 1 denominator template

---

## General Comments (check these on every manuscript, in this order)

Standing rules that apply to every manuscript review regardless of section. Add to this list as new rules are learned; each entry is a blocking check, not a preference.

### G1. Every abbreviation must be expanded at first use. This is a blocking gate.

No manuscript passes review with an unexpanded abbreviation. Every abbreviation, acronym, initialism, and dataset or model short name must be written out in full at its first appearance in each major section, with the short form in parentheses. A failure blocks a pass. Report the abbreviation table and continue the review. Withhold "review complete" until every abbreviation failure is fixed. The length gate's own early return, when a unit is over budget, is unchanged.

Before running the G1 check, read `references/gate-details.md` (G1 part): the five token categories and numeric exclusions, the known dataset expansion table, the verification logic, and the failure modes to name.

**Output:** a table of every abbreviation found, its first-occurrence location in each major section, whether the expansion is present, and PASS or FAIL. Any FAIL is a blocking comment, not a suggestion. Attach the table, then continue the review.

### G2. Report the data, not the authors' attachment to it. This is a blocking gate, and the reviewer edits the text.

Authors who built the model, assembled the cohort, or ran the trial tend to write about it as advocates. The result is prose that sells: evaluative adjectives, verbs stronger than the design supports, favorable results described at length and unfavorable ones explained away, and limitations each followed by a rebuttal. Reviewers read this as bias and discount the numbers. This check detects that framing and rewrites it into neutral, evidence-matched language. It does not stop at flagging.

Run it after the Step 0.5 compression, so rewrites are not spent on text that will be deleted, and before the section-by-section review.

**Signals of emotional attachment or advocacy:**

1. **Evaluative and affective wording.** remarkable, striking, impressive, excellent, outstanding, exceptional, unprecedented, groundbreaking, transformative, powerful, compelling, exciting, encouraging, promising, near-perfect, dramatically, substantially (without a number), clearly, strongly, notably, importantly, interestingly.
2. **Certainty beyond the design.** proves, demonstrates, establishes, confirms, definitively, and causal verbs (improves, reduces, prevents) applied to retrospective or observational data.
3. **Asymmetric reporting.** Favorable results receive adjectives, their own sentence, or a place in the Abstract; unfavorable results are hedged (only slightly lower, still achieved, remained competitive), moved to the Supplement, or left out of the Abstract. Non-significant differences are described as trends or advantages.
4. **Defensive framing of negative findings.** A null or negative result is immediately followed by an explanation that neutralizes it, rather than stated plainly with one mechanistic candidate.
5. **Minimized limitations.** a minor limitation, does not detract from, unlikely to affect, or a limitation followed in the same paragraph by a reassurance sentence.
6. **Promotional and future-tense claims.** will revolutionize, paves the way, game-changer, holds great promise, has the potential to transform, and first-ever or first-in-class without a stated literature search.
7. **Stance and ownership language.** we believe, we are confident, we are excited, our novel, and repeated "our model" set against named competitors.
8. **Pejorative framing of comparators.** Prior methods or competing models described as naive, simplistic, inadequate, or failing, rather than by their reported metrics.
9. **Over-generalization.** Single-centre, single-vendor, or retrospective results extended to clinical practice, all patients, or real-world deployment.
10. **Rhetorical devices in Results or Discussion.** Rhetorical questions, exclamation points, a single illustrative case presented as representative, and appeals to disease burden or urgency used to carry an inferential claim. Clinical burden in the Background is legitimate motivation and is not flagged.

**Evidence-matched verbs.** The verb follows the design, not the authors' confidence:

| Study design | Permitted | Not permitted |
|---|---|---|
| Retrospective internal validation | achieved, was associated with, discriminated, identified | demonstrates clinical utility, improves care, outperforms clinicians |
| Retrospective external validation | maintained performance in the [named] cohort | generalizes, is robust across settings |
| Reader study or silent-mode deployment | changed reader sensitivity by, agreed with | improves outcomes |
| Randomized trial | improved, reduced, increased, for the randomized endpoint only | causal language for secondary or post hoc endpoints |
| Non-significant comparison, or overlapping 95% CIs without a paired test | did not differ; the difference was X (95% CI); numerically higher, with overlapping 95% CIs | trended toward, numerically superior, "higher" or "performed better" stated alone, comparable without a prespecified equivalence margin |

**Rewrite rules:**

- **Edit, do not only comment.** Rewrite every flagged sentence in place. For a .docx, use tracked changes so the authors can accept or reject each edit; for plain text or Markdown, return the revised text.
- **Change wording only.** Every number, confidence interval, p value, cohort size (number of ECGs, images, or studies and number of patients for each dataset), citation, and figure or table reference survives unchanged. Do not invent a missing CI; flag it for the authors instead.
- **Let the numbers carry the claim.** "The model achieved an excellent AUROC of 0.94" becomes "The model achieved an AUROC of 0.94 (95% CI 0.93 to 0.95)".
- **Symmetric treatment.** Favorable and unfavorable results get the same sentence structure, precision, and placement. If the Abstract reports the best subgroup, it reports the worst.
- **Negative findings in one plain sentence**, followed by at most one mechanistic candidate framed as a hypothesis.
- **Limitations stand without rebuttal.** Delete the reassurance; keep the limitation and, where known, the expected direction of bias.
- **Replace stance with evidence.** "We believe this will improve triage" becomes a statement of what was measured, with the untested step named as requiring prospective evaluation.
- **Do not overcorrect.** A claim the data support at the stated design level keeps its full strength. Do not hedge well-supported results, and do not strip clinical motivation from the Background.
- **Touch only the flagged sentence.** Preserve the authors' voice, terminology, and structure everywhere else.

Before rewriting any flagged sentence, read `references/gate-details.md` (G2 part): the before-and-after examples and the verification logic.

**Output:** a change log table (location, original, revision, signal number), followed by the revised manuscript or tracked-changes file. Any flagged sentence left unrevised is a FAIL unless the review states why the evidence supports it as written.

### G4. Translate performance into clinical meaning. This is a blocking gate, and the reviewer writes the missing text.

A manuscript can report every metric correctly and never say what the result changes for a patient. Editors read "moderate discrimination, further validation is needed" as a paper without a finding. This gate asks **so what** of every headline result and writes the answer into the manuscript. Run it after G2 and before the section checklists; G3 still runs last.

**The six so-what questions.** Each is answered in the Discussion with numbers from the manuscript or its cited sources. A missing answer is a FAIL.

1. **Who uses it, where, and at which step?** Name the user (family physician, optometrist, screening nurse), the setting, the moment in the existing pathway, and the action the output triggers (order a lipid panel, open a statin discussion, refer). "Could support risk stratification" names none of these.
2. **Against what?** The comparator is the tool that the guideline for that jurisdiction recommends today, compared head to head on the same endpoint and horizon. Name the guideline and the jurisdiction for each comparator and cite it.
3. **How many patients?** Convert discrimination into counts per 1,000 or per 100,000 people tested at a stated threshold: flagged, events caught, events missed, false alarms, and the difference from the comparator. This needs sensitivity and specificity at a threshold plus the event rate. When the sources lack them, say so and give an example labelled as an illustration: "if 10,000 of 100,000 people go on to have an event, raising sensitivity from 50% to 70% identifies 7,000 of them instead of 5,000".
4. **What does the increment mean?** Report the combined model against the standard model alone, never against the weaker arm. A net reclassification improvement (NRI) sums two proportions with different denominators, so it is not "X% more patients identified": report the event and non-event components separately, with the risk categories used. An increment whose confidence interval includes zero is reported as uncertain.
5. **What goes in?** For every combined model, list the exact added inputs, whether any needs a blood test or a clinic measurement, and whether the comparator was the full published score or a subset of its variables. A "lab-free" or "opportunistic" claim holds only when every input exists at the point of use.
6. **What is still unproven?** Name the next study by design (silent deployment, impact trial against usual care) and the outcome it must move (treatment initiation, risk-factor control, events).

**The three-arm figure.** When a test is proposed as an addition to standard assessment, require one figure with three arms side by side: standard alone, new test alone, combined. It shows discrimination per arm, the increment of combined over standard, reclassification, and counts per 1,000 at the clinical threshold. A reader gets the clinical message from this figure alone.

**Regulatory and commercial claims.** State the regulator, the year, the device class, and the intended use as worded in the authorization (population, age range, setting, output), with a citation. "Received regulatory authorization" without these is a FAIL. Reviewer pattern 17 covers what clearance does and does not show.

**Rewrite rules.** As in G2, write the missing or corrected paragraph in place, as tracked changes for a .docx. When a whole paragraph is off, supply the paste-ready replacement, not a description of it. Every number comes from the manuscript or from a source opened and cited during the review; a number not found is an `[AUTHORS: ...]` query, never an estimate.

Before running G4, read `references/gate-details.md` (G4 part) for the verification logic.

**Output:** a table of the six questions (answered where, PASS or FAIL), then the inserted or rewritten text. Any unanswered question without an author query is a FAIL.

### G3. Always finish with a no-ai-slop pass. This runs on every review, last.

After every other gate and checklist, including the G2 rewrites and any compression edits, run the `no-ai-slop` skill in its Edit job in scholarly mode (read its `references/scholarly-mode.md`) on the revised manuscript text: Abstract, Introduction, Methods, Results, Discussion, figure legends, and table footnotes. Load the skill and follow its editing principles, banned words, and patterns. If the skill is not available in the session, say so in the review rather than skipping the pass silently.

Manuscript invariants override `no-ai-slop` wherever the two conflict:

- **G2 wins on tone.** `no-ai-slop` favors opinion, edge, and character. A manuscript does not. Never reintroduce evaluative adjectives, stance language, or claims stronger than the design allows.
- **Scientific content is frozen.** Numbers, confidence intervals, p values, cohort sizes (number of ECGs, images, or studies and number of patients for each dataset), units, citations, figure and table references, abbreviation expansions from G1, and defined technical terms do not change.
- **Budgets hold.** The pass may shorten text but never pushes a unit back over its Step 0.5 budget.
- **Reporting conventions hold.** Passive voice in Methods is acceptable where the agent is the study team. Keep "compared with", `mean (SD)`, "to" in ranges, two-decimal metrics, and journal section structure.

**Output:** the `no-ai-slop` "What changed" section appended after the G2 change log. For a .docx, these edits go in as tracked changes alongside the G2 edits.

---

## Step 0: Objective Identification

Before reviewing any section, identify and classify the study objectives.

**Iteration Logic:**

```
EXTRACT objectives from manuscript:
  IDENTIFY primary objective (exactly one)
  IDENTIFY secondary objective(s)
  FOR each objective:
    CHECK that data source is specified
    CHECK that model development approach is described (if applicable)
    CHECK that evaluation criteria are defined
    CHECK that sensitivity analysis is planned
  BUILD objective-to-methods mapping
  VERIFY that Methods and Results trace back to this mapping
```

**Success Checklist:**

- **Single Primary Objective**: Exactly one primary objective stated
- **Secondary Objectives Listed**: Each secondary objective is distinct and measurable
- **Data Source Mapped per Objective**: Each objective specifies which dataset(s), cohort(s), or registry(ies) it uses
- **Model Development Mapped per Objective**: Each objective that involves a model specifies architecture, training strategy, and validation approach
- **Evaluation Criteria Mapped per Objective**: Each objective has discrimination, calibration, and threshold metrics defined
- **Sensitivity Analysis Mapped per Objective**: Each objective specifies which assumptions are varied and how robustness is assessed
- **Objectives Traceable Through Manuscript**: Every Methods subsection and Results subsection maps to an objective

---

## Step 0.5: Length and Information Density Gate

Run this before any section-level review. Over-length is the most frequent and most expensive defect in an AI-assisted draft, and no other checklist in this skill detects it. A draft that fails this gate is returned for compression before its content is reviewed.

### Hard budgets

Main text only, excluding tables, figure legends, and references. One manuscript line is approximately 13 words. One page is approximately 500 words.

| Unit | Budget | Notes |
|------|--------|-------|
| Introduction | 500 words, 4 paragraphs | |
| Methods, whole section | 800 to 1,000 words | Everything else is routed to Supplement |
| Any Methods subsection | 10 lines, 130 words | Statistical analysis included, no exemption. Subsections elsewhere answer to their section and paragraph budgets |
| A method already published by the same group | 1 sentence | Cite the source publication, do not restate it |
| Results, whole section | 1 to 1.5 pages, 500 to 750 words | Excluding tables |
| Results paragraph | 5 lines, 65 words | One claim and its numbers |
| Discussion, whole section | 900 words | |
| Discussion paragraph | 4 lines, 50 words | |
| Limitations | 200 words | |
| Abstract | Journal limit | Pass it with `--abstract-limit`; not enforced otherwise |

Measure before reviewing content. Report the measured number next to the budget for every unit, not a verdict.

Before compressing any over-budget unit, read `references/length-gate-method.md`: how to compress without losing facts, the negative-space keep-or-cut test, merge and Supplement routing, and the calibration table.

### Executable check

```
python manuscript-review/scripts/length_budget_qc.py <draft.docx> --abstract-limit 350
```

Reports words and page estimate per section and subsection against the budgets above, flags every unit over budget, counts Introduction paragraphs against the 4-paragraph cap, lists candidate negative-space sentences, and reports material repeated between Introduction, Methods, and Discussion. Run it before and after compression and report both numbers.

Read `references/length-gate-method.md` (QC script notes) when interpreting `length_budget_qc.py` output: what it counts and what it does not.

After changing either QC script, run `python manuscript-review/scripts/test_qc.py`.

---

A request to review one section is still a manuscript review. Run `general_comments()` on the whole manuscript first, attach the PASS/FAIL abbreviation table, then run that section's checklist. Withhold a pass if any abbreviation fails. Do not start at the section checklist.

```
RUN section_review(section):
  abbrev = RUN general_comments()   # G1 on the whole manuscript; report the table
  RUN objectivity_gate(section)     # G2, rewrites flagged sentences in place
  RUN section_checklist(section)
  RUN no_ai_slop_pass(section)      # G3, always last; manuscript invariants override
  IF abbrev has any FAIL:
    RETURN "expand every abbreviation before calling the review complete"
```

Before the section-by-section review (Background, Methods, Results, Tables, Discussion, Abstract), read `references/section-checklists.md`. It also holds the Forbidden Patterns quick reference.

After the section-level review and before declaring the review complete, read `references/reviewer-patterns.md`: the 17-item reviewer-pattern checklist and the cross-cutting submission discipline.


## Full Manuscript Review Command

```
RUN full_review():
  abbrev = RUN general_comments()   # G1 abbreviation gate; report the table; do not return yet
  RUN length_budget_gate()          # Step 0.5, blocking
  IF any unit > budget:
    REPORT measured vs budget per unit
    RETURN "compress before content review"
  RUN objectivity_gate()            # G2, blocking, rewrites flagged sentences in place
  RUN clinical_meaning_gate()       # G4, blocking, writes the missing so-what text in place
  sections = [Objectives, Background, Methods, Results, Tables, Discussion, Abstract, ReviewerPatterns]
  FOR section in sections:
    PRINT "=== Reviewing {section} ==="
    RUN section_checklist(section)
    PRINT summary(passed, failed, total)
  RUN no_ai_slop_pass()             # G3, always last; manuscript invariants override
  IF abbrev has any FAIL:
    RETURN "expand every abbreviation before calling the review complete"
  PRINT "=== MANUSCRIPT REVIEW COMPLETE ==="
  RETURN overall_compliance_score
```

---

Provenance, changelog, rationale, companion-file notes, and validation history are in `references/provenance.md`. Read it only when updating this skill.
