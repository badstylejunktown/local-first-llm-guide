# Prompt Library: Quickstart

Build your first 3 prompts in 10 minutes.

## Setup

Create your library structure:
```bash
mkdir -p prompts/{templates,meta,instances,testing}
```

## Prompt 1: Code Review Template

Create `prompts/templates/code-review.md`:

```markdown
# Code Review Template

## Prompt

You are a senior software engineer reviewing code.

Review this code for:
- Bugs and logic errors
- Security vulnerabilities
- Performance issues
- Readability and maintainability

Code to review:
---
{CODE}
---

Respond with:
1. **Critical Issues** (must fix)
2. **Suggestions** (should consider)
3. **Positive Notes** (what's done well)

Be specific. Reference line numbers when possible.
```

## Prompt 2: Explain Like I'm 5

Create `prompts/templates/eli5.md`:

```markdown
# ELI5 Template

## Prompt

Explain {CONCEPT} in simple terms.

Rules:
- Use everyday words
- Give a concrete example
- No jargon
- Maximum 3 sentences for the core explanation
- Then one example
```

## Prompt 3: Meta-Prompt for New Templates

Create `prompts/meta/template-designer.md`:

```markdown
# Template Designer Meta-Prompt

## Prompt

I need a prompt template for: {TASK_DESCRIPTION}

The template should:
1. Work with local LLMs (7B-13B parameters)
2. Include clear role definition
3. Specify exact output format
4. Include grounding constraints
5. Have placeholders marked with {BRACKETS}

Design the template and explain why each element is included.
```

## Testing Your Prompts

Create `prompts/testing/log.md`:

```markdown
# Prompt Testing Log

## Template: code-review.md

| Date | Model | Input | Quality | Notes |
|------|-------|-------|---------|-------|
| 2026-01-20 | mistral:7b | auth.py | 4/5 | Good detail, missed one edge case |
| 2026-01-20 | llama3.1:8b | auth.py | 5/5 | Caught everything |
```

## Your Workflow

1. Need a prompt? Check `templates/` first
2. Nothing fits? Use `meta/template-designer.md` to create one
3. Test it, log results in `testing/`
4. Refine based on results

## Next Steps

- Add prompts as you use them
- Track what works per model
- [Deep Dives](04-details/) for advanced patterns
