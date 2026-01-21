# Expert Personas: Overview

## The Problem

You ask an LLM to "review your code" and get vague, generic feedback. The model tries to be helpful about everything and ends up being helpful about nothing.

## The Solution

**Expert personas** give the LLM a specific viewpoint:

```
"You are an expert in Information Security. Review this code
for threat modeling, access control, and attack surfaces."
```

Now the model focuses. It looks for security issues specifically. It uses security terminology. It thinks like a security reviewer.

## Why This Works

LLMs contain knowledge from many domains. By assigning a persona, you:

1. **Activate relevant knowledge** - The model draws on security concepts, not general programming tips
2. **Focus attention** - It looks for security issues, not style issues
3. **Set vocabulary** - Responses use domain-appropriate language
4. **Establish standards** - It applies domain-specific criteria

## The Expert Matrix

We've defined 16 expert domains covering:

| Category | Domains |
|----------|---------|
| Technical | Software Engineering, Information Architecture, Systems Thinking |
| Security | Information Security, Privacy, Risk Management |
| Human | User Experience, Organizational Psychology |
| Process | Governance, Engineering Management, Quality Assurance |
| Knowledge | Knowledge Management, Archival Science, Epistemology |
| Strategy | Strategic Planning, Ethics |

## One Spec, Many Reviews

Run the same document through multiple experts:

```
Spec → Ethics Expert → "Privacy concerns in section 3..."
Spec → Security Expert → "Attack surface in the API..."
Spec → UX Expert → "User flow is confusing at step 4..."
```

Each expert catches what the others miss.

## Next Steps

- [Components](02-components.md) - See all 16 expert domains
- [Quickstart](03-quickstart.md) - Run your first expert review
