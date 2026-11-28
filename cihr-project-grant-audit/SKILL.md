---
name: cihr-project-grant-audit
description: "Audit CIHR Project Grant applications and resubmissions, RCT protocols and non-RCT designs: aim-method traceability, estimand/endpoint/analysis coherence, reviewer-response closure, cross-document consistency, feasibility, budget alignment, statistics, terminology. Use when auditing, reviewing, QCing or responding to reviewers on a CIHR grant or trial protocol."
metadata:
  notion_page_id: 3d10855e-87b6-81a9-892b-f9d8c6ae4e31
---

# CIHR Project Grant Audit

## Overview

Systematic audit of a CIHR Project Grant application for a non-RCT study (registry, cohort, prediction model, biobank, AI/technology, observational). Produces a structured checklist (markdown), applies tracked changes for fixable issues, and adds comments for items requiring investigator judgment.

Non-RCT CIHR grants typically organize around **Specific Aims**, each with its own rationale, hypothesis, endpoints, and analysis plan — rather than the numbered RCT section structure (1.1–3.3). This audit is designed for that architecture.

The audit has eight parts. Each part can surface issues that require either tracked changes (fixable problems) or comments (judgment calls).

## Step 0: Decide RCT or non-RCT first

Classify the application before any other step. It is an **RCT protocol** when it randomizes participants, providers, or sites and follows the CIHR mandatory RCT headings (1.1 to 3.3); everything else (registry, cohort, prediction model, biobank, AI/technology, observational) takes the non-RCT path. If unsure, see the non-RCT versus RCT table at the end of `references/parts-b-c-crossrefs-sections.md`.

- **Non-RCT**: run Parts A to H below as written.
- **RCT**: read `references/rct-parts-a-d.md` and use its Prerequisites and Parts A to D (objective-endpoint-analysis traceability with estimand, analysis population, sample-size and clustering checks; RCT cross-references; section compliance against `references/rct-headings.md`, including DSMB and randomization headings; trial budget alignment) in place of the non-RCT Prerequisites and Parts A to D. Then run Parts E and F below and Part H, adding the trial-specific checks, output checklist, and Quick Reference rows in `references/rct-parts-f-g-additions.md`. Part G (literature-methods alignment) applies to both paths.
- For an RCT, `scripts/run_audit.py <plain_text_file> [--output audit_results.md]` runs the mechanical checks first (numbered-section cross-references, garbled text, duplicate fragments, abbreviations, arm naming, statistical method naming); it reads plain text and keys on numbered RCT headings, so on a non-RCT grant use only its Part E and F output.

## SBAR, clear communication, and version comparison

Use these requirements for grant reviews and revisions, alongside Parts A–H.

### Lead with SBAR

Start the review summary with four concise, clearly labeled parts:

- **Situation:** State the proposal's purpose, the requested revision, and the most important current finding.
- **Background:** Give only the context needed to understand the finding. Identify the exact versions inspected and relevant study constraints.
- **Assessment:** Explain the main strengths, substantive differences, and remaining problems in priority order. Separate verified facts, interpretation, and unresolved assumptions.
- **Recommendation:** State what was changed, what still needs the investigator's decision, and the next concrete action. Link the revised document and identify any checks that could not be completed.

Use the same Situation → Background → Assessment → Recommendation logic to make the proposal's opening rationale clear: clinical problem, relevant evidence, unresolved gap, and proposed study. Preserve required funder headings and the author's chosen structure; SBAR is a communication framework, not a reason to replace every grant section.

Write short, direct sentences with one main point each. Define abbreviations on first use and explain why a methodological issue matters. Replace generic reassurances and repeated caveats with the specific issue, its consequence, and a practical fix. Keep the summary brief; place detailed evidence and audit tables in the accompanying review.

### Compare versions before revising

- Identify each source by exact filename, date or revision, and available authorship evidence. Do not infer authorship from a filename alone. If an earlier assistant version is only a likely baseline, say so.
- Compare the user's current text with the earlier version and summarize substantive changes, not every wording edit. Record the earlier wording or design, the user's change, and how it is handled in the final document.
- Preserve the user's substantive choices and concise prose unless they conflict with the latest request or create a demonstrable problem. Do not automatically restore deleted explanations, caveats, sample-size paragraphs, patient-partnership content, or analysis mechanics. Flag any required content that is now missing and explain why.
- Establish the actual cohort and data source, existing versus newly developed models, verified model inputs and outputs, time zero, outcome definitions, analysis site, and team roles before expanding the narrative. Use concrete names when supported rather than generic cohort or AI boilerplate. Do not invent unverified model outputs or data availability.
- Explain the principal model comparison clearly, then the secondary or individual-model comparisons, following the investigator's specified design. Keep the same model names, predictors, reference model, and comparison order in the prose, figure, and analysis plan.
- Distinguish project delivery duration from the cohort's observation period and the clinical prediction or follow-up window. Propagate a requested timing change to the affected milestones and deliverables without silently changing unrelated windows.
- After shortening or restructuring, recheck cohort and data-use statements, model fitting versus fixed-model evaluation, validation claims, endpoint implications, dangling fragments, and citation-reference matches. A removed paragraph must not leave an unsupported claim elsewhere.
- Inspect actual DOCX revision markup and comments. A filename containing “Tracked” does not prove that tracked changes exist. Report whether changes were structurally verified and preserve existing author revisions.

### Completion checklist

- [ ] SBAR summary is present and understandable without reading the full audit.
- [ ] The exact comparison sources and any provenance uncertainty are stated.
- [ ] The user's substantive changes are preserved or explicitly discussed.
- [ ] Implemented edits, suggested edits, and investigator decisions are clearly separated.
- [ ] Cohort, model comparisons, timing, figures, and references agree in the inspected files.
- [ ] Requested tracked changes and comments were verified in the document, not inferred from its name.

## Prerequisites

Before starting the audit:

1. Extract the .docx text using `python-docx` or direct XML parsing
2. Identify the document's section structure (headings, subheadings, Roman numerals, etc.)
3. Build a section index mapping heading text to paragraph positions
4. If a budget file is provided, extract its text as well
5. Note: .docx text extraction loses formatting (italics, superscripts, subscripts). Flag items requiring .docx-level verification (gene name italicization, superscript reference numbers, subscript terms)

## Part A: Aim-Objective-Hypothesis-Endpoint-Methods Traceability Matrix

Every **Specific Aim** — and every **sub-aim** (1A, 1B, 1C, 2A, 2B, etc.) — must have a complete chain:

1. **Aim statement** — a high-level goal (e.g., "Aim 1: Arrhythmic risk prediction")
2. **Rationale** — why this aim matters, grounded in cited literature
3. **Hypothesis** — a testable prediction (must appear explicitly as "We hypothesize that...")
4. **Endpoints/Outcomes** — primary and secondary outcomes with exact definitions (measurement, timing, data source, adjudication plan)
5. **Analysis plan** — statistical method, model structure, covariates, validation approach, pre-specified subgroups
6. **Sample size/feasibility** — event counts, required N, recruitment evidence
7. **Expected results** — anticipated clinical impact and deliverables

### Procedure

1. Extract each Specific Aim from the document (look for "Aim 1", "Aim 2", "Specific Aim", or equivalent heading patterns). Also identify sub-aims (1A, 1B, 1C, etc.) — each sub-aim is treated as a separate traceability chain.

2. For each aim and sub-aim, locate and verify:

   a. **Hypothesis present?** Search for explicit hypothesis statement. Flag if missing or vague.
   b. **Endpoints defined?** For each stated outcome:
      - Is the outcome precisely defined (not just named)?
      - Is the measurement method specified (instrument, data source, timing)?
      - Are primary vs. secondary vs. exploratory outcomes clearly distinguished?
      - **Adjudication**: For composite endpoints, is each component defined? Who adjudicates events? What criteria are used? Is adjudication blinded? If different aims have different endpoint types (e.g., arrhythmic vs. HF), verify that adjudicators have relevant expertise for each aim's endpoints.
   c. **Analysis plan complete?** For each endpoint:
      - Is the statistical method named (e.g., Cox regression, logistic regression, C-statistic)?
      - Are covariates/candidate predictors listed?
      - Is the validation strategy described (internal: bootstrapping/cross-validation; external: named cohort)?
      - For each named external validation cohort: does the text confirm which required predictor variables are available in that cohort?
      - Are pre-specified subgroups listed (sex, age, genotype, site)?
      - Is handling of missing data described (e.g., multiple imputation)?
      - Are competing risks addressed if relevant? For prediction models, Fine-Gray subdistribution hazards are appropriate. For etiologic/causal aims, cause-specific hazards may be more informative. Verify the chosen approach matches the aim's purpose.
      - For exploratory analyses (PCA, dimension reduction, "we will also explore..."): is there a pre-specified stopping rule, multiple testing strategy, and acknowledgment that results are hypothesis-generating?
   d. **Sample size justified?**
      - Is the events-per-variable ratio reported and justified with a cited sample-size method?
      - Is the assumed event rate cited with source?
      - Does the recruitment projection support the required N?
      - Is a worst-case scenario considered?
      - For sub-aims: is sample size separately justified (not just inherited from the parent aim)?
      - For AI/deep learning sub-aims: is the training set size justified relative to model complexity? Is the number of events in the test set reported and justified with a cited sample-size method for reliable performance estimation? Flag when test sets have very few events.
      - For recruitment feasibility projections: verify that the reference population (registry, clinic volume) matches the proposed study population. Extrapolations from registries with different disease populations should be flagged.
   e. **Literature-methods alignment?** (see Part G for full procedure)
      - Does the cited literature actually support the chosen methods and candidate predictors?

3. **Cross-aim consistency check**: After auditing each aim individually, compare across aims:
   - Do gene lists, predictor lists, or variable definitions differ between aims? If so, is the rationale for the difference explicitly stated?
   - Is missing data handling described for every aim (not just the first)? A cross-reference such as "as per Aim 1" is acceptable only if the referenced approach fully applies. If the new aim has different variables, different cohort characteristics, or different missingness patterns, the strategy should be independently described.
   - Are endpoint definitions consistent where they should be (e.g., "sustained VA" in background vs. Aim 1)?
   - If aims share a cohort, is the derivation/validation split described for each aim?

4. **Design-specific bias check**: For ambispective/retrospective-prospective designs, verify:
   - Is time zero clearly defined?
   - Is immortal time bias addressed?
   - Is informative censoring discussed?
   - Are secular trends in treatment acknowledged?
   - For retrospective components: is ascertainment bias addressed?
   - For registry/cohort studies with treatment changes over follow-up: is time-varying treatment handled appropriately (time-dependent covariates, landmark analysis, or marginal structural models)? A single baseline measurement of medication may introduce bias.

5. Flag gaps:
   - **GAP**: Component entirely missing (e.g., no hypothesis for Aim 2, no adjudication plan)
   - **PARTIAL**: Component present but incomplete (e.g., analysis plan says "Cox regression" without specifying covariates, competing risks, or validation)
   - **MISMATCH**: Component present but inconsistent with another part of the chain (e.g., hypothesis mentions "outperform LVEF alone" but analysis plan doesn't include a comparison to LVEF-only model)
   - **OK**: Complete and internally consistent

### Output Format

| Aim | Component | Content Summary | Status | Notes |
|-----|-----------|----------------|--------|-------|
| 1 | Hypothesis | "multimodality approach can outperform..." | OK | Testable, specific |
| 1 | Primary endpoint | Sustained VA (VT, ICD therapy, SCD) | OK | Well-defined with adjudication |
| 1A | Analysis plan | Cox PH, backward selection, C-statistic | OK | Comprehensive |
| 1B | Sample size | External validation N | PARTIAL | Split between derivation/validation not pre-specified |
| 1C | Sample size | ML training set | GAP | No minimum N justified for deep learning |
| 2 | Missing data | Not mentioned | GAP | Only Aim 1 describes multiple imputation |
| Cross-aim | Gene lists | Aim 1 vs Aim 2 differ | MISMATCH | BAG3 added, DES/TMEM43 dropped; rationale not stated |

### Common Issues

- Hypothesis is stated in the background/rationale but not repeated in the aim-specific methods section
- Exploratory analyses mentioned in passing but with no formal analysis plan
- Validation cohort referenced by name but without confirming it has the same variables
- Candidate predictors in the analysis plan don't fully match those in the rationale or pilot data
- Composite endpoints list components without defining each or specifying adjudication
- AI/ML aims describe model architecture but lack a plan for comparing to a simpler baseline model
- Event rate assumptions drawn from studies with different inclusion criteria
- Sub-aims inherit sample size from parent aim without separate justification
- Different gene lists across aims without explicit rationale for the difference
- Missing data strategy described in one aim but not carried through to subsequent aims

## Part B: Cross-Reference Verification

Every internal reference ("Section X", "Aim 1A", "see above", "as described in...", "see support letter from...") must point to real content.

Before running Part B, read `references/parts-b-c-crossrefs-sections.md` (Part B): regex patterns, status flags, common issues, and output table.

## Part C: Non-RCT Grant Section Completeness

Non-RCT CIHR Project Grants do not follow the mandatory RCT heading structure (1.1–3.3). Instead, check against the expected content areas for a competitive application. Compare the document against the reference structure in `references/cihr-non-rct-sections.md`.

Before running Part C, read `references/parts-b-c-crossrefs-sections.md` (Part C): procedure, expected content areas table, and common issues.

## Part D: Budget-Protocol Alignment

If a budget file is provided, verify bidirectional alignment between budget and protocol.

If no budget file is provided, list all protocol commitments that imply costs (personnel, equipment, biobanking, genotyping, imaging transfers, core labs, travel, data platforms) and flag them as **UNVERIFIABLE**. This serves as a checklist for when the budget becomes available.

### Procedure

1. Extract budget line items with amounts and justifications
2. For each budget item, verify it maps to a protocol commitment:
   - Personnel: role described in the team/expertise section
   - Equipment: needed for procedures described in the protocol
   - Biobanking/genotyping: matches the sample processing described
   - Data linkages/transfers: required for the endpoints and data sources described
   - Core labs: match the imaging/analysis infrastructure described
   - Travel: justified by multi-site coordination needs
3. For each protocol commitment, verify budget support:
   - Number of sites: personnel and coordination budgets cover all sites?
   - Sample sizes: biobanking and genotyping budgets match target enrollment?
   - Imaging transfers: platform fees budgeted?
   - Training/student support: matches described trainee involvement?

### Output Format

| Category | Budget Item | Amount | Protocol Section | Alignment | Issues |
|----------|-----------|--------|-----------------|-----------|--------|

## Part E: Content Issues (Garbled Text, Duplicates, Formatting)

Scan the full document text for garbled text, missing spaces, duplicate fragments, and formatting errors.

Before running Part E, read `references/parts-e-g-text-terms-literature.md` (Part E): detection patterns for garbled text, spacing, duplicates, references, and formatting. `scripts/run_audit.py` automates the garbled-text and duplicate-fragment scans (see Step 0).

## Part F: Terminology and Abbreviation Consistency

Automatically discover and audit **all** abbreviations, key terms, cohort names, gene names, and recurring terminology in the document. This part is **grant-agnostic** — it builds registries dynamically from the document text rather than checking against a hardcoded list.

Before running Part F, read `references/parts-e-g-text-terms-literature.md` (Part F): abbreviation discovery regexes, audit rules, key-term consistency checks, and output table.

## Part G: Literature-Methods Alignment

Verify that cited literature actually supports the methodological choices AND epidemiological claims made in the grant.

Before running Part G, read `references/parts-e-g-text-terms-literature.md` (Part G): predictor, method, sample-size, pilot-data, and evidence-quality checks, with status flags and output table.

## Part H: Reviewer-Response and Resubmission Closure

Use this part whenever prior reviews, a response-to-reviewers document, or an earlier application is available. A persuasive response is not proof that a concern has been addressed. Closure requires the response claim, the revised application, and every dependent document to agree.

Before running Part H, read `references/part-h-resubmission.md`: H1 concern registry, H2 canonical parameter ledger, H3 endpoint and ascertainment audit, H4 sample-size coherence, H5 feasibility contract, H6 AI evidence maturity.

### H7. Adjudicate Closure Conservatively

Assign one status to every concern:

- **ADDRESSED**: The revised application contains a complete, internally consistent change and all dependent artifacts agree
- **PARTIALLY ADDRESSED**: A meaningful change exists, but evidence, propagation, feasibility, or methodological detail remains incomplete
- **NOT ADDRESSED**: The response repeats rationale, promises future work, or lacks a corresponding application change
- **CONTRADICTED**: The response claims a change that the current application or another artifact disproves
- **NOT APPLICABLE**: The concern no longer applies because the relevant aim, endpoint, site, or procedure was removed, with removal verified across artifacts
- **HUMAN DECISION REQUIRED**: Closure depends on an investigator choice, external agreement, clinical threshold, or data not present in the package

Do not use **ADDRESSED** when the only evidence is the response letter. Unsupported certainty is worse than an explicit residual action because reviewers can detect the mismatch.

For the Part H output, read `references/part-h-resubmission.md` (H8): the resubmission output matrix and the required closing list.

## Applying Fixes

After completing the audit:

Before writing any tracked change or comment into the .docx, read `references/applying-fixes-ooxml.md`: the body-swap serialization recipe and the comment XML steps. `scripts/docx_tracked_changes.py` implements that recipe (`DocumentEditor` with `find_replace`, `add_comment`, `save`, `save_comments`, `add_author_to_people`; needs `lxml`); set its `date` argument to the audit date, since the default is fixed.

### Output Checklist

Save the audit results as a markdown checklist file alongside the document. Begin with the SBAR summary and, when comparing versions, the substantive version comparison. Then include the detailed audit structure:

- Part A: Traceability matrix (including cross-aim consistency)
- Part B: Cross-reference table
- Part C: Section completeness table
- Part D: Budget alignment table (if budget provided) or cost-implied items list
- Part E: Content issues list with fix status
- Part F: Terminology consistency table
- Part G: Literature-methods alignment table (including evidence quality)

## Quick Reference: What Gets a Tracked Change vs a Comment

| Issue Type | Action |
|-----------|--------|
| Garbled text / splice error | Tracked change |
| Missing space | Tracked change |
| Missing word (grammar) | Tracked change |
| Duplicate fragment | Tracked change (delete duplicate) |
| Abbreviation used before definition | Comment (flag location; author decides where to define) |
| Abbreviation defined but never used | Tracked change (remove definition, use full term) |
| Full term used after abbreviation defined | Tracked change (replace with abbreviation) |
| Abbreviation redefined | Tracked change (remove second definition) |
| Cross-reference broken | Comment (flag with suggested target) |
| Cross-reference vague | Comment (suggest specific section) |
| Empty URL placeholder | Comment (note the stripped URL context) |
| Endpoint definition mismatch between sections | Comment (flag both locations, ask which is canonical) |
| Missing analysis plan for an endpoint | Comment (flag the gap, suggest what's needed) |
| Hypothesis missing for an aim | Comment (flag the aim, note expected location) |
| Literature overclaim | Comment (quote the actual finding from the cited paper) |
| Preprint-based major claim | Comment (note evidence quality concern) |
| Statistical method naming inconsistency | Tracked change (standardize to canonical form) |
| Proper noun misspelling (e.g., Harrel → Harrell) | Tracked change |
| Gene name not italicized | Tracked change (verify in .docx) |
| Gene list inconsistency across aims | Comment (flag both locations, ask for rationale) |
| Person/institution naming inconsistency (minor) | Comment noting canonical form |
| Content duplication across sections | Comment (flag both locations, suggest which to keep) |
| Missing timeline/milestones | Comment (note CIHR expectation) |
| Missing EDI discussion | Comment (note CIHR expectation) |
| Missing adjudication plan for composite endpoint | Comment (flag which endpoints lack adjudication) |

For how the non-RCT path differs from the RCT path, see `references/parts-b-c-crossrefs-sections.md` (last table); read it when unsure which checks apply to the design. RCT-only Quick Reference rows are in `references/rct-parts-f-g-additions.md`.

Provenance, rationale, original frontmatter, companion-file notes, and validation history are in `references/provenance.md`. Read it only when updating this skill.
