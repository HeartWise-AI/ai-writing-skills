# cihr-project-grant-audit: RCT protocol path, additions to Parts F and H, output checklist, quick reference

Read with Parts F and H of SKILL.md when the application is a randomized trial protocol. Text below is carried over verbatim from the former `cihr-protocol-audit` skill; checks it shared with the non-RCT audit live only in SKILL.md and its other references.

## RCT additions to Part F: Terminology and Naming Consistency

Check that key terms, group names, instrument names, and abbreviations are used consistently throughout.

1. **Arm/group names**: Extract all references to study arms. Flag inconsistencies:
   - "intervention arm" vs "AI arm" vs "EchoNext arm" vs "experimental arm"
   - "control arm" vs "usual care" vs "standard care" vs "comparator"
   - Pick the canonical name used in Section 2.1 (study design) and flag deviations

2. **Survey/instrument names**: Extract all named instruments and check consistency:
   - System Usability Scale (SUS) -- always abbreviated the same way after first use?
   - CAHPS or CAHPS-adapted -- used consistently?
   - Trust-in-automation scale -- same name each time?
   - Likert scale references -- consistent anchoring descriptions?

3. **Abbreviation discipline**:
   - Common abbreviations to check: TTE, SHD, ECG, MACE, ICC, OR, CI, FTE, DSMB, SAP, CRF

4. **Endpoint naming**: Verify that endpoint descriptions in 2.12 match the analysis plan descriptions in 2.16 (same names, same definitions)

## RCT additions to Part H: Reviewer-Response and Resubmission Closure

In the former protocol audit this was Part G. Run Part H of SKILL.md (H1 to H8) and add these trial-specific checks.

4. For diagnostic-impact and implementation trials, map the causal pathway:

   `intervention -> user receives result -> user acts -> service delivers test -> result is retrievable -> endpoint is observed`

   For every transition, require an owner, expected completion rate, evidence source, monitoring method, failure mode, and remediation rule.
5. Verify that run-in phases have a justified duration, representative users, training and competency criteria, workflow data collection, readiness thresholds, and proceed, extend, or stop rules.

A response-letter assurance alone is never sufficient for **ADDRESSED**. A recurring concern is submission-critical until the root cause, not only its wording, is removed.

## RCT Output Checklist

Save the audit results as a markdown checklist file alongside the document. Structure:
- Part A table
- Part B table
- Part C table
- Part D table (if budget provided)
- Part E issue list with fix status
- Part F consistency table
- Part G reviewer-response closure matrix and canonical-parameter search result

Part G above refers to the former protocol-audit numbering; in this skill it is the Part H resubmission matrix and canonical-parameter search result.

## RCT additions to the Quick Reference: What Gets a Tracked Change vs a Comment

These rows apply on the RCT path in addition to the Quick Reference table in SKILL.md.

| Issue Type | Action |
|-----------|--------|
| Missing analysis detail | Tracked change (add specifics) |
| Cross-reference discrepancy | Comment |
| Budget-protocol mismatch | Comment |
| Missing DSMB justification | Comment |
| Ambiguous methodology | Comment |
| Terminology inconsistency (minor) | Comment noting canonical form |
| Terminology inconsistency (in endpoint/analysis names) | Tracked change to standardize |
