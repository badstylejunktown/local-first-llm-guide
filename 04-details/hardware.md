# Hardware Deep Dive

**← [Back to Components](../02-components.md)** | **[Index](../README.md)**

---

## The Short Version

- **Minimum:** Any modern computer (will be slow)
- **Good:** Computer with 16GB RAM and a dedicated GPU
- **Great:** NVIDIA GPU with 8GB+ VRAM
- **Overkill:** Multiple GPUs, 24GB+ VRAM (but fun)

---

## Why GPU Matters

LLMs are matrix multiplication. GPUs are designed for matrix multiplication (originally for graphics, which is also matrix multiplication).

| Hardware | llama3.1:8b Speed |
|----------|-------------------|
| CPU only (decent) | ~5 tokens/sec |
| NVIDIA RTX 3060 (12GB) | ~30 tokens/sec |
| NVIDIA RTX 4090 (24GB) | ~100 tokens/sec |
| Apple M2 Pro | ~20 tokens/sec |

**Tokens/sec** = How fast it generates. 30+ feels conversational. <10 feels slow.

---

## NVIDIA vs AMD vs Apple

### NVIDIA (Best support)
- CUDA is well-supported everywhere
- Most documentation assumes NVIDIA
- RTX 3060 12GB is great value entry point

### AMD (Improving)
- ROCm support getting better
- Works but may need more setup
- Good if you already have one

### Apple Silicon (Surprisingly good)
- M1/M2/M3 have unified memory (CPU and GPU share RAM)
- A M2 Mac with 32GB can run 70B models
- Great experience on modern Macs

### Intel (CPU only mostly)
- Will work, will be slow
- Fine for experimenting

---

## VRAM Requirements

The model needs to fit in GPU memory (VRAM):

| Model Size | Minimum VRAM |
|------------|--------------|
| 7B quantized | 6GB |
| 13B quantized | 10GB |
| 34B quantized | 20GB |
| 70B quantized | 40GB+ |

**Don't have enough VRAM?** The model will spill to RAM and slow down, but still work.

---

## RAM Requirements

System RAM matters when:
- Model doesn't fully fit in VRAM
- Running CPU-only
- Running multiple models

**16GB RAM** = Comfortable for 7B-13B models
**32GB RAM** = Can handle larger models
**64GB+ RAM** = For the ambitious

---

## Budget Recommendations

### Already Have a Gaming PC (~$0)
Use what you have. If you have an NVIDIA GPU with 8GB+ VRAM, you're set.

### Budget Build (~$300-500)
- Used NVIDIA RTX 3060 12GB (~$200-250)
- Any decent CPU
- 16GB RAM

### Sweet Spot (~$800-1200)
- NVIDIA RTX 4060 Ti 16GB or RTX 3090 (used)
- 32GB RAM
- Fast SSD

### Money Is No Object
- RTX 4090 or multiple GPUs
- 64GB+ RAM
- Run anything

---

## Laptop Considerations

**Gaming laptops** with NVIDIA GPUs work great.

**MacBooks** with M1/M2/M3 work surprisingly well.

**Regular laptops** will work but slowly (CPU only).

Heat is a factor - sustained inference gets warm.

---

## Check Your Hardware

```bash
# NVIDIA GPU info
nvidia-smi

# System RAM
free -h

# CPU info
lscpu
```

On Mac:
```bash
# System info
system_profiler SPHardwareDataType
```

---

## Optimization Tips

1. **Close other GPU apps** (games, video editing) when running LLMs
2. **Use quantized models** (Q4_K_M is the sweet spot)
3. **Match model to VRAM** - slightly under is fine, way over is slow
4. **SSD matters** - Model loading is faster from SSD
5. **Don't run multiple models** unless you have resources

---

**Related:** [Ollama](ollama.md) | [Models](models.md)
