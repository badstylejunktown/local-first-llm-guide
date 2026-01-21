# Governance System: Quickstart

Process your first idea through the pipeline.

## Setup

Create your governance structure:
```bash
mkdir -p {ideas,openspec/changes,knowledge}
```

## Step 1: Capture the Idea

Create `ideas/20260120_my_idea.md`:

```markdown
# Idea: Personal Dashboard

**Captured:** 2026-01-20
**Source:** Shower thought

## Raw Dump

I want a single page that shows me:
- Today's calendar
- Unread emails (count)
- Active tasks
- Weather

Something I can glance at in the morning.
```

## Step 2: Expand It

Ask yourself (or have an LLM ask you):

```markdown
## Expansion Questions

1. **Scope:** Is this just a dashboard, or does it need to update?
   → Static snapshot every morning is fine

2. **Data sources:** Which calendar? Which email?
   → Google Calendar, Gmail

3. **Access:** Web app? Desktop? Phone?
   → Simple web page I can bookmark

4. **Success criteria:** How do you know this works?
   → I check it instead of opening 4 apps

5. **Constraints:** Any tech requirements?
   → Must run locally, no cloud services holding my data
```

**Output: Expanded Idea**
```markdown
## Clarified Requirements

**Problem:** I check 4 apps every morning. Friction.

**Solution:** Single page dashboard showing calendar, email count,
tasks, weather.

**Constraints:**
- Data stays local
- Read-only (no actions from dashboard)
- Updates on page refresh

**Success:** I use this instead of opening 4 apps.
```

## Step 3: Expert Consultation

Run through 3 experts minimum.

**Security Expert Prompt:**
```markdown
You are an expert in Information Security.

Review this project idea:
---
Personal dashboard that aggregates Google Calendar, Gmail,
task list, and weather. Runs locally, data stays on machine.
---

Provide: STRENGTHS, CONCERNS, RECOMMENDATIONS
```

**UX Expert Prompt:**
```markdown
You are an expert in User Experience.

Review this project idea:
---
Single-page morning dashboard. Shows calendar, email count,
tasks, weather. Goal: replace checking 4 separate apps.
---

Provide: STRENGTHS, CONCERNS, RECOMMENDATIONS
```

**Architecture Expert Prompt:**
```markdown
You are an expert in Software Architecture.

Review this project idea:
---
Local web dashboard. Pulls from Google APIs (Calendar, Gmail),
task manager, weather API. Read-only. Refreshes on load.
---

Provide: STRENGTHS, CONCERNS, RECOMMENDATIONS
```

## Step 4: Write the Spec

Create `openspec/changes/dashboard/proposal.md`:

```markdown
# Personal Dashboard

## Vision
Replace 4-app morning routine with single glanceable dashboard.

## Scope
- Google Calendar integration (today's events)
- Gmail integration (unread count only)
- Local task list display
- Weather widget

## Out of Scope
- Taking actions (just viewing)
- Notifications
- Mobile app

## Constraints
- Local-first: no data leaves machine
- Read-only: no writes to external services
- Simple: single HTML page + JS
```

Create `openspec/changes/dashboard/tasks.md`:

```markdown
# Dashboard Tasks

## Phase 1: Core
- [ ] Set up Google OAuth locally
- [ ] Calendar API integration
- [ ] Gmail unread count API
- [ ] Basic HTML layout

## Phase 2: Polish
- [ ] Weather API integration
- [ ] Task list display
- [ ] CSS styling
- [ ] Auto-refresh option
```

## Step 5: Approve

Review your spec. Ask yourself:
- Is this worth building?
- Are the requirements clear?
- Did I address expert concerns?

**If yes:** Create `openspec/changes/dashboard/approval.json`:
```json
{
  "approved": true,
  "date": "2026-01-20",
  "notes": "Simple scope, clear value, proceed."
}
```

## Step 6: Build

Now you can code. You know exactly what you're building.

## Step 7: Retrospective

After shipping, write `openspec/changes/dashboard/retrospective.md`:

```markdown
# Dashboard Retrospective

## What Worked
- Small scope kept it achievable
- Security review caught OAuth token handling issue early

## What Didn't
- Weather API rate limiting was annoying
- Should have scoped that out

## Lessons
- Always check API rate limits during consultation phase
```

## Next Steps

- [Quality Gates](04-details/quality-gates.md) - When to block progress
- [Metrics](04-details/metrics.md) - Track pipeline health
