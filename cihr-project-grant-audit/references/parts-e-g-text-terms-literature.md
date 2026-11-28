# cihr-project-grant-audit: Parts E, F, and G procedures

## Part E: Content Issues

### Procedure

1. **Garbled text detection**: Search for patterns indicating splice errors from tracked-change acceptance:
   - Period immediately followed by lowercase letter with no space: `\.\w` (excluding known abbreviations like "e.g.", "i.e.", "et al.", "vs.", decimal numbers, URLs)
   - Orphan fragments: short phrases (< 5 words) that don't connect grammatically to surrounding text
   - Possessive markers without antecedent: `'s` preceded by whitespace or punctuation instead of a noun
   - Sentence fragments ending abruptly mid-thought

2. **Missing spaces**: Search for:
   - Lowercase immediately followed by uppercase: `[a-z][A-Z]` (e.g., "patientsThe" should be "patients. The")
   - Digit immediately followed by letter in non-standard ways: `\d[a-zA-Z]` (excluding units like "3D", "p53", "12-lead", known abbreviations)
   - Period followed by uppercase with no space: `\.[A-Z]` (excluding abbreviations)
   - Reference number fused with following text: `\d{1,3}[A-Z][a-z]` (e.g., "15We" — superscript reference merged with next word)

3. **Duplicate fragments**: Search for:
   - Near-identical sentences or phrases within 500 characters of each other
   - Paragraphs that restate the same information in slightly different words (content duplication across sections)
   - Repeated references to the same fact in close proximity (e.g., enrollment count stated in both pilot data and methods)

4. **Reference number issues**:
   - Establish a baseline: if all references appear as inline numbers (e.g., "individuals.1"), this is a .docx text extraction artifact, not a document error. Note this once and do not flag each instance individually.
   - Flag genuinely inconsistent reference formatting (some superscripted, some inline)
   - Duplicate reference citations

5. **Empty URL placeholders**: Search for empty parentheses `\(\s*\)` — these typically indicate stripped hyperlinks from .docx export. Flag each and note the context (platform name, website, etc.).

6. **Grammar errors**: Beyond formatting issues, check for grammatical errors in critical sentences (hypothesis statements, method descriptions, endpoint definitions):
   - Subject-verb agreement errors
   - Missing words (e.g., "nor does there evidence" → missing "exist")
   - Incomplete sentences

7. **Formatting consistency**:
   - Section reference format: "Section II" vs "section II" vs "Sec II" — pick canonical and flag deviations
   - List formatting: mixing numbered lists (1-, 2-) with bullet points within the same section
   - Parenthetical style: "(see X)" vs "— see X" — flag inconsistencies
   - Hyphenation: "non-ischemic" vs "nonischemic" — flag inconsistencies

8. **Paragraph numbering gaps**: In .docx text extraction, non-contiguous paragraph numbers indicate removed elements (figures, tables, text boxes). Flag these as potential missing content and note that figures/tables should be reviewed in the original .docx.

## Part F: Terminology and Abbreviation Consistency

### Step 1: Auto-Discover Abbreviations

Scan the entire document to build an abbreviation registry using these detection patterns:

1. **Parenthetical definitions** (most reliable): `full term (ABBR)` pattern
   - Regex: `([A-Za-z][\w\s\-/]+)\s*\(([A-Z][A-Za-z0-9\-+/]{1,15})\)`
   - Captures: the full term + its abbreviation
   - Example: "non-ischemic cardiomyopathy (NICM)" → registers NICM, defined at this location

2. **Undefined uppercase sequences**: Find all tokens matching `[A-Z]{2,}[a-z0-9+\-]*` that were NOT captured by pattern 1
   - These are abbreviations used without a parenthetical definition in the document
   - Filter out: section headings in all-caps, Roman numerals (I, II, III, IV, V, VI), single-letter variables, reference numbers
   - Each needs investigation: is it a universally known abbreviation? Or does it need a definition?

3. **Lowercase/mixed-case abbreviations**: Catch patterns like `eGFR`, `eCRF`, `co-A`, `co-PA`, `NT-proBNP`
   - Regex: `\b[a-z]+[A-Z][A-Za-z]*\b` for camelCase
   - Regex: `\b[a-z]+-[A-Z]+[a-z]*\b` for hyphenated role abbreviations
   - Regex: `\b[A-Z]{1,3}-[a-z]+[A-Z][A-Za-z]*\b` for compound biomarker names

### Step 2: Audit Each Discovered Abbreviation

For every abbreviation found in Step 1, check:

| Check | Rule | Flag |
|-------|------|------|
| Defined at first use? | First occurrence must be `full term (ABBR)` | **UNDEFINED** — no parenthetical definition found before first use |
| Used after definition? | Must appear at least once after its definition | **UNUSED** — defined but never used again (clutter) |
| Used consistently? | After definition, the full term should not reappear (use the abbreviation) | **INCONSISTENT** — full term reappears after abbreviation was defined |
| Defined only once? | Should not be re-defined later | **REDEFINED** — `full term (ABBR)` appears more than once |
| Used before definition? | No uses should precede the definition | **PREMATURE** — abbreviation appears before its parenthetical definition |

**"Universally known" threshold**: For CIHR grants, assume reviewers include at least one non-clinical methodologist and one patient partner. Abbreviations not universally known outside the specific clinical field should be defined at first use. Examples that likely need definition: disease-specific abbreviations (NICM, ARVC, HCM), imaging modalities (CMR, TTE, LGE), clinical scores (NYHA), biomarkers (NT-proBNP, eGFR). Examples that likely do NOT need definition: DNA, RNA, URL, PhD, MD.

**CIHR-specific role abbreviations**: NPA (Nominated Principal Applicant), co-PA (Co-Principal Applicant), co-A (Co-Applicant) are standard CIHR terms. They should still be defined at first use in the grant body, but their absence is a minor issue rather than a critical gap.

### Step 3: Auto-Discover Key Terms and Check Consistency

Identify recurring domain-specific terms and check for naming drift:

1. **Cohort/study names**: Find all capitalized proper nouns or named entities that appear 3+ times. For each:
   - List all variant forms (e.g., "CaNICM", "CaNICM registry", "the CaNICM study")
   - Verify referent is always unambiguous
   - If multiple registries/cohorts exist, verify each reference clearly identifies which one

2. **Endpoint/outcome terms**: Extract all phrases near "outcome", "endpoint", "primary", "secondary", "composite", "event". For each unique endpoint:
   - Collect every variant phrasing across the document
   - Flag if the same outcome uses different wording in different sections
   - Flag if composite endpoint components differ between where they are listed

3. **Statistical method terms**: Extract all named statistical methods (search for "regression", "model", "analysis", "test", "statistic", "score"). For each:
   - Collect all variant forms
   - Identify the most complete form as canonical
   - Flag naming inconsistencies
   - **Check proper noun spelling**: For named methods (Harrell's C, Kaplan-Meier, Cox, Akaike, Fine-Gray, Bayesian), verify consistent and correct spelling across the document

4. **Gene/protein names**: Find gene-like tokens (2-6 uppercase letters, optionally followed by digits). For each:
   - Check if italicized (gene names should be italicized per HUGO/HGNC convention) — **note**: this check requires the original .docx; text extraction loses italics formatting. Flag for .docx-level verification.
   - Check if gene lists are consistent across sections (e.g., if "high-risk genes" is defined as a specific set, does the set stay the same across aims? If different, is the rationale for different lists explicitly stated?)
   - Check variant nomenclature consistency (e.g., "p.Arg14del" vs "R14del")

5. **Person/institution names**: Extract all named individuals and institutions. For each:
   - Collect all variant forms
   - Verify consistent role labeling ("co-A" vs "co-PA" vs "collaborator")
   - Verify all site PIs mentioned in methods also appear in the site list section
   - Verify all individuals referenced as "support letter from Dr. X" are listed in the team section
   - Verify all individuals assigned specific tasks (e.g., "event adjudication by co-A Roberts and Rivard") appear in the expertise section

### Output Format

| Category | Term | Variants Found | First Occurrence (para #) | Definition Location | Issues |
|----------|------|---------------|--------------------------|--------------------|---------|
| Abbreviation | NICM | NICM, non-ischemic cardiomyopathy | Para 2 | Para 2: "Non-ischemic cardiomyopathy (NICM)" | OK |
| Abbreviation | GDMT | GDMT, guideline-directed medical therapy | Para 3 | Para 3 | INCONSISTENT: full term reused in para 28 after definition |
| Abbreviation | AIC | AIC | Para 31 | Para 36: "Akaike information criterion (AIC)" | OK (defined at first non-passing use) |
| Abbreviation | NPA | NPA | Para 14 | None | UNDEFINED: CIHR role term, minor |
| Endpoint | Primary (Aim 1) | "sustained VA", "ventricular arrhythmia", "VA" | Para 30 | — | 3 variant forms across document |
| Gene list | High-risk VA genes | {FLNC,DES,PLN,DSP,LMNA,TMEM43,RBM20} | Para 28 | — | List differs in Aim 2 (adds BAG3, drops DES/TMEM43); rationale not stated |
| Stat method | C-statistic | "Harrell's C-statistic", "Harrel's C-statistic" | — | — | Misspelling: "Harrel" should be "Harrell" |
| Institution | MHI | "Montreal Heart Institute", "MHI" | Para 11 | Para 14 | 2 forms used |

## Part G: Literature-Methods Alignment

### Procedure

1. For each aim's **candidate predictors/variables**:
   - Is each predictor justified by cited literature (meta-analysis, prior study, or own pilot data)?
   - Does the cited study actually support the claimed association, or is it tangential?
   - Are effect sizes from cited literature consistent with what's claimed in the text?

2. For each aim's **statistical approach**:
   - Is the chosen method appropriate for the data structure (time-to-event → survival analysis, binary → logistic regression)?
   - If a specific approach is cited as precedent (e.g., "following a similar approach as X"), does the cited study actually use that approach?
   - Are validation methods consistent with cited methodological standards?
   - **Methodology currency**: Is the chosen approach current best practice? For prediction models, check compliance with TRIPOD (Transparent Reporting of a Multivariable Prediction Model) guidelines and PROBAST (Prediction model Risk Of Bias ASsessment Tool). For AI/ML prediction models, check TRIPOD-AI (data preprocessing described, model interpretability addressed via saliency maps/SHAP, prospective validation plan). Flag traditional approaches that contemporary guidelines advise against (e.g., backward stepwise selection vs. penalized regression like LASSO/elastic net) unless explicitly justified.

3. For **sample size justifications**:
   - Are event rates cited from studies with comparable populations?
   - If multiple event rate estimates are cited, is the range honestly represented?
   - Does the chosen "conservative" estimate actually come from the most comparable study?

4. For **pilot data claims**:
   - Are statistics correctly reported (HR, CI, p-values match what's stated)?
   - Are pilot results from the applicant's own work, or repurposed from collaborators?
   - Is the pilot population comparable to the proposed study population?
   - **Confidence interval width**: Are CIs around pilot estimates narrow enough to support the claims being built on them? Flag wide CIs (e.g., AUC 0.87 [0.73–0.97] spans from "fair" to "near-perfect") and note the uncertainty.

5. For **epidemiological/rationale claims**: Check that prevalence figures, event rates, and burden-of-disease statistics in the background/rationale section are supported by citations. An unsupported prevalence figure is as problematic as an unsupported statistical choice.

6. **Evidence quality check**: For each cited reference supporting a key claim, note whether it is:
   - **Peer-reviewed**: published in a journal
   - **Preprint**: medRxiv, bioRxiv, SSRN, etc.
   - **Unpublished**: "unpublished data", "manuscript under review"
   - Flag claims where major methodological decisions rest on non-peer-reviewed evidence.

7. Flag issues:
   - **SUPPORTED**: Literature clearly supports the claim (peer-reviewed)
   - **WEAK**: Literature is tangential, from a substantially different population, or based on preprint/unpublished data
   - **OVERCLAIMED**: The text overstates what the cited literature shows
   - **UNSUPPORTED**: No citation provided for a key claim (methodological or epidemiological)
   - **INCONSISTENT**: Cited effect size doesn't match what's stated in the text

### Output Format

| Claim | Citation(s) | Evidence Quality | Assessment | Notes |
|-------|------------|-----------------|------------|-------|
| "LGE predictive of VA (HR 2.37)" | Pilot data (MHI cohort) | Own data | SUPPORTED | Correctly reported |
| "event rate of 4.5% in meta-analysis" | Ref 39 | Peer-reviewed | SUPPORTED | Meta-analysis of 11,000 patients |
| "NICM PGS may predict incident NICM" | Ref 30 (medRxiv) | Preprint | WEAK | Not peer-reviewed; major predictor (PGSNICM) rests on this |
| "PGS will be incorporated into practice in the very near future" | Refs 31-32 | Peer-reviewed | OVERCLAIMED | Consensus statements discuss potential, don't recommend |
| "Only 5% of patients with ICD having appropriate therapy" | None | — | UNSUPPORTED | Common estimate but no citation provided |
| Backward stepwise selection by AIC | Standard | — | WEAK | TRIPOD recommends against stepwise; penalized regression preferred unless justified |
