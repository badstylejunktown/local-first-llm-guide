# Governance System: Components

## The 7-Stage Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PROJECT LIFECYCLE                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   IDEA ──→ EXPANSION ──→ CONSULTATION ──→ OPENSPEC ──→ APPROVAL    │
│                                                          │          │
│                                              ┌───────────┘          │
│                                              ▼                      │
│                                         DEVELOPMENT                 │
│                                              │                      │
│                                              ▼                      │
│                                        RETROSPECTIVE                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Stage 1: IDEA CAPTURE

**Purpose:** Get it recorded with zero friction.

**Input:** Anything - voice memo, text, screenshot, brain dump.

**Output:** `ideas/{timestamp}_{slug}.md`

**Rules:**
- No formatting requirements
- Capture immediately, process later
- System acknowledges receipt

## Stage 2: EXPANSION

**Purpose:** Make sure you understand what you want.

**Input:** Raw idea.

**Output:** Clarified requirements.

**Process:**
- System asks clarifying questions
- You answer asynchronously
- Maximum 5 question rounds
- Output: clear problem statement, success criteria, constraints

**Gate:** Human confirms understanding is correct.

## Stage 3: EXPERT CONSULTATION

**Purpose:** Get professional perspectives before committing.

**Input:** Expanded idea.

**Output:** Consultation report.

**Process:**
- Run idea through multiple expert personas
- Each expert reviews from their domain
- Synthesize findings into recommendations

**Coverage required:**
- Technical (architecture, code, performance)
- Security (vulnerabilities, privacy)
- Product (user value, UX)
- Governance (ethics, risk)

**Gate:** Minimum 3 expert perspectives documented.

## Stage 4: OPENSPEC DRAFT

**Purpose:** Create the authoritative specification.

**Input:** Consultation report, expanded idea.

**Output:**
- `proposal.md` - Vision and scope
- `tasks.md` - Atomic work items
- `business-value.md` - Why this matters

**Rules:**
- Based on consultation findings
- Tasks are small and independent
- Each task has acceptance criteria

**Gate:** All documents complete.

## Stage 5: USER APPROVAL

**Purpose:** Human decides whether to proceed.

**Input:** Complete spec package.

**Output:** Go/no-go decision.

**Options:**
- Approve → unlock development
- Reject with feedback → iterate
- Kill → archive and move on

**Gate:** Explicit human approval required.

## Stage 6: DEVELOPMENT

**Purpose:** Build the approved spec.

**Input:** Approved spec, task list.

**Output:** Working software.

**Rules:**
- Follow the spec exactly
- Deviations require re-approval
- Track progress against tasks

## Stage 7: RETROSPECTIVE

**Purpose:** Learn from the project.

**Input:** Completed project.

**Output:** Lessons learned document.

**Questions:**
- What worked well?
- What didn't work?
- What would we do differently?
- What patterns can we reuse?

## Compute Rules

| Stage | Compute Allowed |
|-------|-----------------|
| 1-4 | Local LLM only |
| 5 | Human decision |
| 6 | Local + Cloud (if approved) |
| 7 | Local only |

## What Can Run in Parallel

**Parallel OK:**
- Multiple ideas in stages 1-4
- Expert consultations within a project
- Development tasks (respecting dependencies)

**Must Be Sequential:**
- Stages within a single project
- Approval gate
- Dependent tasks

## Next Steps

- [Quickstart](03-quickstart.md) - Process your first idea
- [Quality Gates](04-details/quality-gates.md) - Enforcement details
