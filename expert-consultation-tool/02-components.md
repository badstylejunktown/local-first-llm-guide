# Expert Consultation Tool: Components

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CONSULTATION ENGINE                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐    │
│  │   PROMPT     │   │    MODEL     │   │   OUTPUT     │    │
│  │   BUILDER    │   │   REGISTRY   │   │   PARSER     │    │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘    │
│         │                  │                  │             │
│         └──────────┬───────┴──────────┬───────┘             │
│                    │                  │                     │
│              ┌─────▼─────┐     ┌──────▼──────┐              │
│              │ EXECUTOR  │────▶│  SYNTHESIZER │             │
│              └───────────┘     └─────────────┘              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Component 1: Prompt Builder

Constructs model-appropriate prompts for each expert domain.

**Responsibilities:**
- Select prompt template based on model style
- Inject expert domain focus areas
- Add grounding context to prevent hallucination
- Specify output structure

**Input:**
```python
build_prompt(
    model=ModelConfig,
    spec_content=str,
    expert_domain=str,
    spec_name=str
)
```

**Output:** Complete prompt string ready for model.

## Component 2: Model Registry

Manages available models and their configurations.

**Data Structure:**
```python
{
    "model_name": {
        "host": "192.168.0.11",
        "port": 11434,
        "style": "structured",
        "strengths": ["reasoning", "analysis"],
        "best_for": ["Ethics", "Governance"]
    }
}
```

**Operations:**
- `get_model(name)` - Get specific model config
- `get_available()` - List online models
- `get_for_domain(domain)` - Get recommended models for expert type

## Component 3: Expert Domains

Defines the expert perspectives available.

**Domain Structure:**
```python
{
    "Ethics": {
        "description": "Moral philosophy, fairness, autonomy",
        "focus_areas": [
            "fairness and equity in decision-making",
            "respect for autonomy and informed consent",
            "power dynamics and potential for abuse",
            "moral boundaries and constraints",
            "impact on vulnerable stakeholders"
        ]
    }
}
```

**16 Built-in Domains:**
- Ethics, Governance Systems, Organizational Psychology
- User Experience, Software Engineering, Information Security
- Privacy, Risk Management, Knowledge Management
- Information Architecture, Archival Science, Systems Thinking
- Strategic Planning, Epistemology, Engineering Management
- Quality Assurance

## Component 4: Grounding Context

Prevents model hallucination by constraining references.

**Example:**
```
IMPORTANT GROUNDING CONTEXT - You must ONLY reference these entities:

THE FIVE COUNCIL MEMBERS (the ONLY agents in this system):
1. ADVOCATE - Coordination, Prioritization
2. FORGE - Building, Code
3. GATEKEEPER - Security, Protection
4. SCRIBE - Documentation, Preservation
5. SCRY - Architecture, Strategy

DO NOT invent, reference, or assume the existence of any other
agents, systems, or entities not explicitly mentioned.
```

## Component 5: Output Structure

Standardized response format for all experts.

```markdown
1. **STRENGTHS**: What works well (2-4 points)
2. **CONCERNS**: Problems, risks, or gaps (2-4 points)
3. **RECOMMENDATIONS**: Specific improvements (2-4 points)
4. **SUCCESS METRICS**: How to measure success (2-3 metrics)
5. **FAILURE MODES**: What could go wrong (2-3 modes)
```

## Component 6: Executor

Runs prompts against models in parallel.

**Process:**
1. Build prompts for each expert × model combination
2. Check model availability
3. Execute queries (parallel where possible)
4. Collect responses with metadata

**Output per query:**
```python
{
    "model": "mistral:7b",
    "expert": "Ethics",
    "timestamp": "2026-01-20T10:30:00",
    "response": "...",
    "tokens_used": 1523
}
```

## Component 7: Synthesizer

Combines individual responses into cohesive report.

**Process:**
1. Group responses by expert domain
2. Identify common themes across models
3. Highlight disagreements (these are information)
4. Prioritize concerns by frequency/severity
5. Generate actionable summary

## Data Flow

```
Spec Document
      │
      ▼
[Prompt Builder] ← Expert Domains
      │           ← Model Registry
      │           ← Grounding Context
      ▼
   Prompts[]
      │
      ▼
  [Executor] ← Model Registry (availability)
      │
      ▼
  Responses[]
      │
      ▼
 [Synthesizer]
      │
      ▼
Consultation Report
```

## Next Steps

- [Quickstart](03-quickstart.md) - Run a consultation
- [Building Your Own](04-details/building-your-own.md) - Create custom consultation system
