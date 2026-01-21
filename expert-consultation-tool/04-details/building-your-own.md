# Building Your Own Consultation System

A Python implementation you can customize.

## Project Structure

```
consultation/
├── __init__.py
├── models.py      # Model registry
├── prompts.py     # Prompt builder
├── engine.py      # Execution engine
└── __main__.py    # CLI interface
```

## models.py

```python
from dataclasses import dataclass, field
from typing import List, Optional
import requests

@dataclass
class ModelConfig:
    name: str
    host: str
    port: int = 11434
    style: str = "structured"
    strengths: List[str] = field(default_factory=list)
    best_for: List[str] = field(default_factory=list)

    @property
    def api_url(self) -> str:
        return f"http://{self.host}:{self.port}"

    def is_available(self) -> bool:
        try:
            response = requests.get(
                f"{self.api_url}/api/tags",
                timeout=5
            )
            if response.status_code == 200:
                models = response.json().get("models", [])
                return any(m["name"] == self.name for m in models)
        except:
            pass
        return False


class ModelRegistry:
    MODELS = {
        "llama3.1:8b": ModelConfig(
            name="llama3.1:8b",
            host="192.168.0.11",
            style="structured",
            best_for=["Ethics", "Governance"]
        ),
        "mistral:7b": ModelConfig(
            name="mistral:7b",
            host="192.168.0.11",
            style="conversational",
            best_for=["Risk", "Strategy"]
        ),
        # Add more models...
    }

    def get_available(self) -> List[ModelConfig]:
        return [m for m in self.MODELS.values() if m.is_available()]
```

## prompts.py

```python
class PromptBuilder:
    EXPERT_DOMAINS = {
        "Security": {
            "description": "Information security and threat modeling",
            "focus_areas": [
                "Threat modeling and attack surfaces",
                "Access control and authentication",
                "Defense in depth principles"
            ]
        },
        "Ethics": {
            "description": "Moral philosophy and fairness",
            "focus_areas": [
                "Fairness and equity",
                "Autonomy and consent",
                "Power dynamics"
            ]
        },
        # Add more domains...
    }

    REQUIRED_OUTPUT = """
Provide:
1. STRENGTHS: What works well (2-4 points)
2. CONCERNS: Problems or risks (2-4 points)
3. RECOMMENDATIONS: Specific improvements (2-4 points)
"""

    def build(self, model_style: str, spec: str, domain: str) -> str:
        info = self.EXPERT_DOMAINS.get(domain, {})
        focus = "\n".join(f"- {a}" for a in info.get("focus_areas", []))

        if model_style == "structured":
            return f"""
# Expert Consultation

## Your Role
You are an expert in {domain} ({info.get('description', '')}).

## Specification
{spec}

## Focus Areas
{focus}

{self.REQUIRED_OUTPUT}
"""
        elif model_style == "conversational":
            return f"""
I need your expertise in {domain} to review this specification.

{spec}

Please focus on: {focus}

{self.REQUIRED_OUTPUT}
"""
        else:
            return f"Review as {domain} expert:\n\n{spec}\n\n{self.REQUIRED_OUTPUT}"
```

## engine.py

```python
import requests
from concurrent.futures import ThreadPoolExecutor
from typing import List, Dict

class ConsultationEngine:
    def __init__(self, registry, prompt_builder):
        self.registry = registry
        self.prompts = prompt_builder

    def consult(self, spec: str, domains: List[str]) -> List[Dict]:
        models = self.registry.get_available()
        results = []

        tasks = [
            (model, domain)
            for model in models
            for domain in domains
        ]

        with ThreadPoolExecutor(max_workers=4) as executor:
            futures = [
                executor.submit(self._run_single, spec, model, domain)
                for model, domain in tasks
            ]
            results = [f.result() for f in futures]

        return results

    def _run_single(self, spec: str, model, domain: str) -> Dict:
        prompt = self.prompts.build(model.style, spec, domain)

        response = requests.post(
            f"{model.api_url}/api/generate",
            json={
                "model": model.name,
                "prompt": prompt,
                "stream": False
            },
            timeout=120
        )

        return {
            "model": model.name,
            "domain": domain,
            "response": response.json().get("response", "")
        }
```

## __main__.py

```python
import sys
from .models import ModelRegistry
from .prompts import PromptBuilder
from .engine import ConsultationEngine

def main():
    spec_file = sys.argv[1]
    domains = sys.argv[2:] or ["Security", "Ethics"]

    with open(spec_file) as f:
        spec = f.read()

    registry = ModelRegistry()
    prompts = PromptBuilder()
    engine = ConsultationEngine(registry, prompts)

    print(f"Consulting {len(domains)} experts...")
    results = engine.consult(spec, domains)

    for r in results:
        print(f"\n=== {r['domain']} ({r['model']}) ===\n")
        print(r['response'])

if __name__ == "__main__":
    main()
```

## Usage

```bash
python -m consultation my-spec.md Security Ethics UX
```

## Extending

**Add new expert domain:**
```python
PromptBuilder.EXPERT_DOMAINS["GameDesign"] = {
    "description": "Player engagement and mechanics",
    "focus_areas": [
        "Core loop satisfaction",
        "Progression systems",
        "Player agency"
    ]
}
```

**Add new model:**
```python
ModelRegistry.MODELS["codellama:7b"] = ModelConfig(
    name="codellama:7b",
    host="192.168.0.12",
    style="technical",
    best_for=["Code Review"]
)
```

**Add synthesis:**
```python
def synthesize(results: List[Dict]) -> str:
    concerns = []
    for r in results:
        # Extract CONCERNS section from each response
        # Group by frequency
        # Return prioritized list
    return formatted_synthesis
```
