# Research Artifact Layout

Use `job-research/` for market-research artifacts and keep it separate from `job-applications/`.

```text
job-research/
  search-profile.json
  briefs/
    search-brief.md
  runs/
    <run-id>/
      run.json
      search-plan.json
      research-log.md
      discovery-results.jsonl
      excluded.jsonl
      shortlist.json
      shortlist.md
  opportunities/
    <company-role-slug>/
      opportunity.json
      job-posting.md
```

## Artifact Responsibilities

- `search-profile.json`: durable, user-confirmed priorities.
- `search-brief.md`: readable rendering of the current durable brief.
- `run.json`: frozen run inputs, state, timestamps, and the brief version used.
- `search-plan.json`: operational strategy, query/source matrix, coverage, and cost limits for one run.
- `discovery-results.jsonl`: lightweight candidates found before detailed verification.
- `excluded.jsonl`: deduplicated or rejected candidates with a concise reason.
- `shortlist.*`: final ranked output for one run.
- `opportunity.json`: durable record for one verified finalist, including source provenance and fit assessment.
- `job-posting.md`: normalized local snapshot of the canonical posting at verification time.

Use ISO 8601 dates and stable readable slugs. Preserve source URLs and verification times. An `opportunity` is not an `application`; create an application workspace only when the user selects it.
