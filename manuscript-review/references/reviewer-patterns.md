# manuscript-review: reviewer-pattern pre-submission checklist

## Reviewer-Pattern Pre-Submission Checklist for Medical-AI Papers

Use this checklist after the section-level review. Keep it generic and apply it to any clinical AI manuscript, regardless of modality or disease area. The goal is to remove predictable reviewer objections before submission.

### 1. Foundation-model and novelty framing

- If the manuscript uses "foundation model", "general-purpose", or "universal", require operational evidence.
- Acceptable evidence includes zero-shot or few-shot generalization on at least one held-out task without supervised fine-tuning, a self-supervised retrieval probe, or pre-training across more than one institution or domain.
- If this evidence is absent, reframe the claim as a domain-specific multi-task model, contrastive model, or task-specific model.
- Require a glossary or Discussion paragraph defining the term exactly as used by the authors.

### 2. Reference-standard symmetry between internal and external cohorts

- Verify that internal and external performance are compared against similar label quality.
- If internal validation uses a gold standard and external validation uses report-derived, billing-code, single-reader, or NLP-derived labels, require a like-for-like internal metric using the noisier label.
- Require an expert audit of a random sample from the noisier label source.
- Propagate estimated label error as a sensitivity bound around the external metric.

### 3. Prognostic and survival sub-studies

- Report patient count, event count and median follow-up, and require the authors to justify that each is adequate for the stated prognostic objective. Flag prognostic claims as fragile when patients without follow-up are excluded rather than censored.
- Require patient count, event count, median follow-up, maximum follow-up, and censoring approach in the main manuscript.
- Decompose composite endpoints. Report hard endpoints such as death and myocardial infarction separately from softer endpoints such as revascularization.
- Require inverse-probability-of-follow-up sensitivity analysis or worst-case imputation when follow-up is incomplete.

### 4. Clinical positioning of automated interpretation

- Avoid framing the AI as real-time operator assistance when a trained operator already interprets the input at the same speed.
- Require at least three non-real-time use cases, such as structured reporting, variance reduction, retrospective research at scale, trainee education, audit or quality control, or downstream multimodal integration.
- Frame clinical use as workflow support unless prospective deployment data proves decision support value.

### 5. Label noise and report-derived ground truth

- For labels derived from clinical reports, LLM extraction, or NLP pipelines, require a human-adjudicated audit on a random sample. Do not accept a cited extractor performance figure in place of an audit on this cohort.
- Audit protocol: sample 100 to 200 source strings stratified so every class appears at least once, annotate each extraction as correct, partial, or incorrect, and grade the error type. Name the classes the extractor misses rather than reporting one pooled accuracy.
- Multi-label completeness is what is being tested, not single-label accuracy. A source string reading "rapid atrial fibrillation with PVCs and left bundle branch block" must return atrial fibrillation, tachycardia, premature ventricular complexes, and left bundle branch block. A result returning only the dominant label is a partial, not a correct.
- Report per-class precision and recall for the extraction process.
- Add a confusion matrix between report-derived and adjudicated labels when both exist.
- Require a retrain-on-clean-labels or evaluate-on-clean-labels sensitivity analysis when feasible.

### 6. Hardware, vendor, and acquisition variation

- Require counts by scanner, vendor, acquisition protocol, or equivalent modality-specific metadata.
- For DICOM imaging, extract Manufacturer and ManufacturerModelName when available.
- Report per-vendor or per-protocol performance in Extended Material when sample size permits.
- Discuss any single-vendor or single-protocol limitation directly.

### 7. Architecture and hyperparameter sensitivity

- Identify one hyperparameter most likely to affect the headline result and most likely to be challenged by reviewers.
- Require a short-schedule ablation on that parameter when feasible, for example patch size, frame count, stride, learning-rate schedule, augmentation intensity, or encoder freeze ratio.
- Report the ablation as a robustness check, not as a full model search.

### 8. Failure-mode analysis

- Require a failure-mode supplementary panel before submission.
- Include a confusion matrix stratified by clinically meaningful category, such as anatomic region, territory, cohort, scanner, or disease severity.
- Include a calibration plot and 6 to 12 representative false-positive and false-negative cases with image panels when permitted and one-line clinical narratives.
- Add an operator-vs-model concordance heatmap when the manuscript compares model output to clinician decisions.

### 9. Unit of analysis clarity

- Require a Methods paragraph titled "Unit of analysis".
- State the unit for training, validation, evaluation, and reporting, such as pixel, frame, video, lesion, vessel, study, encounter, or patient.
- Tag every Results subsection with the denominator used for the metric.
- Flag any metric where the unit changes between training, evaluation, and reporting without explanation.

### 10. Subgroup performance and fairness

- Require sex-stratified and age-stratified model performance for every classification paper.
- Add race, ethnicity, socioeconomic status, and disease-severity strata when available and appropriate.
- Report the proportion of women in the cohort. If women are underrepresented relative to the target population, require a limitations sentence addressing underrepresentation and possible implications for non-obstructive disease, microvascular disease, and atypical presentations when clinically relevant.
- Report interaction testing or explicitly state when the study is underpowered for subgroup interaction tests.

### 11. Statistical reporting and typography

- Report AUROC and similar headline metrics to two decimals everywhere a reader can see them: abstract, main text, tables, figure axes, figure annotations, and both bounds of every confidence interval.
- Do not use three-decimal precision anywhere, including to separate two arms that are identical at two decimals. Report the paired difference instead.
- Use "to" for numeric ranges unless journal style requires otherwise.
- Use lowercase italic *p* for p values.
- Avoid `vs.`, `approx`, `i.e.`, and `e.g.` in polished submission text.
- Use `mean (SD)`, not mean plus/minus SD notation.
- Use Oxford commas, "compared with", and `n =` with spaces.
- Run `python manuscript-review/scripts/typography_qc.py <draft.txt>` before submission.

### 12. Abbreviation discipline

- Define every abbreviation at first mention within each major section: Abstract, Introduction, Methods, Results, and Discussion.
- Treat the abbreviation list as a backstop, not a substitute for in-section definition.
- **Dataset and registry names count as abbreviations and must be expanded too.** PTB-XL, MIMIC-IV-ECG, CODE-15%, CPSC 2018, and similar benchmark dataset names are the most common unexpanded tokens in medical-AI manuscripts, because authors treat them as proper nouns. They are not exempt. Use the G1 source table, and verify each expansion against the dataset's own publication.
- **Model, architecture, and method names count too,** but check them against the method's own paper or the standard reference. Do not check CNN, LSTM, GAN, LLM, or similar names against the dataset table.
- Inventory lowercase and mixed-case abbreviations and units that the all-caps regex misses, including bpm, mmHg, msec, and SpO2.
- Do not inventory ordinary numeric expressions. `95%`, `15%`, and `12-lead` are not abbreviations.
- Regex-audit all all-caps tokens of length 2 to 5 and require the expansion within 80 characters of first occurrence in each section.
- Run the G1 abbreviation gate and attach its PASS/FAIL table to the review.

### 13. Figure clarity and CONSORT cohort flow

- Require the G4 three-arm figure whenever the model is positioned as an addition to a standard assessment.
- When several models or training-set sizes are compared, offer one figure of performance against development sample size or event count on a log x axis.
- Require a CONSORT-style flow diagram whenever available data is excluded, and require the authors to justify the proportion excluded.
- Every exclusion branch must include reason and count.
- Mark any cohort or performance figure carried over from a prior publication with an asterisk, footnote it as a historical comparison, and render it in a lighter shade than the present study's results.
- Confirm all figure labels remain legible at print resolution and 100% scale.
- Flag overlapping labels, missing denominators, and unclear panel references.

### 14. Public code, data, and reproducibility infrastructure

- If code is public, verify the repository is reviewer-readable.
- Require a `dataset_creation/README.md` or equivalent file describing input schema, expected metadata, preprocessing steps, LLM prompts used for label extraction, and validation procedures.
- Include the repository URL in the abstract or data/code availability statement when allowed by journal policy.

### 15. Prospective evaluation and journal targeting

- At submission time, state whether prospective deployment, prospective reader study, or silent-mode evaluation data exist.
- If none exist, treat absence of prospective evidence as a substantive limitation for top-tier general medical and digital-health journals.
- Align target journal choice with the evidence level: retrospective external validation is baseline, not a differentiator.

### 16. Discordance versus decisions reporting

- When model output is compared with operator or clinician decisions, report discordance rate and characterize discordant cases.
- Use humble framing. Discordance is a signal for review or hypothesis generation, not proof that the model is right.
- Include a table stratifying discordance by decision type, risk group, anatomic region or modality-specific category, and available outcome.

### 17. Agreement and continuous-measurement validation

- For models that estimate a continuous clinical quantity or substitute for a reference device, require Bland-Altman analysis with limits of agreement in the intended clinical population. Pearson r, coefficient of determination, or intraclass correlation alone quantify association, not agreement, and do not establish clinical accuracy.
- Require the limits of agreement to be interpreted against the minimum clinically important difference, the effect size that matters in the domain. A tool with limits of agreement of plus or minus 10 mL/kg/min cannot support a use case built on a 1.5 mL/kg/min treatment effect.
- Flag systematic directional bias in the intended population. Errors that do not average out, shown as a slope or offset in the Bland-Altman residuals within the target disease group, are disqualifying even when overall performance looks acceptable.
- Flag demographic confounding. When model inputs overlap substantially with known clinical determinants such as age, sex, and body mass index, require isolation of the novel signal. Otherwise the reported correlation may be demographic rather than physiological.
- Treat regulatory clearance as context, not validation. United States Food and Drug Administration (FDA) 510(k) clearance means substantial equivalence to a predicate device, not demonstrated clinical utility. Do not accept 510(k), CE mark, or commercial deployment as evidence of clinical readiness.
- Require methodology that is internally consistent and independently verifiable. Flag pipelines described differently between the abstract and Methods, and proprietary or opaque methods that cannot be reproduced or audited.

### Cross-cutting submission discipline

- The Step 0.5 length gate is passed before the manuscript is declared review-complete. A draft that is factually correct and 6x over budget has not passed review.
- The manuscript must be readable end-to-end without requiring the supplement for sample sizes, denominators, or headline metric definitions.
- Abstract headline metrics must match the corresponding table values exactly to the second decimal.
- Build the reusable artifacts before submission: typography QC output, label-noise sensitivity table, failure-mode panel, CONSORT flow, and Table 1 denominators.

---
