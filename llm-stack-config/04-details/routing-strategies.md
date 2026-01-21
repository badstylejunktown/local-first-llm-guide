# Routing Strategies

Automatically select the best model for each task.

## Strategy 1: Domain-Based Routing

Map task categories to models:

```python
def get_model_for_domain(domain):
    routing = {
        "code": "deepseek-coder:6.7b",
        "security": "llama3.1:8b",
        "ux": "neural-chat:7b",
        "analysis": "mistral:7b",
        "general": "llama3.1:8b"
    }
    return routing.get(domain, "llama3.1:8b")
```

**Pros:** Simple, predictable
**Cons:** Requires knowing the domain upfront

## Strategy 2: Keyword Detection

Detect task type from prompt:

```python
def detect_domain(prompt):
    prompt_lower = prompt.lower()

    if any(word in prompt_lower for word in
           ["code", "function", "bug", "implement"]):
        return "code"

    if any(word in prompt_lower for word in
           ["security", "vulnerability", "attack", "threat"]):
        return "security"

    if any(word in prompt_lower for word in
           ["user", "experience", "interface", "usability"]):
        return "ux"

    return "general"

def route_prompt(prompt):
    domain = detect_domain(prompt)
    return get_model_for_domain(domain)
```

**Pros:** Automatic routing
**Cons:** Keywords can be ambiguous

## Strategy 3: Fallback Chain

Try preferred model, fall back if unavailable:

```python
def get_available_model(domain):
    preferences = {
        "code": ["deepseek-coder:6.7b", "llama3.1:8b"],
        "security": ["llama3.1:8b", "mistral:7b"],
        "general": ["llama3.1:8b", "mistral:7b", "neural-chat:7b"]
    }

    for model in preferences.get(domain, preferences["general"]):
        if is_available(model):
            return model

    raise Exception("No models available")
```

**Pros:** Resilient to failures
**Cons:** Fallback might be suboptimal

## Strategy 4: Multi-Model Consensus

For important decisions, ask multiple models:

```python
def multi_model_query(prompt, models):
    responses = []
    for model in models:
        response = query_model(model, prompt)
        responses.append({
            "model": model,
            "response": response
        })
    return responses

# Usage
responses = multi_model_query(
    "Is this API design secure?",
    ["llama3.1:8b", "mistral:7b", "deepseek-coder:6.7b"]
)

# Now you have 3 perspectives to compare
```

**Pros:** Diverse perspectives, higher confidence
**Cons:** 3x compute cost

## Strategy 5: Confidence-Based Routing

Use a classifier to route:

```python
def classify_and_route(prompt):
    # First, ask a fast model to classify
    classification = query_model(
        "llama3.1:8b",
        f"Classify this prompt into one category: "
        f"code, security, ux, analysis, general.\n\n"
        f"Prompt: {prompt}\n\n"
        f"Category:"
    )

    category = classification.strip().lower()
    return get_model_for_domain(category)
```

**Pros:** More nuanced classification
**Cons:** Extra model call for routing

## Routing Table Example

| Prompt Contains | Primary Model | Fallback |
|-----------------|---------------|----------|
| code, function, implement | deepseek-coder | llama3.1 |
| security, vulnerability | llama3.1 | mistral |
| user, experience, interface | neural-chat | llama3.1 |
| analyze, evaluate, assess | mistral | llama3.1 |
| ethics, fairness, moral | mistral | llama3.1 |
| (default) | llama3.1 | mistral |

## Implementing in Practice

Simple router script:

```bash
#!/bin/bash
# route.sh - Route prompt to best model

PROMPT="$1"

if echo "$PROMPT" | grep -iqE "code|function|bug|implement"; then
    MODEL="deepseek-coder:6.7b"
elif echo "$PROMPT" | grep -iqE "user|ux|interface|experience"; then
    MODEL="neural-chat:7b"
elif echo "$PROMPT" | grep -iqE "security|threat|vulnerability"; then
    MODEL="llama3.1:8b"
else
    MODEL="llama3.1:8b"
fi

echo "Routing to: $MODEL"
./ask.sh "$MODEL" "$PROMPT"
```

## Measuring Routing Quality

Track routing decisions and outcomes:

```markdown
| Date | Prompt Type | Routed To | Quality (1-5) | Should Have Been |
|------|-------------|-----------|---------------|------------------|
| 01-20 | Code review | deepseek | 5 | ✓ |
| 01-20 | UX feedback | neural-chat | 4 | ✓ |
| 01-20 | Security + Code | llama3.1 | 3 | deepseek |
```

Use this log to refine your routing rules.
