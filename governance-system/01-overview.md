# Governance System: Overview

## The Problem

You have an idea. You start coding. Three days later, you realize:
- The requirements weren't clear
- You built the wrong thing
- The architecture is wrong
- You forgot a critical constraint

Sound familiar?

## The Solution

**Governance** = mandatory checkpoints before you write code.

```
IDEA → EXPANSION → CONSULTATION → SPEC → APPROVAL → BUILD
```

Each stage catches different problems. By the time you start coding, you know exactly what you're building and why.

## Core Principle

> Ideas are cheap, execution is expensive. We validate thoroughly before we build.

## The Pipeline

| Stage | Question Answered | Output |
|-------|-------------------|--------|
| 1. Idea Capture | What do I want? | Raw idea file |
| 2. Expansion | Is the idea clear? | Clarified requirements |
| 3. Consultation | Is the idea good? | Expert feedback |
| 4. OpenSpec | What exactly are we building? | Specification |
| 5. Approval | Should we proceed? | Go/no-go decision |
| 6. Development | Can we build it? | Working software |
| 7. Retrospective | What did we learn? | Knowledge capture |

## Why Local-First Matters Here

Pre-approval stages use only local LLMs:
- No API costs for bad ideas
- No external dependencies
- Data stays on your machine
- Fail fast, fail cheap

Cloud resources unlock only after human approval.

## The Key Constraint

**No development work on projects without approved specs.**

This feels slow. It's actually fast because you don't waste time building the wrong thing.

## Benefits

| Without Governance | With Governance |
|--------------------|-----------------|
| Start coding immediately | Start coding when ready |
| Discover problems while building | Discover problems while planning |
| Scope creep during development | Scope locked before development |
| "I'll figure it out" | "I know exactly what to build" |

## Next Steps

- [Components](02-components.md) - The 7 stages in detail
- [Quickstart](03-quickstart.md) - Process your first idea
