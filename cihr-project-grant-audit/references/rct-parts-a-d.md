# cihr-project-grant-audit: RCT protocol path, prerequisites and Parts A to D

Use this file instead of the non-RCT Parts A to D in SKILL.md when the application is a randomized trial protocol with the CIHR mandatory RCT headings (1.1 to 3.3). Text below is carried over verbatim from the former `cihr-protocol-audit` skill.

## Prerequisites

Before starting the audit:

1. Unpack the .docx to access `word/document.xml` and related files
2. Extract plain text for analysis (use `python-docx` or direct XML parsing)
3. If a budget file is provided, extract its text as well
4. Read the `references/rct-headings.md` file for the mandatory CIHR RCT heading structure

## Part A: Objective-Endpoint-Analysis Traceability Matrix

Every objective in the protocol must have three components:
1. A clearly stated objective (usually in Section 1.2)
2. A defined endpoint or measurement (usually in Section 2.12)
3. A specified analysis plan (usually in Section 2.16)

### Procedure

1. Extract all objectives from Section 1.2 (primary, secondary, exploratory)
2. For each objective:
   - Find the corresponding endpoint definition in 2.12 (2.12.1 for primary, 2.12.2 for secondary/exploratory)
   - Find the corresponding analysis plan in 2.16 (2.16.1 for primary, 2.16.2 for secondary, 2.16.3 for sensitivity)
   - Verify the endpoint measurement method is specified (instrument name, timing, data source)
   - Verify the analysis plan specifies: statistical test, model structure, covariates/adjustments
   - State the estimand, analysis population, denominator, effect measure, and time window
   - Map the observation pathway from randomization through clinician action, reference-standard testing, result availability, and endpoint ascertainment
   - Distinguish no event, no confirmatory test, unavailable external result, death, withdrawal, and loss to follow-up
   - If observation depends on a post-randomization referral or test, assess differential or partial verification and require a correction or sensitivity plan
   - Verify that the comparator is the complete standard-care pathway, including other clinical information available to the decision-maker

3. For the primary objective, reproduce the sample-size calculation from the stated inputs and verify:
   - Control and intervention rates yield the stated absolute and relative effect
   - The powered effect measure matches the primary model output
   - Randomization level, clustering level, ICC, and cluster-size distribution are distinguished
   - Expected events per cluster support the proposed GEE, mixed-effects, or frailty model
   - Attrition inflation is compatible with the endpoint denominator and missing-outcome definition
   - Control rate, adherence, reference-standard completion, system capacity, and ICC receive sensitivity analyses when power is fragile

4. Flag gaps:
   - **GAP**: No analysis plan for this objective
   - **PARTIAL**: Analysis mentioned but lacks specifics (e.g., "descriptive statistics" without specifying which tests, stratification, or comparison methods)
   - **OK**: All three components present and specific

### Output Format

| Objective | Statement | Endpoint (Section) | Analysis Plan (Section) | Status | Notes |
|-----------|-----------|-------------------|------------------------|--------|-------|

### Common Issues

- Exploratory objectives often have endpoints defined but analysis plans that say only "descriptive statistics" without specifying comparison methods
- Provider/patient experience objectives frequently lack between-arm comparison methods for ordinal outcomes (Mann-Whitney U, Wilcoxon)
- Economic/cost-effectiveness objectives may reference a framework section (e.g., 2.15) without a dedicated analysis subsection in 2.16
- Fairness/equity analyses may list metrics (equalized odds, Brier score) without specifying the statistical framework for testing differences

## Part B: Cross-Reference Verification

Every time the document says "Section X.Y" or "see Section X", verify the referenced section contains the promised information.

### Procedure

1. Use regex to find all cross-references: patterns like `Section \d+\.\d+`, `Sec \d+\.\d+`, `(Section \d+)`, `described in \d+\.\d+`
2. For each reference:
   - Note the source location (which section makes the reference)
   - Note the target section
   - Read the target section content
   - Verify the specific information claimed to be there actually exists

3. Flag issues:
   - **OK**: Referenced information is present in the target section
   - **PARTIAL**: Target section exists but the specific referenced information is missing or different from what's claimed
   - **MISSING**: Target section does not exist

### Common Issues

- Interim analysis sections (e.g., 2.17) often describe blinded pooled analyses but get referenced for unblinded arm-specific monitoring (e.g., concordance thresholds). These are conceptually different operations that may need separate procedures.
- Sensitivity analysis sections may be referenced before they are defined
- Budget-related cross-references to protocol sections may not align with actual site counts or resource allocations

### Output Format

| Reference | Source Location | Target Section | Content Present? | Notes |
|-----------|----------------|---------------|------------------|-------|

## Part C: CIHR RCT Section Compliance

Compare protocol headings against CIHR mandatory RCT section structure. Read `references/rct-headings.md` for the required headings.

### Procedure

1. Extract all section headings from the document (with numbering)
2. Map each heading to the corresponding CIHR required heading
3. Flag missing required headings
4. Flag extra headings that don't map (not an error, just note them)
5. Verify subsection numbering is consistent (1.1, 1.2, etc.)

### Common Issues

- Section numbering in the document may not match CIHR numbering (e.g., document starts with "1. Condition and Burden" instead of "1.1")
- DSMB section (3.3) may exist but with minimal justification for not having a DSMB
- "Duration of treatment period" (2.8) may say "not applicable" for AI/decision-support trials -- this is acceptable but should be explicitly stated

## Part D: Budget-Protocol Alignment

If a budget file is provided, check that every budgeted item aligns with the protocol and every protocol commitment has budget support.

### Procedure

1. Extract budget line items with amounts and justifications
2. For each budget item, verify it maps to a protocol commitment:
   - Personnel: role described in protocol sections 3.1-3.2
   - Equipment/consumables: needed for procedures described in protocol
   - Data linkages: required for endpoints described in protocol
   - Verification studies: sample sizes match protocol
3. For each protocol commitment, verify budget support:
   - Number of sites: do personnel/equipment budgets cover all sites?
   - Sample sizes: does the verification substudy budget match the protocol target?
   - Data sources: are all required data linkage fees budgeted?
   - Computing: are on-premise and cloud costs non-duplicative and consistent with the privacy architecture?
   - Regulation: are classification, monitoring, data management, and oversight resourced if applicable?
   - Site activation: do staffing, interfaces, and consumables match the actual launch schedule and final site count?
   - Data linkage: are jurisdiction-specific extraction, governance, and legal costs included?

### Common Issues

- Coordinator coverage at N sites but protocol specifies M sites (M > N) -- needs justification for which sites have existing support
- Equipment/modules budgeted for fewer sites than the protocol describes
- Verification substudy budgets slightly over the protocol target (acceptable buffer) or under (problem)
- Training stipend amounts that don't round cleanly (e.g., $75K rounded to $90K for "benefits and adjustments")

### Output Format

| Category | Amount | Protocol Alignment | Issues |
|----------|--------|-------------------|--------|
