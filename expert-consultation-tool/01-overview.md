# Expert Consultation Tool: Overview

## The Problem

You write a spec. You review it yourself. You miss things because:
- You wrote it, so you can't see its flaws
- You're one person with one perspective
- You don't have time to think from every angle

## The Solution

Automated expert consultation:

```
Your Spec
    │
    ▼
┌─────────────────────────────────────┐
│     CONSULTATION ENGINE             │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────┐  ┌─────────┐          │
│  │ Ethics  │  │Security │  ...     │
│  │ Expert  │  │ Expert  │          │
│  └────┬────┘  └────┬────┘          │
│       │            │               │
│       ▼            ▼               │
│  ┌─────────┐  ┌─────────┐          │
│  │mistral  │  │llama3.1 │  ...     │
│  │         │  │         │          │
│  └────┬────┘  └────┬────┘          │
│       │            │               │
└───────┼────────────┼───────────────┘
        │            │
        ▼            ▼
┌─────────────────────────────────────┐
│     CONSULTATION REPORT             │
│  - Ethics concerns                  │
│  - Security vulnerabilities         │
│  - UX issues                        │
│  - Architecture recommendations     │
└─────────────────────────────────────┘
```

## How It Works

1. **Input:** Your specification document
2. **Expert Selection:** Choose which domains to consult
3. **Model Routing:** Each expert runs on optimal model
4. **Execution:** Parallel queries across models
5. **Synthesis:** Combine findings into actionable report

## Why Multiple Models?

Same expert, different models = different insights:

```
Ethics Expert + mistral:7b  → Nuanced moral analysis
Ethics Expert + llama3.1:8b → Structured ethical checklist
Ethics Expert + neural-chat  → Human-impact focus
```

Model diversity catches more blind spots.

## Key Features

| Feature | Benefit |
|---------|---------|
| Multiple experts | Comprehensive coverage |
| Multiple models | Diverse perspectives |
| Grounding context | Prevents hallucination |
| Structured output | Actionable findings |
| Local-only | No API costs, no data leakage |

## What You Get

A consultation report with:
- **STRENGTHS** from each expert
- **CONCERNS** prioritized by severity
- **RECOMMENDATIONS** that are specific and actionable
- **SUCCESS METRICS** to validate later
- **FAILURE MODES** to watch for

## The Value Proposition

| Manual Review | Automated Consultation |
|---------------|------------------------|
| 1 reviewer | 4+ experts |
| 1 perspective | 16+ perspectives |
| Hours of your time | Minutes of compute |
| Inconsistent coverage | Systematic coverage |
| Easy to skip | Runs every time |

## Next Steps

- [Components](02-components.md) - How the engine works
- [Quickstart](03-quickstart.md) - Run your first consultation
