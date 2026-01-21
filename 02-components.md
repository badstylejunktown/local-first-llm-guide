# The Components

**← [Back to Overview](01-overview.md)** | **[Index](README.md)**

---

## The Four Pieces

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Hardware   │ →  │    Ollama    │ →  │    Model     │ →  │  Interface   │
│              │    │              │    │              │    │              │
│ Your machine │    │ Model runner │    │  AI brain    │    │ How you talk │
│ (GPU helps)  │    │ (free app)   │    │ (download)   │    │ to it        │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
```

---

## 1. Hardware (Your Computer)

**Minimum:** Any modern computer
**Better:** Computer with a dedicated GPU (graphics card)
**Best:** Gaming PC or workstation with NVIDIA GPU

Why GPU matters: AI models do math. GPUs do math really fast. A $300 graphics card can be 10-50x faster than your CPU alone.

**Can you start without a GPU?** Yes, just slower. Try it and upgrade if you like it.

→ [Hardware deep dive](04-details/hardware.md)

---

## 2. Ollama (The Model Runner)

**What it is:** Free app that makes running AI models stupid simple.
**What it does:** Downloads models, runs them, gives you an interface.
**Why this one:** It's the easiest. Others exist, but start here.

One command to install. One command to run a model. Done.

```bash
# Install (macOS/Linux)
curl -fsSL https://ollama.ai/install.sh | sh

# Run a model
ollama run llama3.1
```

That's it. You're talking to a local AI.

→ [Ollama deep dive](04-details/ollama.md)

---

## 3. Models (The AI Brains)

**What they are:** The actual intelligence. Downloaded files (2-50GB).
**Popular choices:**

| Model | Size | Good For |
|-------|------|----------|
| llama3.1:8b | ~5GB | General chat, coding help, writing |
| mistral:7b | ~4GB | Fast responses, good reasoning |
| deepseek-coder | ~4GB | Code generation specifically |
| phi3 | ~2GB | Tiny but capable, runs anywhere |

You can have multiple. Swap between them. Try different ones for different tasks.

→ [Models deep dive](04-details/models.md)

---

## 4. Interface (How You Talk To It)

**Options:**
- **Terminal** - Just type `ollama run llama3.1` and chat
- **Web UI** - Open WebUI gives you a ChatGPT-like interface
- **Code** - API for building your own tools
- **Integrations** - Connect to note-taking apps, editors, etc.

Start with terminal. Add fancy interfaces later if you want.

---

## How They Connect

```
You type a question
        ↓
Terminal/Web UI sends it to Ollama (localhost:11434)
        ↓
Ollama loads the model into GPU memory
        ↓
Model processes your question
        ↓
Model generates response token by token
        ↓
Ollama streams it back to your interface
        ↓
You see the response appear
```

All of this happens on your machine. No internet required after initial download.

---

## Which Matters Most?

1. **Ollama** - Makes everything else work. Install this first.
2. **Model** - Determines capability. Start with llama3.1:8b.
3. **Hardware** - Determines speed. Use what you have, upgrade later.
4. **Interface** - Terminal is fine. Pretty UIs are nice-to-have.

---

**Ready?** [Get Running in 10 Minutes →](03-quickstart.md)
