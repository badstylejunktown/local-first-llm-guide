# LLM Stack Config: Overview

## The Problem

You have one LLM. You use it for everything. But:
- Code tasks get mediocre results from general models
- General chat suffers on code-focused models
- One model = one set of limitations

## The Solution

Run multiple models. Route tasks to the best model for each job.

```
Code Review → deepseek-coder
Ethics Question → mistral
User Feedback → neural-chat
General Analysis → llama3.1
```

## Why This Works

Each model has a personality:

| Model | Strengths | Best For |
|-------|-----------|----------|
| llama3.1:8b | Instruction following, structured output | General tasks, ethics |
| mistral:7b | Nuanced analysis, critical thinking | Risk analysis, strategy |
| neural-chat:7b | Conversational, empathetic | User perspective, UX |
| deepseek-coder:6.7b | Code awareness, technical precision | Code review, architecture |

## Multi-Machine Architecture

Don't have one beefy machine? Spread the load:

```
┌─────────────────┐     ┌─────────────────┐
│    Machine A    │     │    Machine B    │
│    (RTX 2070)   │     │    (RTX 4060)   │
├─────────────────┤     ├─────────────────┤
│ llama3.1:8b     │     │ deepseek-coder  │
│ mistral:7b      │     │                 │
│ neural-chat:7b  │     │                 │
└─────────────────┘     └─────────────────┘
        ▲                       ▲
        │                       │
        └───────┬───────────────┘
                │
        ┌───────┴───────┐
        │  Your Client  │
        │  (API calls)  │
        └───────────────┘
```

## Key Concepts

**Model Registry:** Central config defining all available models, their locations, and strengths.

**Domain Routing:** Rules mapping task types to preferred models.

**Availability Checking:** Detect which models are online before routing.

## Benefits

| Single Model | Multi-Model Stack |
|--------------|-------------------|
| One strength profile | Best tool for each job |
| Single point of failure | Redundancy |
| Limited VRAM utilization | Distributed load |
| Same response style | Diverse perspectives |

## Next Steps

- [Components](02-components.md) - The registry architecture
- [Quickstart](03-quickstart.md) - Set up your stack
