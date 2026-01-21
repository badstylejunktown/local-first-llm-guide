# Get Running in 10 Minutes

**← [Back to Components](02-components.md)** | **[Index](README.md)**

---

## Prerequisites

- A computer (Mac, Linux, or Windows)
- ~10GB free disk space
- Internet (for download only)

---

## Step 1: Install Ollama (2 minutes)

### Mac or Linux
```bash
curl -fsSL https://ollama.ai/install.sh | sh
```

### Windows
Download from [ollama.ai](https://ollama.ai/download)

### Verify it worked
```bash
ollama --version
```
Should show a version number.

---

## Step 2: Pull a Model (5 minutes)

```bash
ollama pull llama3.1:8b
```

This downloads ~5GB. Wait for it.

```
pulling manifest
pulling 8eeb52dfb3bb... 100% ▕████████████████▏ 4.7 GB
...
success
```

---

## Step 3: Talk to It (30 seconds)

```bash
ollama run llama3.1
```

You'll see:
```
>>>
```

Type anything:
```
>>> What is the capital of France?

The capital of France is Paris.

>>>
```

**You're running local AI.**

Type `/bye` to exit.

---

## Step 4: Try Some Things (rest of your life)

### Ask it to explain something
```
>>> Explain quantum computing like I'm 12
```

### Get help with code
```
>>> Write a Python function that checks if a number is prime
```

### Have it write something
```
>>> Write a haiku about debugging code
```

### Think through a problem
```
>>> I need to organize my garage. What's a good approach?
```

---

## What Just Happened?

1. Ollama started a local server (localhost:11434)
2. It loaded the llama3.1 model into memory
3. Your prompt went to the model (never leaving your machine)
4. The model generated a response
5. You saw it stream back

**Nothing was sent to the cloud. Check your network monitor if you don't believe me.**

---

## Next Steps

**Try another model:**
```bash
ollama run mistral
```
(Downloads on first run)

**See what models are available:**
```bash
ollama list
```

**See what's running:**
```bash
ollama ps
```

**Stop Ollama:**
```bash
ollama stop
```

---

## Want a Pretty Interface?

**Open WebUI** gives you a ChatGPT-like experience:

```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

Then visit http://localhost:3000

(Requires Docker. Skip this if you just want terminal.)

---

## Troubleshooting

**"ollama: command not found"**
- Restart your terminal, or
- Add to PATH: `export PATH=$PATH:/usr/local/bin`

**Model runs slowly**
- Normal on CPU-only machines
- Consider smaller model: `ollama run phi3`
- GPU helps dramatically

**Out of memory**
- Try smaller model
- Close other applications
- Check [hardware guide](04-details/hardware.md)

---

## You Did It

You're running AI locally. Everything from here is optimization.

**Want to go deeper?** Check the [details →](04-details/)

---

**Deep Dives:** [Ollama](04-details/ollama.md) | [Models](04-details/models.md) | [Hardware](04-details/hardware.md) | [Use Cases](04-details/use-cases.md)
