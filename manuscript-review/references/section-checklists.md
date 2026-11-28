# manuscript-review: section checklists and forbidden patterns

## Section Definitions & Success Checklists

### 1. Background Section

**Purpose:** Establish clinical importance, trace AI evolution, identify gaps, and state contributions.

**Iteration Logic:**

```
FOR each paragraph in Background:
  IDENTIFY which subsection it belongs to:
    - Clinical importance
    - AI evolution
    - Current gaps
    - Contribution statement
  EVALUATE against criteria below
  OUTPUT pass/fail for each criterion
```

**Success Checklist:**

- **Clinical Importance Present**: Core problem is defined with quantified scale (e.g., annual volume, error rates, time delays)
- **Unmet Need Articulated**: Clear statement of what current practice lacks
- **AI Evolution Traced**: Historical progression from traditional ML to deep learning with key citations
- **State-of-the-Art Benchmarked**: Current best performance cited with metrics
- **Gaps Are Specific**: Each gap is actionable, not vague ("more work needed" = FAIL)
- **Gaps Map to Contributions**: Every gap directly motivates a contribution
- **Paper Roadmap Included**: Reader knows what to expect in subsequent sections
- **Comparators Mapped to Guidelines**: Each established tool is tied to the guideline that recommends it and to its jurisdiction, with the guideline cited (for cardiovascular risk: Framingham Risk Score with the Canadian Cardiovascular Society, PREVENT with the American Heart Association, SCORE2 with the European Society of Cardiology). FAIL if scores are listed as interchangeable
- **Terms Defined Once, Matched to Source**: Each outcome term is introduced with "defined as" and uses the label of the instrument it comes from. Atherosclerotic cardiovascular disease is not written as cardiovascular disease
- **Comparator Table When Three or More**: Three or more comparator instruments get one table: reference, inputs, outcome definition, time horizon, endorsing guideline
- **No Overclaiming**: Novelty stated relative to prior work without exaggeration
- **Within Budget**: 500 words and 4 paragraphs maximum (Step 0.5). A paragraph enumerating prior cohorts, datasets, or model variants collapses to one sentence with the detail in a table or the Supplement
- **Not Repeated Downstream**: Models and datasets described here are not described again in Methods or Discussion

---

### 2. Methods Section

**Purpose:** Describe ethics, data, modeling, and statistical analysis in reproducible detail.

**Iteration Logic:**

```
FOR each subsection in Methods:
  CHECK presence and order:
    1. Ethics & LLM disclosure (MUST be first)
    2. Data Source for Model Development
    3. Data Preprocessing
    4. Model Development
    5. External Validation (optional)
    6. Model Evaluation and Statistical Methods
  VERIFY each subsection maps to primary or secondary objective
  CHECK that all other methodological detail is routed to Supplement
  EVALUATE against criteria below
  OUTPUT pass/fail for each criterion
```

**Success Checklist:**

- **Ethics Approval First**: Institutional Review Board (IRB)/ethics statement appears before any data description
- **LLM Use Disclosed**: If Large Language Models (LLMs) used in writing/analysis, disclosed upfront
- **Data Source Described**: Dataset(s) named with full expansion at first mention (e.g., "The Canadian Longitudinal Study on Aging (CLSA)"), years spanned, geographic scope, sample size, inclusion/exclusion criteria
- **Data Source Mapped to Objectives**: Clear which dataset serves the primary vs. secondary objectives
- **Flowchart Present**: CONSORT-style diagram showing patient/sample flow (Figure 1)
- **Data Preprocessing Described**: Signal/image processing, feature extraction, missing data handling, train/validation/test split
- **Model Development Complete**: Architecture, training details, hyperparameters documented; each model mapped to its objective
- **External Validation Described (if applicable)**: External cohort source, size, and any domain adaptation; if absent, justified and acknowledged as limitation
- **Evaluation Criteria Defined per Objective**: Discrimination, calibration, threshold selection, and clinical utility metrics specified for each objective
- **Sensitivity Analysis Specified**: Assumptions to be varied are listed for both primary and secondary objectives
- **Statistical Methods Specified**: Tests, Confidence Intervals (CI), significance thresholds defined
- **Supplement Routing Correct**: Extended preprocessing, hyperparameter search, ablation experiments, heterogeneity assessment, model updating, and extended sensitivity analyses are in Supplement, not main text
- **Supplement Citation at Point of Removal**: Every block routed to the Supplement leaves a citation to a named supplementary table or section at the exact place the detail was removed. FAIL if detail disappears without a destination
- **Within Budget**: Whole section 800 to 1,000 words; every subsection 10 lines or 130 words, Statistical analysis included (Step 0.5)
- **Previously Published Methods Cited, Not Restated**: Model development and prior validation already reported by the same group are compressed to one sentence plus citation. FAIL if training cohorts, dates, or hyperparameters are re-enumerated
- **Adjacent Subsections Merged**: Data source, eligibility, and unit of analysis describing the same cohort appear as one paragraph, not separate subsections
- **No Negative-Space Justification**: No sentence exists solely to explain what was not done (no sample size calculation, metrics not reported, waiver not sought). Required negatives (multiplicity, missing data, no fairness intervention) are retained in one clause each
- **TRIPOD-AI Compliant**: Cross-reference with Transparent Reporting of a Multivariable Prediction Model for Individual Prognosis or Diagnosis (TRIPOD)-AI checklist items

---

### 3. Results Section

**Purpose:** Present findings factually without interpretation.

**Iteration Logic:**

```
FOR each paragraph in Results:
  CHECK that:
    - No interpretation or "why" statements present
    - Order matches Methods subsections exactly
    - Primary objective results come first
    - Secondary objective results follow in separate subsections
    - Sensitivity analysis results have a dedicated subsection
  FOR each table/figure reference:
    - Verify sequential order
  OUTPUT pass/fail for each criterion
```

**Success Checklist:**

- Leads with cohort description
- **Table 1 = Baseline Characteristics**: Demographics, splits, clinical variables appear first
- **Results Mirror Methods Order**: 1:1 subsection correspondence maintained
- **Primary Objective Results First**: Model performance on the primary objective presented before secondary
- **Secondary Objective Results Separated**: Each secondary objective in its own subsection with its data source and model referenced
- **Sensitivity Analysis Results Present**: Dedicated subsection showing robustness of primary and secondary findings
- **No Interpretation Present**: Zero sentences explaining "why" or comparing to literature
- **Tables/Figures in Order**: Referenced sequentially as they appear
- **No Em Dashes**: Use commas, parentheses, or separate sentences instead
- **Statistics Complete**: Point estimates with 95% CI or p-values included
- **Every Estimate Is Self-Contained**: Each performance value states its outcome, time horizon, population, and model inputs in the same sentence, in the Abstract too. Two estimates in one paragraph say what separates them. FAIL if a reader must ask "at what time?" or "how is this different from the next number?"
- **Synonymous Metrics Declared Once**: When two names cover one quantity (C-statistic and AUROC for a binary outcome), say so at first use and keep one term
- **Overlapping Intervals Are Not Differences**: Two estimates whose 95% CIs overlap, with no paired test, are "numerically higher, with overlapping 95% CIs", never "higher" or "performed better"
- **Within Budget**: Whole section 1 to 1.5 pages or 500 to 750 words excluding tables; each paragraph 5 lines or 65 words carrying one claim and its numbers (Step 0.5)
- **Strata Summarized, Not Enumerated**: When a stratified analysis is uninformative, state the conclusion and one representative figure, then cite the supplementary table. FAIL if every level of every stratum is spelled out in prose
- **Exclusion Counts Itemized**: Each exclusion branch reports its own n by reason (unreadable waveform, missing lead, signal shorter than required duration), not one lumped count. Proportions below 0.01% are reported as `<0.01%`

---

### 4. Tables Section

**Purpose:** Present data in standardized, journal-compliant format.

**Iteration Logic:**

```
FOR each table in manuscript:
  EXTRACT metrics and formatting
  VALIDATE against numerical rules
  CHECK structural requirements
  CHECK abbreviation format
  OUTPUT pass/fail for each criterion
```

**Numerical Formatting Rules:**

| Value Type | Decimals | Example |
|------------|----------|---------|
| AUROC, AUPRC, Sensitivity, Specificity | 2 | 0.85 |
| Values < 0.1 | 2 or 3 | 0.024 |
| Percentages | 1 | 7.6% |
| 95% CI | Match point estimate | 0.85 (0.79 to 0.91) |

**Two decimals is absolute.** It applies to every occurrence of a headline metric: abstract, main text, table cells, figure axes, bar labels, in-figure annotations, and **both bounds of every confidence interval**. `0.945 (0.941 to 0.948)` is a FAIL; `0.94 (0.94 to 0.95)` is correct. A three-decimal value is not permitted anywhere a reader can see it, including when the second decimal makes two arms look identical. If two arms are indistinguishable at two decimals, report the paired difference instead of adding a decimal.

**Success Checklist:**

- **Correct Metrics Used**: AUROC, AUPRC, Sensitivity, Specificity, PPV, NPV only (NO F1, recall, accuracy)
- **Classification Threshold Reported**: For binary classification models, the decision threshold used to derive Sensitivity/Specificity/PPV/NPV is explicitly stated in the table footnote (e.g., "threshold selected at Youden Index" or "threshold = 0.XX"). FAIL if threshold is missing or ambiguous.
- **Threshold Selection Method Stated**: The method for selecting the threshold is named: Youden Index, prespecified clinical sensitivity target, or cost-sensitive criterion. FAIL if Sensitivity/Specificity are reported without specifying how the operating point was chosen.
- **Cited Before Appearance**: Table referenced in text before it appears
- **Title Present**: Descriptive title above table, no period at end
- **Abbreviations Defined**: Listed below table in a single paragraph, using colon after abbreviation and semicolons between entries. Format: `Abbreviations: LVEF: Left Ventricular Ejection Fraction; AUROC: Area Under the Receiver Operating Characteristic Curve; PPV: Positive Predictive Value`
- **Abbreviations Expanded at First Use in Text**: Every abbreviation expanded with full name and abbreviation in parentheses at first occurrence in the manuscript body
- **95% CI in Parentheses**: Uses "to" for ranges unless the journal explicitly requires another style: (0.79 to 0.91)
- **Two Decimals Standard**: 0.85, not 0.850 or 0.8
- **Three Decimals for Small Values**: Values < 0.1 use three decimals
- **Sample Sizes Complete**: Format: events/total (X.X%)
- **Consistent CI Spacing**: 0.85 (0.79 to 0.91) with space before parenthesis
- **No Vertical Lines**: Horizontal rules only
- **Headline Metric Emphasized**: The primary metric column or value is bold so the reader finds it without searching
- **Historical Comparators Marked**: Cohorts or performance figures carried over from a prior publication are marked with an asterisk, footnoted as a historical comparison, and rendered in a lighter shade or washed-out fill so they are visually separable from the present study's results. FAIL if prior and current results share identical styling

---

### 5. Discussion Section

**Purpose:** Interpret findings, compare to literature, acknowledge limitations, and conclude. A good discussion section should answer **6 key questions**.

**The 6 Questions Framework:**

1. **What is different in your findings compared to previous research?**
2. **What is similar in your findings compared to previous research?**
3. **How do different sections of your results correlate?**
4. **What are the implications of your findings for practitioners?**
5. **What are the implications of your findings for researchers?**
6. **What are the limitations or threats to the validity of your findings?**

**Iteration Logic:**

```
FOR each paragraph in Discussion:
  IDENTIFY paragraph type:
    - Main finding interpretation (MUST be paragraph 1)
    - Literature comparison: differences (Question 1)
    - Literature comparison: similarities (Question 2)
    - Results correlation/synthesis (Question 3)
    - Clinical implications (Question 4)
    - Research implications (Question 5)
    - Limitations (Question 6, MUST be present)
    - Conclusion (MUST be final paragraph)
  EVALUATE against criteria below
  OUTPUT pass/fail for each criterion
```

**Success Checklist:**

- **First Line = Main Finding**: Opening sentence states the key interpretation. **Leads with Accomplishment**: First sentence states what was achieved
- **Differences from Prior Work Addressed**: Explicitly states what is novel or contradictory vs. existing literature
- **Similarities to Prior Work Addressed**: Acknowledges concordant findings that reinforce validity
- **Results Sections Correlated**: Synthesizes how different analyses (e.g., subgroups, sensitivity analyses) relate to each other
- **Practitioner Implications Stated**: The six so-what questions of G4 are answered: user, setting, step in the pathway, comparator, counts per 1,000, inputs, and the unproven step
- **Researcher Implications Stated**: Identifies future research directions or methodological contributions
- **Strengths Before Limitations**: The strengths paragraph precedes the limitations paragraph
- **Limitations Clearly Present**: Dedicated section acknowledging study weaknesses and threats to validity
- **Final Paragraph = Conclusion**: Last paragraph summarizes implications
- **No New Results Introduced**: All data presented in Results section only
- **Within Budget**: Whole section 900 words; each paragraph 4 lines or 50 words; Limitations 200 words (Step 0.5)
- **No Re-Description of Methods or Models**: Comparator models and datasets are named, not re-explained. If the Introduction already described them, cite it
- **Negative Findings Stated Plainly**: Where a hypothesized advantage did not materialize, say so in one sentence and give the mechanistic candidate, rather than arguing around it

---

### 6. Abstract Section

**Purpose:** Summarize entire manuscript in structured format.

**Iteration Logic:**

```
VERIFY that abstract is written LAST
FOR each abstract subsection:
  CHECK alignment with corresponding full section
  VERIFY word count compliance
OUTPUT pass/fail for each criterion
```

**Success Checklist:**

- **Written Last**: Abstract drafted after all other sections complete
- **Background Present**: 1-2 sentences on clinical problem and gap
- **Methods Summarized**: Study design, cohort, key methods in brief
- **Results Highlighted**: Primary outcome with key metric and CI
- **Conclusion Stated**: Clinical implication in 1-2 sentences
- **Word Count Compliant**: Within journal's abstract limit
- **No Citations in Abstract**: References belong in main text only

---

## Quick Reference: Forbidden Patterns

| Do Not Use | Use Instead |
|------------|-------------|
| F1-score | AUROC, AUPRC |
| Recall | Sensitivity |
| Accuracy | Sensitivity + Specificity |
| Em dash characters | Commas, parentheses |
| Hyphens or dashes in CI ranges | `to`, for example `0.79 to 0.91` |
| Interpretation in Results | Move to Discussion |
| Vague gaps | Specific, actionable gaps |
| Abbreviations with "=" | Use colon: `LVEF: Left Ventricular Ejection Fraction` |
| Abbreviations separated by commas | Use semicolons between entries |
| Unexpanded abbreviations | Expand at first use: Full Name (ABBREVIATION) |
| Unexpanded dataset short names (PTB-XL, MIMIC-IV-ECG, CODE-15%) | Expand at first use and cite the dataset: Physikalisch-Technische Bundesanstalt electrocardiography dataset (PTB-XL) |
| `vs.` | `versus` or `compared with` |
| `i.e.` or `e.g.` | `that is`, `for example`, or direct wording |
| `mean +/- SD` | `mean (SD)` |
| Three-decimal metrics anywhere, including CI bounds | Two decimals, or report the paired difference |
| Rationale for a standard method | Name the method and stop |
| Explaining what a metric means | Cite it; the reader knows |
| "No sample size calculation was performed" | Delete. Report what you did |
| "We do not report X because..." | Delete. Report what you report |
| Restating the Introduction inside Methods or Discussion | Describe once, cite from the other location |
| Re-enumerating a previously published method | One sentence plus citation |
| Two subsections describing one cohort | One merged paragraph |
| Deleting detail with no destination | Route to a named supplementary table and cite it in place |
| Pearson r or ICC alone for agreement | Bland-Altman with limits of agreement |
| Evaluative adjectives (remarkable, excellent, impressive, near-perfect) | The metric and its CI |
| "Proves", "demonstrates", or causal verbs from retrospective data | "achieved", "was associated with" |
| "Trended toward significance", "numerically superior", "higher" when the 95% CIs overlap | The estimate, its CI, and a plain statement of no significant difference, or "numerically higher, with overlapping 95% CIs" |
| "Comparable" without an equivalence margin | The paired difference and its CI |
| A limitation followed by a rebuttal | The limitation and its expected direction of bias |
| "Paves the way", "revolutionize", "we believe" | What was measured, and what still requires prospective evaluation |
| 510(k) framed as clinical validation | State as substantial equivalence to a predicate device only |
| "Received regulatory authorization" with nothing else | Regulator, year, class, and the intended use as worded, with a citation |
| NRI read as "X% more patients identified" | Event and non-event NRI separately, plus counts per 1,000 at a stated threshold |
| Combined model compared with the image-only arm | Combined against the standard clinical model alone |
| "May support risk stratification" | The user, the setting, the step in the pathway, and the action triggered |
| A performance value without outcome and horizon | "5-year MACE, AUROC 0.71" |
| Limitations before strengths | Strengths, then limitations |

---
