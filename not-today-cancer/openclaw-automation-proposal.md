# Not Today Cancer

## OpenClaw Research and Outreach Support

### Summary

Not Today Cancer (NTC) can use OpenClaw as a human-supervised internal operations assistant to help a very small team do more research, prepare better outreach, and develop more content ideas without taking on the risk of fully autonomous communications.

The recommended MVP is intentionally narrow:

- recurring prospect and science research
- staff review in Notion
- targeted follow-up research on selected items
- outreach draft generation
- content idea generation

Final email, DM, sponsorship outreach, and publishing decisions should remain human-approved.

### What This Solves

NTC appears to have a classic small-nonprofit leverage problem: there are more possible donors, sponsors, partners, volunteers, event participants, and content angles than the current team has time to research manually.

This system is meant to improve:

- prospect discovery throughput
- follow-up research quality
- speed to first outreach draft
- consistency of science and awareness content ideation

### Recommended MVP Workflow

1. OpenClaw runs scheduled broad research jobs.
2. Findings are written into structured Notion databases.
3. Staff review and mark high-potential records.
4. OpenClaw performs deeper targeted research only on approved items.
5. OpenClaw drafts outreach or content ideas from the approved research.
6. A human reviews, edits, and sends or publishes.

### Deliverables

The recommended first release includes:

- a hosted OpenClaw runtime
- a Notion-based review and approval surface
- recurring broad research jobs
- targeted research briefs for approved records
- outreach draft generation
- a lightweight operator runbook

### Hosting Options and Monthly Costs

The same workflow can be hosted at different levels of complexity.

#### Option A - Lean MVP

Best for: proving value with the lowest operating cost

- small VPS or cloud app runtime: `$20-40/month`
- Notion: existing workspace or low incremental cost
- OpenAI API usage: `$50-250/month`, depending on run volume
- monitoring / backups / misc: `$10-25/month`

Estimated monthly total: `~$80-315/month`

#### Option B - Managed Small-Team Setup

Best for: lower maintenance burden and cleaner reliability

- managed app hosting / containers: `$40-120/month`
- managed scheduler / worker support: included or `$10-30/month`
- OpenAI API usage: `$100-400/month`
- logging / alerts / misc services: `$15-40/month`

Estimated monthly total: `~$165-590/month`

#### Option C - Higher-Reliability Ops Setup

Best for: if NTC later expands usage, users, or event volume

- separated app + worker hosting: `$100-250/month`
- database / storage / ops services: `$30-80/month`
- OpenAI API usage: `$200-800/month`
- observability / backup / alerting: `$25-75/month`

Estimated monthly total: `~$355-1,205/month`

The recommended starting point is `Option A` or a simplified version of `Option B`.

### Implementation Phases

#### Phase 0 - Discovery and Workflow Design

- map current workflows
- confirm categories, review rules, and approval boundaries
- define success metrics and event seasonality

#### Phase 1 - Notion Review System

- set up databases, statuses, and views
- create templates for research briefs and outreach drafts

#### Phase 2 - Broad Research MVP

- implement recurring research jobs
- normalize findings into Notion
- add basic scoring and deduplication

#### Phase 3 - Targeted Research and Drafting

- generate deeper briefs for approved records
- generate outreach drafts and content ideas

#### Phase 4 - Hardening and Operations

- logging, alerts, credentials, backups, and runbooks

### Recommendation

The strongest recommendation is to treat this as a human-supervised ops pipeline, not a fully autonomous agent.

Automate:

- broad research
- targeted research
- draft generation
- workflow routing

Do not automate in the MVP:

- final outbound sending
- unsupervised donor or sponsor communication
- autonomous social posting

That posture keeps the system practical, safer for brand and relationship management, and easier for a two-person part-time team to trust.

### Next Step

If this direction is approved, the next document to use is the architecture and implementation design, which goes deeper on runtime shape, hosting tradeoffs, phases, risks, and operating model.
