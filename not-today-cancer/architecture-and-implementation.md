# Not Today Cancer - OpenClaw Architecture and Implementation Design

## Purpose

This document translates the proposal into a concrete technical and operational design for a small nonprofit team. The aim is not to build an impressive autonomous system. The aim is to create a supportable research and drafting pipeline that reliably increases leverage while preserving human control over relationships and outbound communication.

## Design Principles

### 1. Human-supervised by default

Broad research can be automated aggressively. Outbound communications should not be auto-sent in the MVP.

### 2. Small-team operability

Every part of the system should be understandable and recoverable by a tiny team or a technical consultant supporting them.

### 3. Workflow state over hidden magic

The important workflow state should live in a visible system such as Notion, with explicit statuses and review queues.

### 4. Phase for value, not theoretical completeness

The first release should solve one real operational bottleneck end to end instead of attempting donor CRM replacement, social automation, and advanced scoring all at once.

### 5. Cost discipline

The architecture should work at low monthly cost, with a clear path to moderate reliability improvements if the system proves useful.

## Scope

### In scope for MVP

- recurring broad research
- targeted follow-up research on selected records
- outreach draft generation
- content ideation from science and awareness research
- Notion-based triage and approval workflow
- lightweight scheduling, logging, and alerts

### Out of scope for MVP

- autonomous sending
- complex CRM synchronization
- custom dashboard frontend
- advanced donor scoring models
- multi-channel marketing automation

## Primary Workstreams

### 1. Broad research

Recurring discovery work that surfaces:

- donor prospects
- sponsors and exhibitors
- volunteers and participants
- local partners and amplifiers
- pediatric cancer science updates

### 2. Targeted research

Deeper investigation performed only after staff selects a promising item.

### 3. Outreach drafting

Contextual draft generation for:

- donor outreach
- sponsor outreach
- volunteer recruitment
- event participation asks
- follow-ups

### 4. Content ideation

Turning surfaced science, stories, and campaign moments into usable content prompts.

## System Architecture

## Layer 1 - Scheduler Layer

Responsibilities:

- trigger recurring research jobs
- increase frequency during event season
- run retries for failed jobs
- trigger reminder / stale-item checks later if needed

Implementation options:

- cron on a VPS
- managed scheduler attached to the app host
- GitHub Actions for simple low-frequency jobs, though not ideal as the long-term runtime

Recommendation:

Use a simple scheduler inside the hosted runtime or a managed cron-style scheduler. Keep this layer boring.

## Layer 2 - Orchestration Layer

Responsibilities:

- start the correct OpenClaw task
- pass structured prompts and run context
- route outputs into the correct Notion database
- trigger downstream work when a human changes status

This layer is the traffic controller. It should know:

- which jobs run on a schedule
- which jobs are human-triggered
- how state transitions work
- which outputs are allowed to create drafts

## Layer 3 - Agent Execution Layer

Recommended role separation:

### Broad Research Agent

- gather candidate prospects, organizations, and science updates
- normalize sources and summaries
- assign preliminary category and confidence

### Targeted Research Agent

- create a deeper brief for a selected prospect or topic
- explain why the item matters
- identify risks, unknowns, and suggested angles

### Outreach Drafting Agent

- convert an approved brief into draft copy by channel
- include a concrete ask and personalization notes

### Content Ideation Agent

- turn science updates or campaign themes into content concepts
- propose formats, hooks, and calls to action

### Orchestrator Agent

- maintain run state
- handle routing and record updates
- detect retries and stale work

## Layer 4 - Persistence and Review Layer

Recommended primary system:

- Notion for workflow state, triage, and review

Recommended databases:

- `Prospects`
- `Research Tasks`
- `Outreach Drafts`
- `Content Ideas`
- `Events`
- `Science Updates`

Why Notion works well here:

- easy for non-technical operators
- flexible views and filters
- good enough as workflow state for MVP
- low implementation overhead compared with building a custom admin app

Limitations to be aware of:

- not ideal for heavy relational complexity
- not ideal for high-volume background operations
- can become messy if statuses and templates are not tightly defined

## Layer 5 - Delivery Layer

MVP delivery posture:

- human edits and sends email
- human approves and publishes posts
- OpenClaw generates drafts, not direct sends

Possible later additions:

- Gmail draft creation
- CRM sync
- social scheduling tool integration

These should be added only after the review and research pipeline is working consistently.

## End-to-End Workflow

### Flow A - Broad research

1. Scheduler triggers a broad research run.
2. Broad Research Agent gathers candidates from defined categories.
3. Findings are normalized and deduplicated.
4. Results are stored in Notion with category, rationale, source links, and confidence.
5. Staff reviews items in a triage view.

### Flow B - Targeted research

1. Staff marks a record as `Needs Research`.
2. Orchestrator detects the status change.
3. Targeted Research Agent creates a deeper brief.
4. Brief is attached to the record or a related task entry.
5. Staff marks the item as `Ready for Draft` if appropriate.

### Flow C - Draft generation

1. Staff marks a record as `Ready for Draft`.
2. Outreach Drafting Agent generates draft copy.
3. Draft is saved to Notion with channel and purpose.
4. Staff reviews, edits, approves, and sends manually.

### Flow D - Content ideation

1. Science or campaign records are marked for content work.
2. Content Ideation Agent produces hooks, facts, and format suggestions.
3. Ideas are saved to a Notion queue for development.

## Implementation Phases

## Phase 0 - Discovery and Workflow Mapping

Suggested duration: `1-2 weeks`

Objectives:

- map current workflows
- identify high-value use cases
- decide what "good lead" means
- document approval boundaries
- confirm event seasonality and staffing realities

Outputs:

- workflow map
- source inventory
- approval rules
- operating assumptions
- success metrics

Questions to resolve:

- what systems already contain contact history
- what existing sponsor or donor tracking must be preserved
- what review volume is realistic each week
- which event-related workflows matter most first

## Phase 1 - Data Model and Notion Review Surface

Suggested duration: `1 week`

Objectives:

- define statuses and required properties
- create review queues and templates
- remove ambiguity from handoff states

Outputs:

- Notion databases
- saved views
- page templates for research briefs and drafts
- explicit status transition rules

Exit condition:

A non-technical user can open Notion and understand what is new, what needs review, and what is approved for next steps.

## Phase 2 - Broad Research MVP

Suggested duration: `2-3 weeks`

Objectives:

- run recurring research jobs
- populate Notion with normalized records
- add lightweight scoring and deduplication

Recommended first categories:

- sponsor prospects
- donor prospects
- science updates

Optional event-season categories for the same phase if bandwidth allows:

- volunteers
- exhibitors
- local community partners

Exit condition:

NTC receives a predictable stream of reviewable records without manual spreadsheet assembly.

## Phase 3 - Targeted Research and Draft Generation

Suggested duration: `2 weeks`

Objectives:

- generate deeper briefs for approved records
- create first-touch drafts and follow-up drafts
- optionally add content ideation off the same research

Exit condition:

Staff can go from surfaced lead to a strong first draft much faster than before, with clear sources behind the copy.

## Phase 4 - Hardening and Operations

Suggested duration: `1-2 weeks`

Objectives:

- add logging
- add failure alerts
- clean credential handling
- create a runbook
- add backup and recovery basics

Exit condition:

The system is stable enough to use routinely without feeling mysterious or fragile.

## Phase 5 - Optional Expansion

Future-only options:

- CRM integration
- Gmail draft creation
- social tool integration
- better scoring heuristics
- campaign-specific dashboards

This phase should happen only after the MVP proves it is regularly saving staff time.

## Hosting Options

## Option A - Lean VPS MVP

Shape:

- one small VPS
- app runtime, scheduler, and worker on the same box
- Notion as workflow store
- environment variables for secrets

Good for:

- lowest ongoing cost
- quick MVP
- consultant-managed setup

Tradeoffs:

- less isolation between components
- more hands-on ops responsibility
- less graceful scaling

Typical monthly cost:

- VPS: `$20-40`
- backups / storage / misc: `$5-15`
- monitoring / alerting: `$5-10`
- OpenAI API: `$50-250`

Estimated total: `~$80-315/month`

## Option B - Managed Small-Team Runtime

Shape:

- managed app host or container platform
- separate scheduled jobs or worker process
- external logging / alerts
- Notion remains the review surface

Good for:

- lower maintenance burden
- cleaner deploys
- better restart behavior and visibility

Tradeoffs:

- moderately higher monthly cost
- more hosted-service sprawl

Typical monthly cost:

- app hosting: `$40-120`
- scheduler / worker uplift: `$10-30`
- logging / alerts: `$15-40`
- OpenAI API: `$100-400`

Estimated total: `~$165-590/month`

## Option C - Higher-Reliability Split Runtime

Shape:

- separate app and worker services
- light database or queue if needed later
- better observability and backup coverage

Good for:

- higher event-season load
- stronger operational separation
- easier path to future integrations

Tradeoffs:

- overkill for first proof of value
- highest maintenance and cost profile

Typical monthly cost:

- app + worker hosting: `$100-250`
- storage / queue / supporting infra: `$30-80`
- observability / alerts / backups: `$25-75`
- OpenAI API: `$200-800`

Estimated total: `~$355-1,205/month`

## Hosting Recommendation

Start with `Option A` if the goal is rapid validation at minimum cost and there is technical support available to maintain it.

Start with `Option B` if the team wants a slightly cleaner operational posture from day one and can tolerate the higher monthly spend.

Do not start with `Option C` unless the MVP is already proven and the system is becoming mission-critical.

## Cost Drivers

The largest variable cost will likely be model usage, not basic hosting.

Monthly cost will move based on:

- how many broad research runs happen each week
- how much deep research is triggered
- how verbose outputs are
- whether high-cost models are used for every step
- whether science / web research requires heavier browsing volume

Useful control levers:

- use cheaper models for broad filtering
- reserve stronger models for targeted research and final draft quality
- cap run volume during non-event months
- trim prompt and output length aggressively where possible

## Security and Access Model

Minimum security posture:

- secrets stored in environment variables or a host secret manager
- no secrets in Notion
- least-privilege access to Notion integrations
- explicit approval boundary before outbound actions
- basic audit trail of what generated each draft

Recommended operational safeguards:

- log every scheduled run
- log every status-triggered downstream action
- preserve source links for factual claims
- add failure notifications to a human-owned inbox or chat

## Risks and Mitigations

### Risk 1 - noisy or low-value research output

Mitigation:

- narrow categories early
- require source links and rationale
- tune prompts against actual NTC definitions of quality

### Risk 2 - staff review burden goes up instead of down

Mitigation:

- keep output volume small at first
- use stronger triage statuses
- prioritize quality over quantity

### Risk 3 - hallucinated claims in donor or science context

Mitigation:

- attach source links
- separate surfaced facts from generated wording
- require human review before outbound use

### Risk 4 - ops fragility

Mitigation:

- keep runtime simple
- add basic logs, alerts, and runbooks before expanding scope

### Risk 5 - premature automation of relationship-sensitive work

Mitigation:

- keep sending manual in MVP
- treat drafts as proposed language, not decisions

## Recommended MVP Success Metrics

- leads surfaced per week
- percent of leads marked promising
- median time from surfaced to reviewed
- median time from approved lead to draft ready
- percent of drafts requiring major human rewrite
- percent of content ideas actually used

## Recommended Next Build Order

1. finalize Notion schema and statuses
2. implement one broad research flow end to end
3. validate review quality with staff
4. add targeted research
5. add outreach draft generation
6. add operations hardening
7. consider downstream integrations only after the above works

## Final Recommendation

Build this as a human-supervised research and drafting pipeline with Notion as the visible operations layer and a low-cost hosted OpenClaw runtime behind it.

Start small, instrument it, and resist the urge to automate sending until the team trusts the research quality, the draft quality, and the day-to-day operating model.
