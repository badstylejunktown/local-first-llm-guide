# Expert Personas: Quickstart

Run your first expert consultation in 10 minutes.

## The Basic Pattern

```markdown
You are an expert in {DOMAIN} ({DESCRIPTION}).

Review this {ARTIFACT}:
---
{CONTENT}
---

Focus on:
{FOCUS_AREAS}

Provide:
1. STRENGTHS: What works well (2-4 points)
2. CONCERNS: Problems or risks (2-4 points)
3. RECOMMENDATIONS: Specific improvements (2-4 points)
```

## Example: Security Review

**Prompt:**
```markdown
You are an expert in Information Security (threat modeling,
access control, incident response).

Review this API specification:
---
POST /api/users
- Creates new user
- Body: { email, password, role }
- Returns: { id, token }

GET /api/users/{id}
- Returns user details
- Requires: Bearer token
---

Focus on:
- Threat modeling and attack surfaces
- Access control and authentication
- Defense in depth principles

Provide:
1. STRENGTHS: What works well (2-4 points)
2. CONCERNS: Problems or risks (2-4 points)
3. RECOMMENDATIONS: Specific improvements (2-4 points)
```

## Running Multiple Experts

For thorough review, run the same content through 3+ experts:

```bash
# Save your spec
cat > spec.md << 'EOF'
Your specification here...
EOF

# Security review
ollama run mistral:7b < security-prompt.md

# UX review
ollama run neural-chat:7b < ux-prompt.md

# Architecture review
ollama run llama3.1:8b < architecture-prompt.md
```

## Which Model for Which Expert?

| Expert Domain | Recommended Model | Why |
|---------------|-------------------|-----|
| Ethics, Governance | mistral:7b | Nuanced analysis |
| Security, Risk | llama3.1:8b | Structured, thorough |
| User Experience | neural-chat:7b | User perspective |
| Technical, Code | deepseek-coder | Implementation focus |

## Grounding Context (Prevent Hallucination)

Add this to prevent the model from inventing things:

```markdown
IMPORTANT: Only reference entities explicitly mentioned in the
specification. Do not assume features or systems that aren't
described. If something is unclear, note it as a question.
```

## Quick Expert Templates

Save these for reuse:

**Security Expert:**
```markdown
You are an expert in Information Security.
Focus: threat modeling, access control, defense in depth.
```

**UX Expert:**
```markdown
You are an expert in User Experience.
Focus: clarity, accessibility, error handling, user feedback.
```

**Ethics Expert:**
```markdown
You are an expert in Ethics.
Focus: fairness, autonomy, consent, power dynamics.
```

## Next Steps

- Run multiple experts on your next project
- Note which experts catch which issues
- [Custom Personas](04-details/custom-personas.md) - Create domain-specific experts
