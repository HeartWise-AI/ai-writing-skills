# cihr-project-grant-audit: Parts B and C procedures, and non-RCT versus RCT differences

## Part B: Cross-Reference Verification

### Procedure

1. Use regex to find all internal references. Patterns include:
   - `Section [IVX]+` or `Section \d+`
   - `Aim \d+[A-C]?`
   - `see (above|below|Section|Aim|Table|Figure)`
   - `as described (in|above|below|previously)`
   - `see (support |reference )?letter(s)? from`
   - `presented in Section`
   - Parenthetical references like `(Section II)` or `(see Aim 1A)`
   - Role-based references: `co-A [Name]`, `co-PA [Name]`, `NPA`, `the NPA`
   - Empty parentheses `()` or `( )` — likely stripped URLs from .docx export

2. For each reference:
   - Note the source location (which section makes the reference)
   - Note the target (what is being referenced)
   - Verify the target exists and contains the claimed content

3. For every person named in a "support letter from Dr. X" reference, verify they appear in the Expertise section with a role description.

4. Flag issues:
   - **OK**: Referenced content exists and matches the claim
   - **BROKEN**: Target section/figure/table does not exist
   - **STALE**: Target exists but content doesn't match what's claimed
   - **VAGUE**: Reference is too imprecise to verify (e.g., "as mentioned above" without specifying where)
   - **STRIPPED**: Empty parentheses indicating a removed URL/hyperlink

### Common Issues

- Support letters referenced by name but the letter author's role isn't described in the team section
- "See preliminary results" without specifying which subsection of pilot data
- Figure/Table references that don't match actual numbering
- Cross-references between aims that claim shared methods but the methods differ in detail
- "As described above" spanning multiple pages — reader cannot locate the referent
- Empty parentheses `()` where URLs were stripped during document conversion
- A person named as co-A for a specific task (e.g., event adjudication) who does not appear in the site PI list or team expertise section

### Output Format

| Reference Text | Source Location | Target | Status | Notes |
|---------------|----------------|--------|--------|-------|
| "see Section II" | Aim 1 rationale | Section II: Pilot Data | OK | |
| "support letter from Dr. X" | Section VI | Support letters | OK | Letter included |
| "as described above" | Aim 2 methods | Unclear | VAGUE | Which section? |
| "()" after platform name | Section III | URL | STRIPPED | Hyperlink removed |
| "co-A Rivard" | Aim 1 outcomes | Section VI Expertise | BROKEN | Rivard not in expertise section |

## Part C: Non-RCT Grant Section Completeness

### Procedure

1. Extract all section headings from the document
2. Map each heading to the expected content areas
3. Flag missing content areas (not just missing headings — the content may exist under a different heading)
4. Verify that each content area has substantive treatment (not just a sentence)

### Expected Content Areas

| Area | Required? | Typical Heading | What to Check |
|------|-----------|----------------|---------------|
| Background & Knowledge Gap | Yes | "Background", "Introduction" | Burden of disease, current standard, specific gaps |
| Central Hypothesis | Yes | Within background or separate | Explicitly stated, testable |
| Pilot/Preliminary Data | Yes | "Pilot Data", "Preliminary Results" | Own team's data, not just literature |
| Study Design & Population | Yes | "Methods", "Study Design" | Design type, inclusion/exclusion, setting |
| Specific Aims (each) | Yes | "Aim 1", "Aim 2" | Each aim has full chain (Part A) |
| Outcomes/Endpoints | Yes | Within aims or separate | Defined per aim with adjudication |
| Analysis Plan | Yes | Within aims or separate | Statistical methods per aim |
| Sample Size/Feasibility | Yes | Within aims or separate | Power/events per variable |
| Sex & Gender (SGBA+) | Yes | "Sex and Gender" | Not tokenistic — integrated into aims; sex AND gender addressed separately; stratified analyses committed |
| EDI (Equity, Diversity, Inclusion) | Yes | Within SGBA+ or separate | Addresses diversity beyond sex/gender: race/ethnicity, socioeconomic status, geographic barriers; recruitment strategies for underrepresented populations |
| Patient Engagement | Yes | "Patient Engagement" | Named patient partners, specific contributions to design/conduct/dissemination |
| Knowledge Translation | Yes | "Knowledge Translation", "KT" | Dissemination plan, guideline pathway, clinical tools |
| Team & Expertise | Yes | "Expertise", "Team" | Each member's role and contribution |
| Data Management & Privacy | Yes | "Data Management" | Storage, security, governance |
| Ethics & Regulatory | Yes | Within methods or separate | REB approval, multi-site harmonization, consent process, privacy law compliance |
| Timeline & Milestones | Yes | "Timeline", Gantt chart | Year-by-year milestones, recruitment targets, deliverable dates |
| Training Plan | Recommended | Within expertise or separate | Trainees named, mentorship structure, skill development |
| Resources | Recommended | "Resources" | Infrastructure, existing support |
| Potential Challenges | Recommended | "Challenges", "Limitations" | Mitigation strategies — specific, not vague |
| Concluding Remarks | Recommended | "Concluding Remarks" | Summary of significance |

### Common Issues

- SGBA+ reduced to a single paragraph stating "sex will be included as a covariate" — should pervade aims
- Patient engagement section names a foundation but doesn't describe specific contributions to the study design
- Knowledge translation limited to "conferences and publications" without naming guideline bodies or clinical tools
- No explicit mention of EDI considerations beyond sex/gender
- Challenges section lists problems but mitigation strategies are vague or absent
- No timeline or milestones — CIHR expects year-by-year deliverables
- Ethics section limited to one sentence about REB approval at a single site; no discussion of multi-site harmonization
- Trainees mentioned in passing ("trainees are expected to contribute") but no structured training plan

## Quick Reference: Non-RCT vs RCT Audit Differences

| Aspect | RCT Audit | Non-RCT Audit (this skill) |
|--------|-----------|---------------------------|
| Section structure | CIHR mandatory 1.1–3.3 headings | Flexible, aim-based organization |
| Traceability chain | Objective → Endpoint → Analysis | Aim → Hypothesis → Endpoint → Methods → Sample size |
| Sub-aims | Usually not applicable | Common (1A, 1B, 1C); each needs own chain |
| Randomization/blinding | Required sections | N/A |
| DSMB | Required | Typically N/A (no intervention) |
| Intervention description | Required (experimental + control) | N/A |
| Validation strategy | May not apply | Critical for prediction models |
| Pilot data | May be in "Prior work" section | Often a dedicated section |
| Competing risks | May not apply | Frequently relevant (death as competing risk) |
| Design-specific biases | Protocol violations, unblinding | Immortal time, ascertainment, informative censoring |
| AI/ML components | Optional | Common; check architecture, training/test split, baseline comparison |
| Recruitment | Per-arm calculation | Total enrollment with event rate justification |
| Methodology guidelines | CONSORT, SPIRIT | TRIPOD, PROBAST (for prediction models) |
| Timeline | Trial phases/milestones | Year-by-year deliverables |
