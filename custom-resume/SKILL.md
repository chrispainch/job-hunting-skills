---
name: custom-resume
description: >-
  Use when the user wants a tailored resume for a specific job posting. Trigger
  for prompts like "create a resume for this job posting: {url}" or requests to
  save a job posting, interpret its requirements, select relevant evidence from
  `data/career-source.json`, and generate a job-specific resume inside an
  application workspace.
metadata:
  short-description: Create tailored resumes for job postings
---

# Custom Resume

Use this skill when the user wants a tailored resume for one specific job posting.

## When To Use

Use this skill when the user asks to:
- create a resume for a job posting URL
- create a resume from a verified `job-market-research` opportunity record or directory
- tailor a resume to a saved application workspace
- capture a job posting locally and generate a derived resume draft
- reinterpret requirements for one application and regenerate the resume
- produce another version of a tailored resume for the same role

Do not use this skill to update the canonical career source file. That belongs to `career-source-intake` and `career-source-interview`.

## First Read

Before acting, read:
- `references/workspace-structure.md`
- `references/application.template.json`
- `references/requirements.template.json`
- `references/resume.template.md`
- `references/resume.template.html`

## Core Rules

- Default canonical career source path: `data/career-source.json`
- Job-specific artifacts live under `job-applications/<year>/<company-role-slug>/`
- The default user input is a job-posting URL
- Preserve the original source URL in `application.json`
- When a verified research opportunity is supplied, preserve its opportunity ID, run ID, source provenance, and verification date in `application.json`
- Persist one clean local copy of the posting as `job-posting.md`
- Requirement interpretation is derived application data, not canonical career data
- Tailored resume outputs are derived artifacts and may be regenerated
- Do not mutate `data/career-source.json` as part of resume generation
- Review requirement interpretation before finalizing the resume when the capture is ambiguous or the posting is noisy
- Always write the tailored resume as both markdown and sibling HTML
- Treat markdown as the editable source of truth and HTML as a derived render
- Do not invent missing qualifications
- If an important requirement is unsupported by the career source, keep it out of the resume and surface that gap clearly
- Optimize for credible evidence selection first, keyword coverage second

## Workflow

1. Identify the target posting.
- Prefer a pasted URL.
- Accept a verified `job-market-research` opportunity directory or `opportunity.json` as a first-class input.
- If the user does not provide either, accept a saved application workspace or pasted posting text.

2. Load the canonical career source.
- Use `data/career-source.json` by default.
- If the file is missing, stop and tell the user the career source file is required.

3. Create or select the application workspace.
- Use the workspace layout in `references/workspace-structure.md`.
- Save or update:
  - `application.json`
  - `job-posting.md`
  - `requirements.json`
- When the input is a verified research opportunity, seed `application.json` from its company, role, location, canonical apply URL, discovery URLs, and `last_verified`; copy its normalized `job-posting.md` into the workspace.

4. Capture the job posting.
- If a URL is provided, fetch the job posting page content and preserve the source URL.
- Save a normalized local copy in `job-posting.md`.
- If a verified research opportunity is provided, use its saved posting snapshot rather than recapturing it, unless the user asks to reverify or the snapshot is stale.
- If capture is incomplete, flag that clearly before generating the resume.

5. Interpret requirements.
- Extract and derive:
  - role title
  - must-haves
  - preferred signals
  - responsibilities
  - tools and technologies
  - soft skills
  - domain and industry language
  - emphasis areas and risks
- Save that derived interpretation in `requirements.json`.
- Keep this interpretation editable and regenerable.

6. Select evidence from the career source.
- Pull the strongest relevant organizations, roles, and events from `data/career-source.json`.
- Compare each important requirement against the career source:
  - if direct evidence exists, prioritize and emphasize it
  - if adjacent but truthful evidence exists, use it carefully
  - if evidence is weak, strengthen phrasing with real impact and context
  - if evidence is missing, do not invent it
- Favor evidence that is credible, role-relevant, and specific.
- Avoid keyword stuffing or claims not anchored in the career source.

7. Generate the tailored resume.
- Start from `references/resume.template.md`.
- Render the sibling HTML file from `references/resume.template.html`.
- Reorder experience so the most relevant evidence appears first.
- Write a tailored summary aligned to the target role.
- Rewrite bullets to match the posting's language and priorities without copying verbatim.
- Strengthen achievements with measurable impact when available.
- Keep both outputs ATS-friendly: no tables, icons, or decorative structure.
- Write the resume as a derived markdown artifact in the application workspace.
- Write a sibling derived HTML artifact beside the markdown file using the same basename.
- Default to `tailored-resume.v1.md` for the first draft.
- Use later explicit version numbers for meaningful revisions.

8. Review and save.
- Show the user:
  - the key requirement interpretation
  - the main evidence selected from the career source
  - any important unsupported requirements
  - the generated markdown and HTML draft paths
- If revising, either overwrite the current draft intentionally or create a new numbered version.
- If the user wants to mark the final version, save `submitted-resume.md`.

## Resume Writing Rules

- Stay anchored to real evidence in `data/career-source.json`
- Prefer relevance over completeness
- Omit strong but irrelevant experience rather than diluting the story
- Align language to the job posting without parroting it mechanically
- Compress evidence into a coherent narrative instead of dumping every matching keyword
- When unsure between two directions, bias toward credibility and specificity
- Use ATS-friendly plain structure
- Keep the HTML render simple, printable, and structurally faithful to the markdown source
- Prefer explicit accomplishments over generic responsibility statements
- Reorder and rewrite existing evidence before inventing new résumé sections

## Reader Attention and Progressive Disclosure

Design the résumé so each section earns the reader's next moment of attention. Assume attention declines quickly after the opening scan; add proof or a distinct dimension at each step instead of restating the same claim.

- Use the header and summary to establish one clear role-fit thesis.
- Use core skills to name the mechanisms behind that thesis, not to repeat it.
- Make the most relevant role the complete proof: show the relevant problem, the product or system change, and credible impact.
- Use later roles to add distinct evidence or a different context; do not make each role repeat the primary-role story.
- Use Additional Experience as supporting evidence, not the candidate's core identity, unless the posting makes it central.

Order bullets within a role deliberately:

1. Start with why the role is relevant to this posting.
2. Show what was designed, changed, or delivered.
3. Close with outcome, scale, or a distinct capability when supported.

Use only as many bullets as the evidence needs—usually 2–4 for a primary role and 1–3 for supporting roles. Merge tightly coupled workflow, implementation, and impact details. Remove any bullet that merely repeats a claim already established higher in the résumé.

## File Rules

- `application.json` stores structured metadata about the target role and application
- `job-posting.md` stores the local working copy of the posting
- `requirements.json` stores derived interpretation
- `<name>_cv_<company>_<job>.vN.md` stores generated editable drafts
- `<name>_cv_<company>_<job>.vN.html` stores generated rendered drafts beside the markdown source

## Stopping Condition

This skill is done when:
- the application workspace has the required captured posting artifacts
- `requirements.json` has been created or updated
- tailored markdown and HTML resume drafts have been saved in the workspace
- the user has enough output to review, revise, or submit

## Handoff

Recommend `career-source-interview` when:
- the best evidence for the target role is too thin in `data/career-source.json`
- the generated resume reveals missing metrics, stakeholders, or project detail that should be added to the source of truth

Recommend `job-pipeline-tracking` when:
- the user wants `application.json` updated to reflect application or interview progress
