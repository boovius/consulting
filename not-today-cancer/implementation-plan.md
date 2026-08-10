# Not Today Cancer - Implementation Plan

## Goal

Turn the proposal into a low-risk, human-supervised automation system that improves research throughput and outreach preparation without creating an operational burden for a two-person part-time team.

## Hosting Snapshot

The implementation plan assumes one of these hosting tiers:

- `Lean MVP`: `~$80-315/month`
- `Managed small-team setup`: `~$165-590/month`
- `Higher-reliability setup`: `~$355-1,205/month`

These ranges include approximate hosting, ops tooling, and model usage bands. The detailed rationale lives in [architecture-and-implementation.md](/home/boovius/software-development/consulting/not-today-cancer/architecture-and-implementation.md).

## Phased Delivery

### Phase 0 - Discovery and Workflow Mapping

Duration:

- `1-2 weeks`

Outputs:

- stakeholder interviews with Stacey and Jenn
- current-state workflow map
- event calendar and seasonality map
- outreach channel inventory
- source-of-truth decisions for contacts and history
- approved success metrics

Questions to answer:

- what data already exists and where
- what counts as a good lead
- what categories matter most
- what volume of review is sustainable weekly
- what approval rules are non-negotiable

### Phase 1 - Data Model and Review Surface

Duration:

- `1 week`

Outputs:

- Notion databases created
- views and filters for triage
- statuses and scoring fields defined
- template pages for research briefs and outreach drafts

Success condition:

- a human can review, sort, and approve work without touching code

### Phase 2 - Broad Research MVP

Duration:

- `2-3 weeks`

Scope:

- donor / sponsor discovery
- event-season participant / volunteer / exhibitor discovery
- science update discovery

Outputs:

- recurring scheduled runs
- normalized records written into Notion
- source links and confidence scoring
- deduplication rules

Success condition:

- NTC receives useful, reviewable research leads on a predictable cadence

### Phase 3 - Targeted Research and Draft Generation

Duration:

- `2 weeks`

Scope:

- targeted research briefs for staff-selected records
- first-touch outreach draft generation
- follow-up draft generation
- optional science-content idea generation

Success condition:

- staff can turn a chosen lead into a contextual draft much faster than manually

### Phase 4 - Hardening and Operations

Duration:

- `1-2 weeks`

Scope:

- logs
- failure alerts
- credential cleanup
- runbooks
- backup process
- lightweight admin controls

Success condition:

- the system is understandable, supportable, and safe to use routinely

## Suggested Technical Shape

## Runtime

Recommended:

- one orchestrator process
- one scheduled worker process
- one shared configuration layer

Optional later:

- separate worker roles for research and drafting

## Integrations

Required:

- Notion API
- OpenAI API
- web retrieval tooling

Optional later:

- CRM integration
- Google Sheets import/export
- Gmail draft creation
- social scheduling / CRM tools

## Environment and Secrets

Use environment variables for:

- `OPENAI_API_KEY`
- `NOTION_API_KEY`
- any scheduler or runtime secrets
- future email / CRM credentials

Do not store secrets in Notion or inside plain proposal docs.

## MVP Deliverables

By the end of MVP, NTC should have:

1. a working hosted OpenClaw automation runtime
2. a Notion workspace with research and draft pipelines
3. scheduled broad research jobs
4. targeted research on approved records
5. outreach draft generation with human sign-off
6. a basic operator runbook

## Metrics

Track at least:

- number of leads surfaced per week
- percentage of leads marked promising
- time from lead surfaced to reviewed
- time from approved lead to draft ready
- percentage of drafts materially edited by humans
- number of science/content ideas used

These metrics will show whether the system is producing real leverage or just more inbox.

## Recommended Order of Operations

1. finalize the schema and statuses
2. build one broad research flow end-to-end
3. add human review
4. add targeted research
5. add outreach drafting
6. only then consider CRM or sending automation

## What Not to Build First

Avoid these in the first version:

- autonomous sending
- multi-platform social posting automation
- heavy custom frontend work
- complex donor scoring models
- deep CRM syncing unless the existing system is already clean

The first win is operational clarity, not maximum sophistication.
