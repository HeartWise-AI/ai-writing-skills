---
name: cihr-grant-writing
description: Section-by-section guide for writing CIHR Project Grant applications, covering RCTs, AI/technology, observational studies, with scoring rubrics and templates. Use when drafting, reviewing, or scoring a CIHR grant application.
---

# CIHR Grant Writing Skill

## Overview

A section-by-section guide for writing CIHR Project Grant applications, modeled on the structure of the PANTHEON SLIM (Randomized Controlled Trial) grant and cross-referenced with the CardioAgent (AI/Technology) grant. This skill is generalizable across clinical trials, observational studies, AI/technology development, and other health research study designs.

Each section includes: **Requirements** (what must be present), **Expectations** (what reviewers look for), **Scoring Rubric** (weighted scoring criteria), and **Templates** (fill-in-the-blank scaffolds).

For CIHR-specific language tips, study type adaptations, and common reviewer critiques, see [the appendices](references/APPENDICES.md).

**Before drafting or revising, read Section 0 (Cross-Cutting Failure Modes) and Section 5 (Resubmission Discipline).** Section 0 covers the failures that move scores most and that authors are least able to see in their own work. Section 5 applies whenever the application has been reviewed before.

## SECTION 0: Cross-Cutting Failure Modes

These are the failure modes that repeatedly move CIHR scores, derived from analysing multiple review cycles of the same application across different committees. They are ordered by observed impact on score.

Three properties make them dangerous. First, most are **design or execution failures, not writing failures**, so line-editing does not fix them. Second, most are **locally invisible**: every individual sentence is true, and the defect only appears when two parts of the package are read against each other. Third, several are **self-inflicted and fully preventable**, which reviewers punish harder than genuine scientific uncertainty, because they read as carelessness about the trial itself.

A note on trajectory: a resubmission can score **worse** than its predecessor even when the science is better. Redesigning to fix a scientific criticism replaces a known, discounted weakness with fresh, unvetted execution errors, and reviewers who see contradictions in a revised application infer that the revision was rushed. Treat every resubmission as a new application that must survive Section 0 from scratch.

---

### F1. Numerical incoherence across documents is scored as a methods failure

**The failure.** The summary states one sample size and the body another; a figure shows a superseded endpoint; a provider count appears as three different numbers in three sections. Each statement is individually defensible. Together they are fatal.

**Why it costs so much.** Reviewers cannot audit your data, so they audit the one thing they can: whether your numbers agree with each other. A contradiction is read as direct evidence about how the trial will be run. This is the single most common cause of a large score drop, and it is scored under methodological rigour, not presentation.

**The rule.** Maintain one **canonical parameter set** and derive every appearance of every number from it. Any change to a canonical parameter triggers a full propagation pass across the body, summary, figures, budget, statistical memo, and response letter.

**What counts as a document.** Figures and tables are text. A flowchart carrying an outdated endpoint is the most damaging single error in this class because it is the first thing a reviewer looks at and the last thing an author remembers to regenerate. The same applies to embedded images, budget justifications, and appendices.

**Canonical parameter set (define these once, propagate everywhere):**

| Parameter | Notes |
|-----------|-------|
| Total N and per-arm N | Including the exact unrounded value if quoted anywhere |
| Number of sites, and the site list | Names must match support letters |
| Number of providers/clusters | One number, used in the power calculation and the model description |
| Control event rate and its source | Same wording every time |
| Effect size (state as one metric) | Do not mix RR, OR, and absolute difference across sections |
| Outcome window | Primary and each secondary |
| Power, alpha, loss to follow-up | |
| ICC / design effect | |
| Recruitment rate per site per month, and duration | Must multiply out to N |
| Study phase durations | Setup and main phase, must sum to the stated total |

---

### F2. The primary endpoint denominator must be the randomized population

**The failure.** The primary outcome is only measurable in the subset of participants who experience some post-randomization event: those who receive the confirmatory test, who are referred, who adhere, who survive to the assessment.

**Why it costs so much.** Conditioning on a post-randomization variable breaks randomization and reintroduces exactly the confounding the trial was built to eliminate. Reviewers raise this independently and repeatedly, and no amount of adjustment satisfies them, because the problem is structural rather than analytic. When the conditioning subset is small (for example, only 20% of enrolled participants receive the confirmatory test), reviewers also note that baseline balance in the analysed set is no longer guaranteed.

**The rule.** The numerator may be conditional; the denominator must be everyone randomized. Convert "time to X among those who got X" into "proportion of all randomized participants with X by time T". Participants who die, withdraw, or are never assessed are counted as not having the event under intention-to-treat, and sensitivity analyses bound the effect of that choice.

**Secondary benefit.** This usually simplifies the analysis from time-to-event with censoring and competing risks to a binary comparison, which removes a second family of reviewer objections.

---

### F3. The endpoint window must match the standard the field already accepts

**The failure.** The trial defines its own clinically meaningful window (for example, 90 days) when a national guideline or accepted access standard specifies another (for example, 30 days), and does not justify the difference.

**Why it costs so much.** Reviewers read a self-chosen, more permissive threshold as designing for feasibility or for a positive result rather than for clinical relevance. It also strands the trial: a positive result at a window nobody uses cannot change practice, which undermines the impact section too.

**The rule.** Anchor thresholds, windows, and risk categories to a named guideline and cite it. If you must deviate, justify the deviation explicitly and in advance, with the clinical reasoning stated. Extend the same discipline to the intervention: if the intervention produces categories (risk tiers, priority levels), those categories should map one-to-one onto the guideline's categories. Intermediate tiers that do not correspond to a guideline action are a recurring source of both reviewer confusion and internal inconsistency.

---

### F4. The sample size must be computed under the primary analysis model, and must reproduce

**The failure.** The power calculation uses a different method than the stated primary analysis (a t-test for a time-to-event endpoint, an unclustered z-test where the model is clustered), or the stated inputs do not arithmetically regenerate the stated N.

**Why it costs so much.** Statistical reviewers recompute. This is the most reliably checked calculation in the entire application, and a mismatch is unrecoverable within the review because it casts doubt on every other number. It is also the criticism most likely to persist across rounds, which reviewers explicitly note and penalize ("this was raised previously and not adequately addressed").

**The rule.**
- The power calculation and the primary analysis must use the same model family and the same effect metric.
- A reader must be able to reproduce N from the stated inputs alone. Show the path: unadjusted N, then each inflation factor, then the final N.
- State exactly one effect metric for the primary endpoint and use it everywhere. If the analysis model yields an odds ratio, report an odds ratio. Converting to a relative risk requires standardization and bootstrapped intervals, which adds machinery and a further chance of inconsistency for no gain when the outcome is rare and OR approximates RR.
- Do not double-count inflation. Loss to follow-up either attenuates the effect estimate or reduces the analysed N; it rarely does both. If the denominator is all randomized participants and unascertained outcomes are counted as non-events, there is **no N inflation for loss to follow-up**, and the attrition assumption belongs in the sensitivity analyses instead.
- If the achieved N exceeds the calculated minimum, say so plainly ("provides more than 80% power") rather than reverse-engineering an inflation factor to make the numbers land.
- Name the statistician who performed the calculation, and give them a role in the application.

---

### F5. Match the model to the cluster structure and the event density

**The failure.** A mixed-effects model with a random intercept per cluster is proposed when there are many clusters, few participants per cluster, and a rare outcome, so most clusters contribute zero events.

**Why it costs so much.** The model will not converge reliably, and the conditional effect it estimates is not the quantity the trial is meant to report. Statistical reviewers identify this immediately from the ratio of clusters to events.

**The rule.** Compute events per cluster before choosing the model. When events per cluster are sparse, prefer a marginal model (generalized estimating equations with robust sandwich standard errors), which estimates a population-averaged effect and is robust to the working correlation structure. Retain the random-effects model as a sensitivity analysis. Report the ICC and the implied design effect explicitly, and state whether the design effect materially changes N. When randomization is at the individual level rather than the cluster level, say so, because the clustering penalty is much smaller and reviewers will otherwise assume the worst.

**Related trap.** Do not describe randomization as stratified by a factor it is not stratified by. Stratification claims are checked against the randomization section, and a mismatch between the two (or between the grant and the response letter) is an F1 failure with statistical consequences.

---

### F6. Every design assumption is adversarially checked for optimism

**The failure.** Loss to follow-up of "under 5%", high adherence, full recruitment from month one, complete data capture. Each is stated without evidence.

**Why it costs so much.** Reviewers treat optimistic assumptions as a proxy for the team's realism about operations. Optimism about attrition specifically is flagged in nearly every round of every trial application.

**The rule.** For each of loss to follow-up, recruitment rate, adherence or fidelity, and completeness of outcome ascertainment: state the assumed value, give the empirical source (your own pilot, a comparable published trial, or site data), and show that the design survives a worse value. Prefer the conservative end of your own pilot's confidence interval.

**Watch for self-contradiction.** Attrition, completion, and linkage-failure rates are often quoted in three different sections from three different denominators, producing numbers that appear to contradict each other (for example, a 98% completion rate in the pilot section and a 38% unlinked rate in the attrition section, supporting an 8% assumption). If several rates coexist legitimately, define each one's denominator in the sentence where it appears.

**Do not overstate the pilot.** If the pilot's confidence intervals cross the null, say that it supports feasibility, the event rate, and the ICC, but not efficacy. Reviewers check pilot confidence intervals and penalize claims built on wide ones.

---

### F7. Feasibility of data access and capacity is evidence, not assertion

**The failure.** The application asserts that outcomes will be captured through a provincial or regional data holding, a cross-institution record system, or partner registries, without evidence that such access has been granted for this study.

**Why it costs so much.** Reviewers frequently have direct experience that the named mechanism is slow, restricted, or legally constrained. An unevidenced access claim on which the primary endpoint depends is treated as a threat to trial completion.

**The rule.** Do not let the primary endpoint depend on any data source you cannot demonstrate access to. Ascertain the primary endpoint locally, within institutions where you have executed agreements, and treat external sources as recoverable additions. For each external source, state the access mechanism, the granularity (aggregate counts versus participant-level), the cost, the agreement status, and include the supporting letter. The same evidentiary standard applies to throughput claims: if the endpoint requires a test completed within a window, give per-site turnaround data showing the window is achievable.

---

### F8. Administrative completeness is scored under Expertise and Resources

**The failure.** Missing institutional support letters, letters only from industry partners or international collaborators, unnamed site leads, or inconsistent names and credentials.

**Why it costs so much.** This sits in a section that otherwise scores well, and it converts a strength into a listed shortcoming for zero scientific reason. It is entirely preventable with lead time.

**The rule.** Every participating site needs a signed letter from that institution, not from an individual collaborator elsewhere. Every site named in the methods must appear in the team section, the site list, the budget, and the letters, with consistent institution names and spellings. Where a letter is not yet signed, state its status and the activation contingency rather than staying silent. Start letter collection at least eight weeks before the deadline, because this is the item most often lost to timing.

---

### F9. Do not let unblinded provider behaviour define the endpoint

**The failure.** In an open-label trial of a decision-support or care-pathway intervention, the primary endpoint is something the unblinded provider directly controls, such as whether a referral or order is placed.

**Why it costs so much.** Providers who know the allocation may change ordering behaviour, so the endpoint measures the awareness of being studied rather than the intervention.

**The rule.** Move the endpoint one step downstream, from the provider's action to an objectively ascertained clinical result, captured from records rather than reported by the provider. Then reduce the residual bias structurally: balance allocation within provider where the design allows, keep outcome ascertainment and analysis blinded, and monitor control-arm behaviour over time for contamination. State the residual risk in the limitations rather than claiming it is eliminated.

---

### F10. The site mix must include the setting where the intervention should matter most

**The failure.** Every site is a high-resource academic centre, while the intervention's rationale is that it helps where expertise or capacity is scarce.

**Why it costs so much.** It creates a direct contradiction between the significance argument and the design, and it limits generalizability to precisely the settings that least need the intervention.

**The rule.** Include sites representing the target implementation setting, name their leads, and pre-specify a resource-level subgroup analysis with an interaction test. Make sure that subgroup actually appears in the subgroup analysis section, not only in the site rationale.

---

### F11. For AI and technology studies, the evidence status of the artefact is itself scored

**The failure.** The model's performance rests on a preprint, a manuscript under review, or unpublished internal data.

**Why it costs so much.** Reviewers flag it every round and cannot verify the numbers that the entire proposal depends on.

**The rule.** Publish the development and validation work before, or alongside, the trial application, and give its status honestly. Beyond publication status, address as a checklist:
- **Comparator framing.** Compare the tool against the full clinical assessment it would displace, including existing biomarkers and clinical judgement, not against a narrow component such as unaided interpretation of the raw signal. Reviewers reframe this comparison themselves if you do not.
- **Model lock and drift.** State that weights are frozen for the trial's duration, and how drift would be detected and handled.
- **Fairness at development, not deployment.** Report established fairness metrics from the validation stage. Deferring fairness to the trial reads as deferring it indefinitely, and conventional sex or gender subgroup analyses are underpowered when the trial is not sized for interaction.
- **Partial verification bias.** If diagnostic accuracy is a secondary aim and only a subset receives the reference standard, the accuracy estimate is biased. Justify a verification substudy in both arms with its own sample size, powered on the lower confidence bound of negative predictive value or sensitivity.
- **Data governance.** State explicitly where the model executes, whether identifiable data leaves the institution, which privacy regimes apply, and what each site must sign. Institutional willingness to permit external hosting is a live reviewer concern. **Check the budget against this claim.** A cloud, hosting, or compute line item sitting under an on-premise claim is a direct contradiction on the exact point the reviewer asked about, and the budget is the more believable document. If both are true, say what each resource holds.
- **Adherence to the recommendation is a trial-critical parameter.** If clinicians ignore the output, the trial is uninformative. Define a concordance threshold, monitor it in real time, and tie it to a pre-specified remediation or stopping rule.

---

### F12. Knowledge translation is judged on mechanisms and named users, not venues

**The failure.** The KT plan lists journals and conferences, while the application names knowledge users, decision-makers, and patient partners on the team.

**The rule.** For each named knowledge user, state what they will do with the result and through what mechanism: the guideline committee and the specific standard it would revise, the health-technology assessment body and the analysis it needs, the decision-support integration and who builds it, the patient-facing materials and who leads them. Publications are the floor, not the plan.

---

When drafting, reviewing, or scoring Section 1 (The Need, 1.1 to 1.5, weight 25/100), read `references/section-1-need.md`: requirements, expectations, templates, and scoring rubrics.

When drafting, reviewing, or scoring Section 2 (Design, 2.1 to 2.19, weight 40/100), read `references/section-2-design.md`: requirements, templates, and scoring rubrics, including the F-linked checks.

When drafting, reviewing, or scoring Section 3 (Management, weight 15/100) or Section 4 (SGBA+, patient engagement, knowledge translation, weight 10/100), read `references/section-3-4-management-cross-cutting.md`.

## SECTION 5: Resubmission Discipline

Applies whenever the application has been reviewed before. Most resubmissions fail for reasons that have nothing to do with the science of the revision.

### 5.1 The response letter is a contract

Reviewers on a resubmission read the response letter first, then check it against the body. Every claim in the letter is a promise that must be verifiable in the resubmitted documents.

**Requirements**

- [ ] Every commitment in the letter points to a specific section number, and that section actually contains the promised content
- [ ] Every parameter quoted in the letter matches the body exactly (see 5.2)
- [ ] No claim describes a design feature that is not in the body (for example, claiming randomization is stratified by a factor that the randomization section does not list)
- [ ] Nothing is described as "retained as a secondary endpoint" unless it appears in the secondary outcomes list
- [ ] Nothing is described as "pre-specified" unless it appears in the analysis or subgroup section
- [ ] Where a criticism is accepted but only partly resolved, say so and state what remains, rather than claiming full resolution

**The consistency-audit table trap.** Including a table that certifies every number as concordant is powerful, and it inverts badly. If a reviewer spot-checks one row and finds the grant does not contain the value the table certifies, the table becomes affirmative evidence of carelessness across the whole application, and it damages more than having no table at all. **Verify every row against the current document text immediately before submission, not against your intent.** A row may only claim a value the reader can find.

**Categorize each response honestly.** Reviewers respond well to a stated non-adoption with reasoning and badly to a silent one. Use three categories: accepted and changed (with section reference), accepted in part (with what remains and why), and not adopted (with the reasoning and any mitigation).

### 5.2 The pre-submission consistency gate

Run this as a mechanical pass after the final content edit and before submission. It is not proofreading, and it is not optional: this is the gate for F1, the highest-impact failure mode.

**Procedure**

1. Write the canonical parameter set (the table in F1) into a single scratch file.
2. For each parameter, search every document in the package for every occurrence and every variant spelling or format (`5,700` / `5700` / `n=5700`; `30-day` / `30 days` / `within one month`).
3. Record each hit with its location and value.
4. Reconcile every hit against the canonical value. Any mismatch is a blocking defect.
5. Verify derived arithmetic actually multiplies out: sites x rate per site per month x months must equal N; phase durations must sum to the stated total; per-arm N must double to total N; site-level provider counts must sum to the total provider count.
6. Repeat for figures and tables by opening each one, including embedded images. Regenerate any figure containing a superseded value.
7. Re-verify the response letter and any audit table against the final text, last.

**Documents in scope:** proposal body, one-page summary, response to reviewers, budget and budget justification, statistical memo, summary of progress, figures, tables, and support letters.

**Search targets that most often drift:** total N, per-arm N, number of sites, number of providers or clusters, interim analysis N and its percentage, outcome window, effect size and its metric, control event rate, loss to follow-up, power, recruitment rate, study duration, phase durations, and risk-tier names.

**Highest-yield checks, in order:**

| Check | Why it is first |
|-------|----------------|
| Figures against body text | Most damaging, most often missed, invisible in text search |
| Summary against body | The specific error that has drawn the harshest published criticism |
| Cluster or provider count | Typically appears in three places and drifts in all three |
| Interim analysis N against its stated percentage of total N | Breaks silently whenever total N changes |
| Recruitment arithmetic | Rarely recomputed after N changes |
| Superseded design elements | Risk tiers, windows, and endpoints removed in one section but surviving in others |
| Budget line items against methods claims | A line item is a factual assertion about how the study will run, and it is read as more truthful than the prose |

**Budget line items are claims about the design.** Read every line item as a reviewer would
and ask what it implies about the methods. A line item that implies infrastructure, data
flows, personnel, or procedures the methods section denies or omits is a contradiction, and
reviewers weight the budget heavily because it is where intentions become concrete. This
matters most when a line item touches a concern a reviewer has already raised: an equipment
or hosting line that contradicts a data-governance claim, a per-site line that implies a
different number of sites, or personnel that imply a different scale of recruitment.

### 5.3 Purging a superseded design element

When a revision removes a design element (a risk tier, an endpoint, an outcome window, a site), the element survives in places that do not mention it by name. This is the single most common source of resubmission inconsistency.

- [ ] Search the removed element's name and every synonym across all documents
- [ ] Check the objectives list, which often retains the old endpoint as a now-duplicated secondary objective
- [ ] Check the secondary outcomes list for the same duplication
- [ ] Check the analysis section, monitoring thresholds, and stopping rules, which reference tiers by name
- [ ] Check the impact and implementation sections, which describe the future clinical pathway using the old categories
- [ ] Check figures and tables
- [ ] Confirm the new primary endpoint does not now appear verbatim as a secondary objective or secondary outcome

**Duplicate-endpoint check.** After changing a primary endpoint, read the primary outcome and the secondary outcomes side by side. If any secondary restates the primary, either delete it or relabel it explicitly (for example, as the former primary retained at a different window).

### 5.4 What reviewers reward and punish across rounds

- **Punished hardest:** a criticism raised in a prior round and not adequately addressed. Reviewers say so explicitly and score accordingly. If you do not adopt a prior recommendation, state why in the response letter rather than leaving it unmentioned.
- **Punished:** contradictions in a document that was just revised, which read as evidence the revision was rushed.
- **Rewarded:** structural responses over incremental ones. Changing the endpoint to remove a bias objection scores better than adding an adjustment to accommodate it.
- **Rewarded:** accurate self-limitation. Stating that the pilot supports feasibility but not efficacy, or that a residual bias is bounded rather than eliminated, builds credibility that carries into the assumptions the reviewer cannot check.
- **Neutral, not positive:** an improved score on one criterion does not protect the others. Committees change between rounds, and a new committee brings new priorities.

### 5.5 Committee fit

The same application scores differently in different committees. Note which committee reviewed prior rounds and what it emphasized: a methods-focused committee will weight the statistical sections most heavily, while a health-services committee will weight implementation, costing, and system impact. When resubmitting to a different committee, re-read the whole application against that committee's priorities rather than only patching the prior reviewers' comments.

---

## Overall Scoring Summary

| Section | Weight | Key Question |
|---------|--------|--------------|
| 0. Summary of Progress | 10/100 | Is this investigator the right person to do this work? |
| 1. The Need | 25/100 | Is this an important, unanswered question? |
| 2. The Proposed Study | 40/100 | Is the methodology rigorous and feasible? |
| 3. Trial Management | 15/100 | Can this team execute this study? |
| 4. General Considerations | 10/100 | Does this study address equity, patient engagement, and impact? |
| **TOTAL** | **100/100** | |

### Score Interpretation

- **90-100:** Fundable as-is. Minor revisions only.
- **75-89:** Competitive. Address reviewer concerns in specific sections.
- **60-74:** Needs significant revision. Major gaps in 1-2 sections.
- **Below 60:** Fundamental redesign needed.

### Blocking defects

The following override the section scores. An application with any of these is not ready to submit regardless of how well the rest scores, because each one is read by reviewers as evidence about trial conduct rather than as a writing problem.

| Blocking defect | Failure mode |
|-----------------|--------------|
| Any parameter contradicts itself across the package, including in figures | F1 |
| The primary endpoint denominator is not the randomized population | F2 |
| The sample size does not reproduce from its stated inputs, or uses a different model than the primary analysis | F4 |
| The primary endpoint depends on a data source whose access is unevidenced | F7 |
| A participating site has no signed institutional letter | F8 |
| The response letter claims something the body does not contain | 5.1 |
