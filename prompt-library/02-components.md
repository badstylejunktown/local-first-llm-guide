# Prompt Library: Components

## The Three Layers

```
┌─────────────────────────────────────┐
│          META-PROMPTS               │  ← Generate other prompts
├─────────────────────────────────────┤
│        TEMPLATE PROMPTS             │  ← Reusable structures
├─────────────────────────────────────┤
│        INSTANCE PROMPTS             │  ← Specific use cases
└─────────────────────────────────────┘
```

## 1. Template Prompts

Generic structures you fill in for specific tasks.

**Example: Expert Consultation Template**
```markdown
You are an expert in {DOMAIN}.

Review the following {ARTIFACT_TYPE}:
---
{CONTENT}
---

Provide:
1. STRENGTHS: What works well (2-4 points)
2. CONCERNS: Problems or risks (2-4 points)
3. RECOMMENDATIONS: Specific improvements (2-4 points)
```

## 2. Meta-Prompts

Prompts that help you design better prompts.

**Example: Prompt Designer**
```markdown
I need a prompt for {TASK}. The target model is {MODEL}.

Design a prompt that:
- Uses {MODEL}'s strengths
- Includes grounding context
- Specifies output format
- Handles edge cases
```

## 3. Instance Prompts

Specific prompts created from templates for real tasks.

## Organization Structure

```
prompts/
├── templates/           # Reusable structures
│   ├── consultation.md
│   ├── code-review.md
│   └── analysis.md
├── meta/               # Prompt generators
│   └── prompt-designer.md
├── instances/          # Specific use cases
│   └── project-x-review.md
└── testing/            # Results and notes
    └── model-results.md
```

## Key Elements of Good Prompts

| Element | Purpose | Example |
|---------|---------|---------|
| Role | Set expertise level | "You are an expert in..." |
| Context | Ground the response | "Given this codebase..." |
| Task | Clear instruction | "Review and identify..." |
| Format | Structure output | "Respond with: 1. 2. 3." |
| Constraints | Prevent hallucination | "Only reference entities in..." |

## Next Steps

- [Quickstart](03-quickstart.md) - Build your first prompts
- [Deep Dives](04-details/) - Advanced techniques
