# LLM Stack Config: Quickstart

Set up a multi-model stack in 10 minutes.

## Prerequisites

- Ollama installed on at least one machine
- Network access between machines (if multi-machine)
- At least one model pulled

## Step 1: Inventory Your Hardware

List what you have:

```
Machine A: 192.168.0.11
  - GPU: RTX 2070 (8GB VRAM)
  - Can run: 7B models comfortably

Machine B: 192.168.0.12
  - GPU: RTX 4060 (8GB VRAM)
  - Can run: 7B models, some 13B quantized
```

## Step 2: Install Models

On Machine A:
```bash
ollama pull llama3.1:8b
ollama pull mistral:7b
ollama pull neural-chat:7b
```

On Machine B:
```bash
ollama pull deepseek-coder:6.7b
```

## Step 3: Enable Network Access

By default, Ollama only listens on localhost. Enable network access:

**Linux (systemd):**
```bash
sudo systemctl edit ollama

# Add:
[Service]
Environment="OLLAMA_HOST=0.0.0.0"

sudo systemctl restart ollama
```

**Or set environment variable:**
```bash
export OLLAMA_HOST=0.0.0.0
ollama serve
```

## Step 4: Test Connectivity

From your client machine:
```bash
# Test Machine A
curl http://192.168.0.11:11434/api/tags

# Test Machine B
curl http://192.168.0.12:11434/api/tags
```

Should return list of available models.

## Step 5: Create Your Registry

Create `models.json`:

```json
{
  "models": {
    "llama3.1:8b": {
      "host": "192.168.0.11",
      "port": 11434,
      "style": "structured",
      "best_for": ["general", "ethics", "governance"]
    },
    "mistral:7b": {
      "host": "192.168.0.11",
      "port": 11434,
      "style": "conversational",
      "best_for": ["analysis", "risk", "strategy"]
    },
    "neural-chat:7b": {
      "host": "192.168.0.11",
      "port": 11434,
      "style": "chat",
      "best_for": ["ux", "communication"]
    },
    "deepseek-coder:6.7b": {
      "host": "192.168.0.12",
      "port": 11434,
      "style": "technical",
      "best_for": ["code", "engineering"]
    }
  }
}
```

## Step 6: Simple Routing Script

Create `ask.sh`:

```bash
#!/bin/bash

MODEL=${1:-llama3.1:8b}
HOST=$(jq -r ".models.\"$MODEL\".host" models.json)
PORT=$(jq -r ".models.\"$MODEL\".port" models.json)

curl -s "http://$HOST:$PORT/api/generate" \
  -d "{\"model\": \"$MODEL\", \"prompt\": \"$2\", \"stream\": false}" \
  | jq -r '.response'
```

Usage:
```bash
./ask.sh llama3.1:8b "Explain recursion"
./ask.sh deepseek-coder:6.7b "Review this code: ..."
```

## Step 7: Test the Stack

Run same question through multiple models:

```bash
QUESTION="What makes good API design?"

echo "=== llama3.1 ==="
./ask.sh llama3.1:8b "$QUESTION"

echo "=== mistral ==="
./ask.sh mistral:7b "$QUESTION"

echo "=== deepseek ==="
./ask.sh deepseek-coder:6.7b "$QUESTION"
```

Compare the responses. Note which model gives the best answer for this question type.

## Common Issues

**Connection refused:**
- Check Ollama is running: `systemctl status ollama`
- Check OLLAMA_HOST is set to 0.0.0.0
- Check firewall allows port 11434

**Model not found:**
- Run `ollama list` on the target machine
- Pull the model if missing

**Timeout:**
- Model might be loading (first request is slow)
- Check GPU memory isn't exhausted

## Next Steps

- [Routing Strategies](04-details/routing-strategies.md) - Automatic model selection
- [Load Balancing](04-details/load-balancing.md) - Distribute requests
