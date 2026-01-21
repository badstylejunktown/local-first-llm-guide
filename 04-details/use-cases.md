# Use Cases

**← [Back to Components](../02-components.md)** | **[Index](../README.md)**

---

## What Can You Actually Do With This?

---

## Writing Assistance

**Draft emails, documents, blog posts**
```
>>> Help me write a professional email declining a meeting invitation
```

**Editing and feedback**
```
>>> Here's my essay draft. What could be clearer? [paste essay]
```

**Brainstorming**
```
>>> Give me 10 title ideas for a blog post about home automation
```

---

## Coding Help

**Explain code**
```
>>> What does this function do? [paste code]
```

**Write code**
```
>>> Write a Python script that renames all files in a directory to lowercase
```

**Debug**
```
>>> This code gives an error. What's wrong? [paste code + error]
```

**Convert between languages**
```
>>> Convert this Python to JavaScript: [paste code]
```

---

## Learning

**Explain concepts**
```
>>> Explain Docker containers like I'm 10 years old
```

**Study aid**
```
>>> Quiz me on the causes of World War I
```

**Summarize**
```
>>> Summarize this article in 3 bullet points: [paste article]
```

---

## Private Data Processing

**Analyze documents you don't want to upload to cloud**
- Financial statements
- Medical records
- Legal documents
- Personal journals

**Process sensitive business data**
- Customer information
- Internal reports
- Competitive analysis

---

## Creative

**Story ideas**
```
>>> Write a short story opening about a librarian who discovers a book that writes itself
```

**Roleplaying / worldbuilding**
```
>>> You are a medieval blacksmith. I'm an adventurer seeking a custom weapon. What do you offer?
```

**Game design**
```
>>> Design a simple card game with 20 unique cards
```

---

## Automation

**With the API, you can:**
- Auto-summarize documents as they arrive
- Generate commit messages from diffs
- Create meeting notes from transcripts
- Build chatbots for your projects

```python
import requests

response = requests.post('http://localhost:11434/api/generate', json={
    'model': 'llama3.1',
    'prompt': 'Summarize: ' + document_text,
    'stream': False
})
summary = response.json()['response']
```

---

## What It's NOT Good For

- **Real-time information** (no internet access)
- **Factual accuracy** (can hallucinate)
- **Math** (calculators are better)
- **Long documents** (context limits)

Always verify important facts. Treat it as a smart assistant, not an oracle.

---

## The Meta Use Case

**Learning how AI works by using it.**

The more you use local LLMs, the better you understand:
- What they're actually doing
- Where they succeed and fail
- How to prompt effectively
- Why certain things work

This intuition is valuable regardless of whether you use local or cloud AI.

---

**Related:** [Models](models.md) | [Getting Started](../03-quickstart.md)
