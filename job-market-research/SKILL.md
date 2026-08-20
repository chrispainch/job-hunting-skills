---
name: job-market-research
description: Research the job market and produce a ranked, verified shortlist of opportunities tailored to a user's priorities. Use when the user wants to find job postings, create or update a job-search brief, search target companies or ATS boards, run asynchronous/deep job research, monitor for roles, or identify roles to hand off for a tailored resume. Do not use for tailoring materials to an already-selected posting; use custom-resume instead.
---

# Job Market Research

Find actionable job opportunities from a confirmed, user-owned search brief. Optimize deep research for progressive filtering: collect broadly and cheaply, verify selectively, and perform detailed fit analysis only on finalists.

## First Read

Before creating or updating a brief, read:

- `references/search-profile.template.json`
- `references/artifact-layout.md`

Before creating a search plan or opportunity record, also read:

- `references/search-plan.template.json`
- `references/opportunity.template.json`

Use `data/career-source.json`, when it exists, to propose positioning hypotheses only. The user's stated priorities always take precedence.

## Core Rules

- Store durable research data under `job-research/`; do not create an application workspace for an unselected lead.
- Treat `job-research/search-profile.json` as the durable source of truth for search priorities.
- Treat a request-specific adjustment as a session override unless the user explicitly approves changing the durable brief.
- Guide the user through brief creation in short, high-signal sections; do not present an empty form or a long questionnaire.
- Do not silently relax `required` constraints. Explain any exception as a tradeoff.
- Prefer a company's careers page or direct ATS page as the canonical posting source. Preserve discovery URLs as provenance.
- Never represent a posting as live without verification. Record `last_verified` and use `uncertain` when status cannot be confirmed.
- Deduplicate before detailed analysis; link related or reposted listings to one canonical opportunity.
- Do inexpensive collection and filtering across the broad candidate pool. Reserve detailed requirement extraction and career-fit reasoning for verified finalists.
- Preserve research provenance, exclusions, and uncertainty so later runs do not repeat noise or imply exhaustive market coverage.
- Do not apply, contact employers, or update application progress as part of this skill.

## Workflow

### 1. Resolve the Search Brief

1. Look for `job-research/search-profile.json`.
2. If it is absent, guide the user through creation in this order:
   - non-negotiables: work authorization, work model/location, language, contract type, compensation, exclusions
   - target direction: target and adjacent titles, seniority, desired scope, pivot intent
   - employer fit: sectors, mission, company profile, target and avoid companies
   - search approach: urgency, selectivity, networking appetite, sources
   - tradeoffs and positioning: what may bend, and career-strength hypotheses the user confirms or corrects
3. Summarize each section plainly, then show the full proposed brief for approval before writing it.
4. If the profile exists, compare the request to it:
   - proceed after a brief freshness confirmation when it still applies
   - record a narrow or temporary change as a session override
   - propose a durable update for any material conflict and save only after approval

Mark each priority as `required`, `high`, `medium`, or `low`. Distinguish hard constraints from preferences and from flexible tradeoffs.

### 2. Derive and Review the Search Plan

Create a run-specific plan under `job-research/runs/<run-id>/` using the search-profile version and any approved overrides. The plan must state:

- hard filters and explicit exceptions policy
- chosen strategy layers and their relative priority
- source routing, query families, and target-company list
- coverage, cost limits, and stop conditions
- evaluation dimensions and ranking policy

Adapt strategy layers to the brief. Examples:

- urgency: expand title/capability and recruiter channels; use frequent ATS checks
- a narrow ideal-employer list: prioritize target-company and competitor expansion
- a pivot: prioritize capability-first and reverse-fit search; include adjacent titles
- remote-only or compensation limits: verify those fields early and discard unknowns according to the user's policy
- a distinctive background: prioritize reverse-fit, peer-company, and posting-similarity expansion

For `async_deep_research`, ask only for the coverage or budget needed if it is not already specified. Save the plan before launching broad research; it is an operational artifact, not a replacement for the user’s brief.

### 3. Launch and Execute the Research Run

Create `run.json`, `research-log.md`, and a candidate collection file. Record the profile version, plan, start time, source/query batches, and run state.

Run progressive stages:

1. **Discover cheaply.** Collect candidate URLs and minimal metadata from the selected query/source matrix.
2. **Normalize and deduplicate.** Normalize company, title, location, and URL; prefer direct ATS URLs; retain discovery provenance.
3. **Hard-filter.** Exclude stale, closed, duplicate, or plainly incompatible roles. Keep concise exclusion reasons.
4. **Verify selectively.** Open the canonical source for viable candidates and confirm status, location/work model, eligibility, and key facts. Save a normalized posting snapshot for finalists.
5. **Analyze finalists deeply.** Extract requirements, compare them with the brief and relevant career evidence, and state strengths, risks, unknowns, and tradeoffs.
6. **Rank and persist.** Classify candidates as `high_fit_verified`, `viable_verified`, `watchlist`, or `excluded`.

For a long-running request, report that the run has started and return only once the planned run has reached its stop condition or a genuine external blocker occurs. Do not claim full-market coverage; report sources and time windows actually covered.

### 4. Deliver the Research Result

Write and present:

- `shortlist.md`: ranked decision-ready summary
- `shortlist.json`: structured results
- one `opportunities/<company-role-slug>/opportunity.json` and `job-posting.md` for each verified finalist
- `research-log.md` and an exclusions record for auditability

For each shortlist entry include canonical apply URL, verification time/status, why it fits the user's highest priorities, material risks or unknowns, and the strategy/source that found it. Keep watchlist items separate from actionable roles.

### 5. Hand Off a Selected Opportunity

When the user chooses a verified opportunity, hand it to `custom-resume` by providing its opportunity directory or `opportunity.json`.

`custom-resume` must create the application workspace and:

1. carry forward the canonical posting URL, company, role, location, and discovery provenance into `application.json`
2. copy the verified `job-posting.md` into the application workspace
3. store `research_opportunity_id`, `research_run_id`, and `last_verified` in application metadata or notes
4. create `requirements.json` and tailor materials from the canonical career source

The research record remains the source of truth for discovery and verification. The application workspace is the source of truth for application-specific artifacts and later pipeline tracking.

## Fit and Ranking Rules

- Reject failures of `required` constraints unless the user explicitly asks to see exceptions.
- Rank verified roles by satisfaction of `high` priorities, credible career-evidence alignment, and quality of source/recency.
- Do not fabricate salary, work authorization, remote policy, or role scope. Mark unavailable information as unknown.
- Explain a score in plain language; never let a numeric score conceal a material conflict.
- Surface roles with unusual upside but a conflict in a separate exception/watchlist category.

## Stopping Condition

This skill is done when:

- a user-approved search brief exists or has been confirmed current
- the run plan and coverage boundary are saved
- the requested research run has reached its stated stop condition
- verified opportunities, shortlist, and research provenance have been persisted
- the user can select a role for handoff without repeating discovery work

## Handoff

Recommend `custom-resume` when the user selects a verified role and wants tailored materials.

Recommend `job-pipeline-tracking` only after an application workspace exists and the user reports a submission or hiring-process update.
