# Not Today Cancer - Notion Data Model

## Principle

Notion should hold workflow state and review context. It should not be the place where hidden logic lives.

The schema should be explicit, easy to filter, and friendly to a small operations team.

## 1. Prospects

Use for:

- donors
- sponsors
- community partners
- volunteers
- participants
- exhibitors

Suggested properties:

- `Name`
- `Organization`
- `Category`
- `Subcategory`
- `Geography`
- `Event`
- `Status`
- `Priority`
- `Score`
- `Source URL`
- `Source Type`
- `Contact Name`
- `Contact Role`
- `Contact Email`
- `Contact Social`
- `Rationale`
- `Why NTC fit`
- `Confidence`
- `Assigned To`
- `Needs Targeted Research`
- `Needs Outreach Draft`
- `Last Reviewed`
- `Last Updated At`

Suggested statuses:

- `New`
- `Triaged`
- `Promising`
- `Needs Research`
- `Ready for Draft`
- `Outreached`
- `Deferred`
- `Rejected`

## 2. Research Tasks

Use for:

- broad scans
- targeted investigations
- re-check tasks
- event campaign research runs

Suggested properties:

- `Task Name`
- `Task Type`
- `Related Prospect`
- `Related Event`
- `Owner`
- `Status`
- `Prompt / Brief`
- `Output Summary`
- `Source Links`
- `Confidence`
- `Created At`
- `Completed At`

## 3. Outreach Drafts

Use for:

- emails
- follow-ups
- sponsor asks
- volunteer recruitment copy
- DMs

Suggested properties:

- `Title`
- `Related Prospect`
- `Channel`
- `Purpose`
- `Draft Status`
- `Draft Copy`
- `Ask`
- `Personalization Notes`
- `Reviewer`
- `Approved`
- `Approved At`
- `Sent By Human`
- `Sent At`

Suggested draft statuses:

- `Drafted`
- `Needs Review`
- `Approved`
- `Sent`
- `Archived`

## 4. Content Ideas

Use for:

- social post ideas
- infographic concepts
- science explainer ideas
- event promo ideas

Suggested properties:

- `Idea Title`
- `Theme`
- `Related Event`
- `Related Science Update`
- `Audience`
- `Format`
- `Core Hook`
- `Supporting Facts`
- `CTA`
- `Priority`
- `Status`

Suggested statuses:

- `New`
- `Worth Developing`
- `Draft in Progress`
- `Published`
- `Archived`

## 5. Events

Use for:

- annual fundraisers
- community runs / walks
- sponsor deadlines
- volunteer recruitment windows

Suggested properties:

- `Event Name`
- `Event Type`
- `City / Region`
- `Date`
- `Season`
- `Participant Goal`
- `Volunteer Goal`
- `Sponsor Goal`
- `Status`
- `Notes`

## 6. Science Updates

Use for:

- pediatric cancer news
- study releases
- breakthroughs
- policy or funding developments relevant to NTC messaging

Suggested properties:

- `Title`
- `Source`
- `Published Date`
- `URL`
- `Topic`
- `Summary`
- `Why It Matters to NTC`
- `Content Potential`
- `Status`

## Recommended Views

At minimum:

- `Prospects - New`
- `Prospects - Needs Research`
- `Prospects - Ready for Draft`
- `Outreach Drafts - Needs Review`
- `Content Ideas - Worth Developing`
- `Science Updates - Recent`
- `Events - Active Season`

## Notes

If NTC later adopts a dedicated CRM or fundraising platform as the operational source of truth for real outreach history, Notion can remain the triage and draft layer while the CRM becomes the canonical send/history layer.
