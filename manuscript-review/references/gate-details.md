# manuscript-review: gate details (G1, G2, G4)

## G1 detail: token categories, dataset expansions, verification logic, failure modes

**It applies to four categories, all of which count:**

1. Clinical and statistical terms: AUROC, LVEF, PCI, CI, SD, PPV, NPV.
2. Datasets and registries, including public benchmark datasets whose names are themselves acronyms. These are the most commonly left unexpanded, because authors treat the dataset name as a proper noun.
3. Model, architecture, and method names: CNN, Transformer, LSTM, GAN, LLM. Expand these from the method's own paper or the standard reference. The dataset table does not establish them.
4. Institution, consortium, and standard names: MHI, IRB, TRIPOD, PRISMA, SCP-ECG.
5. Lowercase and mixed-case abbreviations and abbreviated units that an all-caps scan misses: bpm (beats per minute), mmHg (millimetres of mercury), msec (milliseconds), SpO2 (peripheral capillary oxygen saturation). Ordinary English words are not abbreviations.

Do not flag ordinary numbers or numeric expressions. `95%`, `15%`, and `12-lead` are not abbreviations. Also skip ranges, version strings, and figure and table labels. A hyphen or a percent sign does not by itself make a token an abbreviation.

**Known dataset expansions to check on sight.** If any of these appear, the manuscript must expand it at first mention in each major section. The expansion must match the dataset's own publication, not a plausible guess:

| Short form | Expansion to accept | Reject |
|---|---|---|
| PTB-XL | Physikalisch-Technische Bundesanstalt electrocardiography dataset (PTB-XL). Source title: "PTB-XL, a large publicly available electrocardiography dataset" (Wagner et al.) | "Physikalisch-Technische Bundesanstalt XL". XL is not part of the institution name |
| MIMIC-IV | Medical Information Mart for Intensive Care IV (MIMIC-IV) | |
| MIMIC-IV-ECG | Diagnostic Electrocardiogram Matched Subset of MIMIC-IV (MIMIC-IV-ECG). Source title: "MIMIC-IV-ECG: Diagnostic Electrocardiogram Matched Subset" (Gow et al.). It is a module of MIMIC-IV | "Electrocardiography module" as a coined gloss, or treating it as a separate database |
| MIMIC-III | Medical Information Mart for Intensive Care III (MIMIC-III) | |
| CODE-15% | 15% subset of the Clinical Outcomes in Digital Electrocardiography (CODE) dataset (CODE-15%). Source title: "CODE-15%: a large scale annotated dataset of 12-lead ECGs" | A dataset named "CODE-15" |
| CODE-II | CODE-II, the large-scale electrocardiography dataset of the Clinical Outcomes in Digital Electrocardiography (CODE) cohort. Source title: "CODE-II: a large-scale dataset for artificial intelligence in ECG analysis" | "Clinical Outcomes in Digital Electrocardiography II" |
| CPSC 2018 | China Physiological Signal Challenge 2018 (CPSC 2018) | |
| eICU-CRD | eICU Collaborative Research Database (eICU-CRD). Source: Pollard et al. | Expanding bare "eICU" into "(eICU-CRD)". Bare "eICU" is the telehealth program; the database short form is eICU-CRD |
| NHANES | National Health and Nutrition Examination Survey (NHANES) | |
| UK Biobank | no abbreviation; write the full name every time | |
| CHUM | Centre hospitalier de l'Université de Montréal (CHUM) | The unaccented gloss "Universite de Montreal" |
| MHI | Montreal Heart Institute (MHI) | |

**Verification logic:**

```
FOR each abbreviation in the categories above
    (all-caps tokens of length 2 or more;
     lowercase and mixed-case abbreviations and units such as bpm, mmHg, msec, SpO2;
     dataset short names such as PTB-XL, MIMIC-IV-ECG, CODE-15%):
  SKIP ordinary numeric expressions, including 95%, 15%, and 12-lead
  SKIP ranges, version strings, and figure or table labels
  FOR each major section (Abstract, Introduction, Methods, Results, Discussion):
    FIND the first occurrence in that section, including its figure captions and table footnotes
    CHECK that the expansion appears at or before that first occurrence
    FOR all-caps tokens of length 2 to 5, and for bpm, mmHg, msec, and SpO2:
      CHECK for "(TOKEN)" within 80 characters of that first occurrence
  IF the token is a dataset or registry name:
    CHECK the expansion against the source table above, not an invented gloss
  IF the token is a model, architecture, or method name:
    CHECK the expansion against the method's own paper or the standard reference, not the dataset table
  IF the token appears in the Abstract and again in the body:
    REQUIRE expansion in both places; the abstract is not first use for the body
  IF the token appears only in a table or figure and nowhere in the text:
    REQUIRE it in the table footnote or figure legend
  IF the token is expanded only in the abbreviation list at the back: FAIL
```

**Failure modes to name in the review:**

- A dataset named in the Abstract but never expanded anywhere.
- An author-invented expansion that differs from the dataset's own publication. MIMIC-IV-ECG is the Diagnostic Electrocardiogram Matched Subset, a module of MIMIC-IV, not a separate database. CODE-15% is a 15% subset of the CODE dataset, not a dataset called "CODE-15." PTB-XL is the Physikalisch-Technische Bundesanstalt electrocardiography dataset; "Bundesanstalt XL" is not the institution's name.
- An abbreviation expanded in one major section and missing at first use in a later major section.
- The same abbreviation expanded differently in two places.
- A bare dataset short name with no citation, so the reader cannot reach the expansion or the source.

## G2 detail: before-and-after examples, verification logic

**Before and after:**

| Original | Revision | Signal |
|---|---|---|
| Remarkably, the model achieved near-perfect discrimination (AUROC 0.98). | The model achieved an AUROC of 0.98 (95% CI 0.97 to 0.98). | 1 |
| Although performance was slightly lower in women (AUROC 0.86 versus 0.91), this is unlikely to be clinically meaningful and the model remained highly accurate. | AUROC was lower in women than in men (0.86 compared with 0.91). | 3, 4 |
| This study proves that AI-enabled ECG can transform heart failure screening. | In this retrospective cohort, the model identified reduced ejection fraction with an AUROC of 0.92; its effect on screening outcomes requires prospective evaluation. | 2, 6, 9 |
| The single-centre design is a minor limitation that does not detract from our findings, given the size of the cohort. | Data came from a single centre, which may limit transportability to other populations and acquisition systems. | 5 |

**Verification logic:**

```
FOR each sentence in Abstract, Introduction, Results, Discussion, figure legends and cover letter:
  SCAN for signals 1 to 10
  CLASSIFY study design per claim and CHECK verb against the evidence-matched table
  PAIR each favorable result with its unfavorable counterpart (subgroup, cohort, comparator)
    CHECK equal placement, precision and wording; FAIL if asymmetric
  FOR each flagged sentence:
    REWRITE in place per rewrite rules
    VERIFY numbers, CIs, cohort sizes and citations are identical to the original
  RE-SCAN revised text; residual flagged sentences must be zero
```

## G4 detail: verification logic

**Verification Logic:**

```javascript
FOR each headline result (Abstract, first Discussion paragraph, Conclusion):
  ANSWER the six so-what questions from the manuscript text
  FOR each unanswered question:
    WRITE the missing sentences from manuscript or cited-source numbers
    IF a number is unavailable: INSERT an [AUTHORS: ...] query and a labelled illustration
  FOR each NRI or "added value" claim:
    CHECK event and non-event components, risk categories, and comparator arm
  FOR each regulatory or commercial claim:
    CHECK regulator, year, class, verbatim intended use, citation
IF the test is an add-on to standard assessment: CHECK the three-arm figure exists
```
