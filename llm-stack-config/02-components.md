# LLM Stack Config: Components

## The Model Registry

Central configuration for all your models.

```python
MODELS = {
    "llama3.1:8b": {
        "host": "192.168.0.11",
        "port": 11434,
        "style": "structured",
        "strengths": ["instruction following", "reasoning"],
        "best_for": ["Ethics", "Governance", "General"]
    },
    "mistral:7b": {
        "host": "192.168.0.11",
        "port": 11434,
        "style": "conversational",
        "strengths": ["nuanced analysis", "critical thinking"],
        "best_for": ["Risk Management", "Strategic Planning"]
    },
    "neural-chat:7b": {
        "host": "192.168.0.11",
        "port": 11434,
        "style": "chat",
        "strengths": ["conversational", "empathetic"],
        "best_for": ["User Experience", "Communication"]
    },
    "deepseek-coder:6.7b": {
        "host": "192.168.0.12",
        "port": 11434,
        "style": "technical",
        "strengths": ["code awareness", "technical precision"],
        "best_for": ["Software Engineering", "Code Review"]
    }
}
```

## Model Config Fields

| Field | Purpose | Example |
|-------|---------|---------|
| host | Machine IP/hostname | "192.168.0.11" |
| port | Ollama port | 11434 |
| style | Prompt formatting approach | "structured", "chat" |
| strengths | What it does well | ["reasoning", "code"] |
| best_for | Recommended task types | ["Ethics", "Security"] |
| temperature | Creativity vs determinism | 0.7 |
| max_tokens | Response length limit | 2000 |

## Prompt Styles

Different models respond better to different prompt formats:

**Structured (llama3.1):**
```markdown
# Task Title

## Context
{context}

## Instructions
1. {step1}
2. {step2}

## Output Format
- Section A: ...
```

**Conversational (mistral):**
```markdown
I need help with {task}.

Here's the context: {context}

What I'm looking for: {specific_request}
```

**Chat (neural-chat):**
```markdown
Hey! Can you help me with {task}?

{context}

What do you think?
```

**Technical (deepseek-coder):**
```markdown
## Technical Request

**Input:**
```code
{code}
```

**Evaluate:** {criteria}

**Output:** Structured analysis.
```

## Domain-to-Model Mapping

Route task types to preferred models:

```python
DOMAIN_MODELS = {
    "Ethics": ["llama3.1:8b", "mistral:7b"],
    "User Experience": ["neural-chat:7b", "llama3.1:8b"],
    "Software Engineering": ["deepseek-coder:6.7b", "llama3.1:8b"],
    "Security": ["llama3.1:8b", "mistral:7b"],
    "Risk Management": ["mistral:7b", "llama3.1:8b"],
    "General": ["llama3.1:8b", "mistral:7b", "neural-chat:7b"]
}
```

## Availability Checking

Before routing, check if model is online:

```python
def is_available(host, port, model_name):
    try:
        response = requests.get(
            f"http://{host}:{port}/api/tags",
            timeout=5
        )
        if response.status_code == 200:
            models = response.json().get("models", [])
            return any(m["name"] == model_name for m in models)
    except:
        pass
    return False
```

## Registry Operations

| Operation | Purpose |
|-----------|---------|
| get_model(name) | Get config for specific model |
| get_available() | List online models |
| get_for_domain(domain) | Get best models for task type |
| list_all() | Show all configured models |

## Next Steps

- [Quickstart](03-quickstart.md) - Set up your registry
- [Advanced Routing](04-details/routing-strategies.md) - Smart model selection
