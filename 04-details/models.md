# Models Deep Dive

**← [Back to Components](../02-components.md)** | **[Index](../README.md)**

---

## What Is a Model?

A model is a file containing billions of numbers (parameters/weights) that represent learned patterns from training data. When you "run" a model, you're doing math on those numbers to generate responses.

**Bigger model = more parameters = more capability = more resources needed**

---

## Model Sizes Explained

Models are often named with their parameter count:

| Name | Parameters | RAM Needed | Quality |
|------|------------|------------|---------|
| phi3 | 3.8B | ~3GB | Surprisingly good for size |
| llama3.1:8b | 8B | ~5GB | Great general purpose |
| mistral:7b | 7B | ~4GB | Fast, good reasoning |
| llama3.1:70b | 70B | ~40GB | Excellent, needs beefy hardware |

**Rule of thumb:** You need roughly 1GB of VRAM per billion parameters (quantized).

---

## Quantization

Models are compressed to fit on consumer hardware. Common formats:

- **Q4_0** - Smallest, fastest, some quality loss
- **Q4_K_M** - Good balance (most common)
- **Q5_K_M** - Higher quality, larger
- **Q8_0** - Highest quality, largest
- **F16** - Full precision (huge, usually unnecessary)

When you run `ollama pull llama3.1`, you get a quantized version that fits reasonable hardware.

---

## Popular Models

### General Purpose
```bash
ollama pull llama3.1      # Meta's latest, excellent all-around
ollama pull mistral       # Fast, good reasoning
ollama pull gemma2        # Google's, good for chat
```

### Coding
```bash
ollama pull deepseek-coder  # Code-focused
ollama pull codellama       # Meta's code model
ollama pull starcoder2      # Good for multiple languages
```

### Small/Fast
```bash
ollama pull phi3           # Microsoft's tiny powerhouse
ollama pull tinyllama      # Very small, very fast
```

### Specialized
```bash
ollama pull llava          # Vision (can see images)
ollama pull whisper        # Audio transcription
```

---

## How to Choose

**Just chatting?** → `llama3.1:8b` or `mistral`

**Writing code?** → `deepseek-coder` or `codellama`

**Slow hardware?** → `phi3` or `tinyllama`

**Need the best?** → `llama3.1:70b` (if you have the hardware)

**Not sure?** → Start with `llama3.1:8b`. It's the Honda Civic of LLMs.

---

## Model Behavior

Different models have different "personalities":

- **llama3.1** - Helpful, follows instructions well, good at reasoning
- **mistral** - Concise, sometimes more willing to engage edge cases
- **deepseek-coder** - Very literal, code-focused, less chatty
- **phi3** - Punches above its weight, occasionally weird

Try a few and see what fits your vibe.

---

## Where to Find Models

**Ollama Library:** [ollama.ai/library](https://ollama.ai/library)
- Curated, tested, ready to run

**Hugging Face:** [huggingface.co](https://huggingface.co)
- Largest collection, may need conversion

---

## Model Files Location

```bash
# See where models are stored
ls ~/.ollama/models/

# Check model size
ollama show llama3.1 --modelfile
```

---

**Related:** [Ollama](ollama.md) | [Hardware](hardware.md)
