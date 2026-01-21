# Model-Specific Prompt Tuning

Different models respond differently to the same prompt. Here's how to adapt.

## Model Personalities

| Model | Prompt Style | Strengths | Watch Out For |
|-------|--------------|-----------|---------------|
| llama3.1:8b | Structured, markdown | Instruction following, formatting | Can be verbose |
| mistral:7b | Conversational | Nuanced analysis, critical thinking | Sometimes hedges |
| neural-chat:7b | Casual, friendly | User perspective, accessible | Less technical depth |
| deepseek-coder | Technical, precise | Code awareness, implementation | Can be terse |

## Adaptation Patterns

### For Structured Models (llama3.1)

```markdown
# Task: {TITLE}

## Context
{CONTEXT}

## Requirements
1. {REQ1}
2. {REQ2}

## Output Format
Respond with:
- Section A: ...
- Section B: ...
```

### For Conversational Models (mistral)

```markdown
I need your help with {TASK}.

Here's the situation: {CONTEXT}

What I'm looking for:
- {REQ1}
- {REQ2}

Please structure your response with clear sections.
```

### For Chat Models (neural-chat)

```markdown
Hey! I'm working on {TASK} and could use your perspective.

{CONTEXT}

What do you think about {SPECIFIC_QUESTION}?
```

### For Technical Models (deepseek-coder)

```markdown
## Technical Review Request

**Input:** {CODE_OR_SPEC}

**Evaluate:**
1. {CRITERIA1}
2. {CRITERIA2}

**Output:** Structured analysis with specific references.
```

## Same Task, Four Prompts

**Task:** Review an API design

**llama3.1:**
```
# API Design Review

## Specification
{SPEC}

## Evaluate Against
1. RESTful conventions
2. Error handling patterns
3. Security considerations

## Required Output
Provide numbered findings for each category.
```

**mistral:**
```
I'd like your critical analysis of this API design.

{SPEC}

Please examine it for REST conventions, error handling,
and security. Be direct about what's wrong.
```

**neural-chat:**
```
Can you look at this API from a developer's perspective?

{SPEC}

If you were going to use this API, what would frustrate you?
What would make your life easier?
```

**deepseek-coder:**
```
## API Spec Review

```json
{SPEC}
```

Analyze:
- Endpoint consistency
- Response schema correctness
- Auth pattern security

Return structured assessment.
```

## Testing Strategy

1. Run same core task through all available models
2. Compare output quality
3. Note which model excels at which task type
4. Build a routing table: task type → best model
