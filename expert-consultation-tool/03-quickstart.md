# Expert Consultation Tool: Quickstart

Run your first automated consultation in 10 minutes.

## What You'll Build

A simple consultation that runs your spec through 3 experts on 2 models.

## Step 1: Create Your Spec

Save as `my-spec.md`:

```markdown
# Feature: User Authentication

## Overview
Add login/logout functionality to the web app.

## Requirements
- Email + password authentication
- Session-based (cookie)
- Password reset via email
- Rate limiting on login attempts

## Technical Approach
- PostgreSQL for user storage
- bcrypt for password hashing
- Express session middleware
```

## Step 2: Define Expert Prompts

Create `experts/security.md`:
```markdown
You are an expert in Information Security.

Review this specification:
---
{SPEC}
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

Create `experts/engineering.md`:
```markdown
You are an expert in Software Engineering.

Review this specification:
---
{SPEC}
---

Focus on:
- Code quality and maintainability
- Testing requirements
- Technical debt risks

Provide:
1. STRENGTHS: What works well (2-4 points)
2. CONCERNS: Problems or risks (2-4 points)
3. RECOMMENDATIONS: Specific improvements (2-4 points)
```

Create `experts/ux.md`:
```markdown
You are an expert in User Experience.

Review this specification:
---
{SPEC}
---

Focus on:
- Clarity of user flows
- Error handling and feedback
- Accessibility

Provide:
1. STRENGTHS: What works well (2-4 points)
2. CONCERNS: Problems or risks (2-4 points)
3. RECOMMENDATIONS: Specific improvements (2-4 points)
```

## Step 3: Create Consultation Script

Save as `consult.sh`:

```bash
#!/bin/bash

SPEC_FILE=$1
OUTPUT_DIR="consultation-results"

mkdir -p "$OUTPUT_DIR"

SPEC=$(cat "$SPEC_FILE")

# Models to use
MODELS=("llama3.1:8b" "mistral:7b")

# Experts to consult
EXPERTS=("security" "engineering" "ux")

for expert in "${EXPERTS[@]}"; do
    for model in "${MODELS[@]}"; do
        echo "Consulting $expert expert via $model..."

        # Build prompt
        PROMPT=$(cat "experts/${expert}.md" | sed "s|{SPEC}|$SPEC|g")

        # Determine host (adjust for your setup)
        HOST="192.168.0.11"

        # Run consultation
        RESPONSE=$(curl -s "http://$HOST:11434/api/generate" \
            -d "{\"model\": \"$model\", \"prompt\": $(echo "$PROMPT" | jq -Rs .), \"stream\": false}" \
            | jq -r '.response')

        # Save result
        echo "# $expert Expert ($model)" > "$OUTPUT_DIR/${expert}_${model}.md"
        echo "" >> "$OUTPUT_DIR/${expert}_${model}.md"
        echo "$RESPONSE" >> "$OUTPUT_DIR/${expert}_${model}.md"

        echo "  Saved to $OUTPUT_DIR/${expert}_${model}.md"
    done
done

echo ""
echo "Consultation complete. Results in $OUTPUT_DIR/"
```

## Step 4: Run the Consultation

```bash
chmod +x consult.sh
./consult.sh my-spec.md
```

## Step 5: Review Results

You now have 6 files:
```
consultation-results/
├── security_llama3.1:8b.md
├── security_mistral:7b.md
├── engineering_llama3.1:8b.md
├── engineering_mistral:7b.md
├── ux_llama3.1:8b.md
└── ux_mistral:7b.md
```

Each contains expert feedback from that model's perspective.

## Step 6: Synthesize (Manual)

Create `consultation-results/synthesis.md`:

```markdown
# Consultation Synthesis

## Common Themes

### Security Concerns (both models agreed)
- [ ] No mention of CSRF protection
- [ ] Password complexity requirements missing
- [ ] Session timeout not specified

### Engineering Concerns
- [ ] No mention of database migrations
- [ ] Testing strategy undefined

### UX Concerns
- [ ] Password reset flow needs detail
- [ ] Error messages not specified

## Disagreements
- mistral raised XSS concerns, llama3.1 didn't mention it
  → Add XSS mitigation to spec

## Action Items
1. Add CSRF protection to requirements
2. Specify password complexity rules
3. Add session timeout configuration
4. Define error message standards
```

## Next Steps

- Automate the synthesis step
- Add more experts
- [Building Your Own](04-details/building-your-own.md) - Full Python implementation
