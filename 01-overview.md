# What Is Local-First AI?

**← [Back to Index](README.md)**

---

## The One-Sentence Version

Run AI on your computer instead of someone else's.

---

## The Slightly Longer Version

When you use ChatGPT, Claude, or Gemini, your prompts travel to massive data centers. Those companies see what you type. They might train on it. You're renting their computers.

**Local-first AI** means running the models yourself. On your hardware. Your prompts never leave your house.

---

## Why Would Anyone Do This?

### Privacy
Your conversations stay on your machine. Period.

- Draft sensitive documents without cloud exposure
- Process private data (health, financial, personal)
- Think out loud without wondering who's listening

### Control
Your hardware. Your rules.

- No content policies deciding what you can't ask
- No "we've updated our terms of service"
- Works when the internet doesn't

### Learning
See how the sausage is made.

- Understand what "a model" actually is
- Experiment without API costs
- Build intuition about AI capabilities and limits

### Cost
Pay once (hardware), use forever.

- No subscriptions
- No per-token fees
- Run unlimited queries

---

## What's the Tradeoff?

**Cloud models are bigger.** GPT-4 has hundreds of billions of parameters. Models that fit on consumer hardware have 7-70 billion. Smaller models are less capable (but often surprisingly good).

**You need decent hardware.** A modern gaming GPU makes this fun. An old laptop makes it painful. More on this in [hardware details](04-details/hardware.md).

**Setup isn't zero.** Budget 30 minutes for first-time setup. After that, it's "just works."

---

## The Tech Stack (Simple Version)

```
┌─────────────────────────────────────┐
│           Your Computer             │
│                                     │
│   ┌─────────────────────────────┐   │
│   │    Ollama (Model Runner)    │   │
│   │                             │   │
│   │  ┌─────────────────────┐    │   │
│   │  │  Model (llama, etc) │    │   │
│   │  └─────────────────────┘    │   │
│   └─────────────────────────────┘   │
│                                     │
│   You talk to Ollama.               │
│   Ollama runs the model.            │
│   Model generates response.         │
│   Nothing leaves your machine.      │
└─────────────────────────────────────┘
```

**Ollama** = The thing that makes it easy to run models.
**Model** = The actual AI brain (you download these).

That's it. Two concepts. Let's [see the parts →](02-components.md)

---

**Next:** [The Components](02-components.md) | **Quick path:** [Get Running in 10 min](03-quickstart.md)
