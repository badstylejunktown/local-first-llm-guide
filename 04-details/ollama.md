# Ollama Deep Dive

**← [Back to Components](../02-components.md)** | **[Index](../README.md)**

---

## What Is Ollama?

Ollama is a tool that makes running LLMs locally simple. Think of it as "Docker for AI models."

**Without Ollama:** Download model weights, install Python, configure CUDA, write loading code, manage memory...
**With Ollama:** `ollama run llama3.1`

---

## How It Works

```
┌─────────────────────────────────────────────┐
│                  Ollama                      │
│                                             │
│  ┌─────────────┐     ┌─────────────────┐   │
│  │   Server    │ ←── │   CLI / API     │   │
│  │ (port 11434)│     │                 │   │
│  └─────────────┘     └─────────────────┘   │
│         │                                   │
│         ↓                                   │
│  ┌─────────────┐                           │
│  │   Model     │ ← Loaded into GPU/RAM     │
│  │   Runner    │                           │
│  └─────────────┘                           │
│                                             │
└─────────────────────────────────────────────┘
```

1. Ollama runs a local server on port 11434
2. CLI or API sends requests to the server
3. Server loads the model and runs inference
4. Response streams back

---

## Essential Commands

```bash
# Run a model interactively
ollama run llama3.1

# Pull a model without running
ollama pull mistral

# List downloaded models
ollama list

# See what's currently running
ollama ps

# Stop a running model
ollama stop llama3.1

# Remove a model
ollama rm llama3.1

# Show model details
ollama show llama3.1
```

---

## The API

Ollama exposes a REST API at `http://localhost:11434`

```bash
# Generate a completion
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.1",
  "prompt": "Why is the sky blue?"
}'

# Chat format
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.1",
  "messages": [{"role": "user", "content": "Hello!"}]
}'

# List models
curl http://localhost:11434/api/tags
```

This is how other tools (Open WebUI, scripts, etc.) talk to Ollama.

---

## Modelfile (Custom Models)

You can customize models with a Modelfile:

```dockerfile
FROM llama3.1

# Set system prompt
SYSTEM You are a helpful coding assistant.

# Adjust parameters
PARAMETER temperature 0.7
PARAMETER num_ctx 4096
```

Create it:
```bash
ollama create my-coder -f Modelfile
ollama run my-coder
```

---

## Where Things Live

```
~/.ollama/
├── models/          # Downloaded model files
│   └── blobs/       # The actual weights
└── history          # Chat history (if enabled)
```

---

## Configuration

Environment variables:
```bash
OLLAMA_HOST=0.0.0.0:11434  # Listen on all interfaces
OLLAMA_MODELS=/path/to/models  # Custom model location
OLLAMA_NUM_PARALLEL=2  # Concurrent requests
```

---

## Troubleshooting

**"model not found"** → Run `ollama pull <model>` first

**Slow responses** → Check `ollama ps` to see if model is loaded. First query loads the model.

**Out of memory** → Try smaller model, or set `OLLAMA_NUM_PARALLEL=1`

**Can't connect** → Is Ollama running? Check `systemctl status ollama` or start with `ollama serve`

---

**Related:** [Models](models.md) | [Hardware](hardware.md)
