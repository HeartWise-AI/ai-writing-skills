# cihr-project-grant-audit: provenance, rationale, original frontmatter, validation

## Provenance

- Canonical name: `cihr-project-grant-audit`
- Category: Grants and Investigator Materials
- Status at import: Working
- Primary source: `HeartWise-AI/ai-writing-skills` → `cihr-project-grant-audit/SKILL.md` (main @ `cc9e8af`)
- SHA-256: `cda3eff4d0da3797879ad630b642c100dc8bdedb81fbb30772c4121e717b0b64`
- Imported: 2026-09-04
- Body fidelity: Complete source body preserved. The source H1 was omitted because the page title already provides it; heading levels were adjusted to nest under Instructions.

## Why HeartWise needs this

The audit used on registry, cohort, prediction-model, biobank and AI/technology applications, where the structure is aim-based rather than the CIHR RCT heading skeleton. Part H turns a resubmission into a verifiable closure exercise: a persuasive response letter is never sufficient evidence that a reviewer concern was actually addressed in the application.

## Original frontmatter

```yaml
name: cihr-project-grant-audit
description: Audit non-RCT CIHR Project Grant applications and resubmissions for aim-method traceability, reviewer-response closure, cross-document consistency, feasibility, statistics, and terminology. Use when auditing, reviewing, responding to reviewers, or QCing a non-RCT CIHR grant.
```

## Referenced companion files at source

- `references/cihr-non-rct-sections.md` — expected content areas for a non-RCT CIHR Project Grant

## Validation performed

- Frontmatter parsed; `name` and `description` present and within length limits.
- Referenced companion file resolves in the repository.
- Body reproduced from `main` at commit `cc9e8af`, which includes the Part H resubmission-closure workflow added in PR #3.
- Page content imported in two passes because of length; both passes verified present.

## Merge with cihr-protocol-audit (2026-11-28)

- The former `cihr-protocol-audit` skill (RCT protocols) was merged into this skill so there is one CIHR audit skill. Its original copy is in this repository's git history before the merge commit.
- RCT-specific content moved verbatim into `references/rct-parts-a-d.md`, `references/rct-parts-f-g-additions.md`, and `references/rct-headings.md` (formerly `references/cihr-rct-headings.md`). Its scripts moved to `scripts/run_audit.py` and `scripts/docx_tracked_changes.py`.
- Content shared by both skills (Parts E, F core checks, reviewer-response closure, OOXML fix recipe, shared Quick Reference rows) is kept once, in this skill's existing text. The pull request that made the merge lists every dropped line with its reason.
- Original cihr-protocol-audit frontmatter:

```yaml
name: cihr-protocol-audit
description: Audit CIHR Project Grant RCT protocols and resubmissions for estimand, endpoint, analysis, reviewer-response closure, section compliance, feasibility, budget alignment, and terminology. Use when auditing, reviewing, responding to reviewers, or QCing a CIHR trial.
```
