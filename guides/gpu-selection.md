# GPU Selection Guide for Local LLM Inference

> Choosing the right GPU is the single most important hardware decision for running LLMs locally. This guide helps you pick the best GPU based on your budget, workload, and model size.

---

## Table of Contents

- [Key GPU Specs for LLMs](#key-gpu-specs-for-llms)
- [GPU Recommendations by Budget](#gpu-recommendations-by-budget)
- [NVIDIA Consumer GPUs](#nvidia-consumer-gpus)
- [NVIDIA Professional GPUs](#nvidia-professional-gpus)
- [Apple Silicon](#apple-silicon)
- [AMD GPUs](#amd-gpus)
- [Multi-GPU Setups](#multi-gpu-setups)
- [Cloud vs Local](#cloud-vs-local)
- [Model Size vs GPU VRAM](#model-size-vs-gpu-vram)
- [Benchmark Database](#benchmark-database)
- [Buying Decision Flowchart](#buying-decision-flowchart)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## Key GPU Specs for LLMs

### What Matters Most (Ranked)

1. **VRAM (Video Memory)** — Determines which models you can run
2. **Memory Bandwidth** — Determines how fast tokens are generated
3. **Compute (CUDA Cores / TFLOPS)** — Determines prompt processing speed
4. **PCIe Generation** — Matters for CPU↔GPU data transfer (less critical)

### Why VRAM is King

For LLM inference, each parameter needs memory:
- **FP16:** 2 bytes per parameter
- **INT8:** 1 byte per parameter
- **INT4 (Q4_K_M):** ~0.56 bytes per parameter

| Model | FP16 | INT8 | Q4_K_M |
|-------|------|------|--------|
| 1B | 2 GB | 1 GB | 0.7 GB |
| 3B | 6 GB | 3 GB | 2 GB |
| 7B | 14 GB | 7 GB | 4.5 GB |
| 13B | 26 GB | 13 GB | 7.5 GB |
| 34B | 68 GB | 34 GB | 20 GB |
| 70B | 140 GB | 70 GB | 40 GB |

> **Rule:** The entire model must fit in VRAM for GPU inference. Add 1-3 GB overhead for KV cache and runtime.

### Memory Bandwidth = Token Speed

Token generation is memory-bandwidth-bound. Higher bandwidth = faster tokens/sec.

| GPU | Memory Bandwidth | Relative Speed |
|-----|-----------------|----------------|
| RTX 4090 | 1,008 GB/s | Fastest consumer |
| RTX 4080 Super | 736 GB/s | Fast |
| RTX 3090 | 936 GB/s | Fast (previous gen) |
| RTX 4070 Ti Super | 672 GB/s | Good |
| RTX 4060 Ti 16GB | 288 GB/s | Moderate |
| A100 80GB | 2,039 GB/s | Data center |
| H100 80GB | 3,350 GB/s | Data center king |

---

## GPU Recommendations by Budget

### Budget Tier (Under $400)

| GPU | VRAM | Price (used) | Best For |
|-----|------|-------------|----------|
| **RTX 3060 12GB** | 12 GB | ~$200 | Best budget option |
| **RTX 4060 8GB** | 8 GB | ~$280 | New gen, small models |
| **RTX 3060 Ti** | 8 GB | ~$220 | Better compute, less VRAM |

**Best value: RTX 3060 12GB** — 12 GB VRAM handles 7B Q4 models comfortably.

### Mid-Range Tier ($400-$800)

| GPU | VRAM | Price (new) | Best For |
|-----|------|------------|----------|
| **RTX 4070 Ti Super** | 16 GB | ~$800 | Best mid-range |
| **RTX 4060 Ti 16GB** | 16 GB | ~$450 | Budget 16GB option |
| **RTX 3090** | 24 GB | ~$600 (used) | Best VRAM/price |

**Best value: RTX 3090 (used)** — 24 GB VRAM matches the 4090 at 1/3 the price.

### High-End Tier ($800-$2000)

| GPU | VRAM | Price (new) | Best For |
|-----|------|------------|----------|
| **RTX 4090** | 24 GB | ~$1,600 | Fastest consumer GPU |
| **RTX 5090** | 32 GB | ~$2,000 | Latest, most VRAM |

**Best: RTX 4090** — Unmatched consumer performance.

### Professional Tier ($2000+)

| GPU | VRAM | Price | Best For |
|-----|------|-------|----------|
| **RTX 6000 Ada** | 48 GB | ~$6,800 | Large models single GPU |
| **A100 80GB** | 80 GB | ~$10,000 | 70B models |
| **H100 80GB** | 80 GB | ~$25,000 | Maximum throughput |
| **H200 141GB** | 141 GB | ~$30,000 | Largest models |

---

## NVIDIA Consumer GPUs

### Detailed Comparison

| GPU | VRAM | BW (GB/s) | FP16 TFLOPS | Power | Price |
|-----|------|-----------|-------------|-------|-------|
| RTX 4090 | 24 GB | 1,008 | 82.6 | 450W | $1,599 |
| RTX 4080 Super | 16 GB | 736 | 52.4 | 320W | $999 |
| RTX 4070 Ti Super | 16 GB | 672 | 44.1 | 285W | $799 |
| RTX 4070 Super | 12 GB | 504 | 35.5 | 220W | $599 |
| RTX 4060 Ti 16GB | 16 GB | 288 | 22.1 | 165W | $449 |
| RTX 4060 Ti 8GB | 8 GB | 288 | 22.1 | 160W | $399 |
| RTX 4060 | 8 GB | 272 | 15.1 | 115W | $299 |
| RTX 3090 | 24 GB | 936 | 35.6 | 350W | ~$600 used |
| RTX 3090 Ti | 24 GB | 1,008 | 40.0 | 450W | ~$700 used |
| RTX 3060 12GB | 12 GB | 360 | 12.7 | 170W | ~$200 used |

### What Can You Run?

| GPU | Q4_K_M Max | Practical Sweet Spot |
|-----|------------|---------------------|
| RTX 4090 (24GB) | 34B | 7B-13B fast, 70B Q4 slow |
| RTX 4080 (16GB) | 13B | 7B fast |
| RTX 4070 Ti Super (16GB) | 13B | 7B fast |
| RTX 4060 Ti 16GB | 13B | 7B fast |
| RTX 4060 (8GB) | 7B | 3B fast |
| RTX 3060 12GB | 7B | 3B-7B |
| RTX 3090 (24GB) | 34B | 7B-13B fast |

---

## NVIDIA Professional GPUs

| GPU | VRAM | BW (GB/s) | FP16 TFLOPS | ECC | Price |
|-----|------|-----------|-------------|-----|-------|
| RTX 6000 Ada | 48 GB | 960 | 91.1 | Yes | $6,800 |
| RTX A6000 | 48 GB | 768 | 38.7 | Yes | ~$3,500 used |
| L40S | 48 GB | 864 | 73.4 | Yes | ~$7,000 |
| A100 40GB | 40 GB | 1,555 | 312* | Yes | ~$5,000 used |
| A100 80GB | 80 GB | 2,039 | 312* | Yes | ~$10,000 |
| H100 80GB | 80 GB | 3,350 | 989* | Yes | ~$25,000 |
| H200 141GB | 141 GB | 4,800 | 989* | Yes | ~$30,000 |

*With sparsity

### When to Choose Professional GPUs

- **A100 80GB:** Need to run 70B models on a single GPU with FP16
- **H100:** Maximum throughput for production serving (vLLM)
- **L40S:** Good balance of price and VRAM for inference
- **RTX 6000 Ada:** 48 GB VRAM, professional driver support

---

## Apple Silicon

### Unified Memory Advantage

Apple Silicon uses **unified memory** — GPU and CPU share the same RAM. This means:
- No VRAM limitation — model size limited by total RAM
- Slightly lower bandwidth than discrete GPUs
- Very power efficient

### Apple Silicon Comparison

| Chip | Memory | BW (GB/s) | FP16 TFLOPS | Best Model Size |
|------|--------|-----------|-------------|-----------------|
| M2 | 8/16/24 GB | 100 | 5.6 | 7B Q4 |
| M2 Pro | 16/32 GB | 200 | 11.2 | 13B Q4 |
| M2 Max | 32/64/96 GB | 400 | 22.4 | 34B Q4 |
| M2 Ultra | 64/128/192 GB | 800 | 44.8 | 70B Q4 |
| M3 | 8/16/24 GB | 100 | 7.1 | 7B Q4 |
| M3 Pro | 18/36 GB | 150 | 10.7 | 13B Q4 |
| M3 Max | 36/48/64/128 GB | 400 | 28.6 | 34B Q4 |
| M4 | 16/32 GB | 120 | 8.2 | 7B Q4 |
| M4 Pro | 24/48 GB | 273 | 17.8 | 13B Q4 |
| M4 Max | 36/48/64/128 GB | 546 | 35.8 | 34B Q4 |

### Apple Silicon vs NVIDIA

| Aspect | Apple Silicon | NVIDIA |
|--------|-------------|--------|
| VRAM limit | Up to 192 GB (M2/M4 Ultra) | 24 GB (consumer), 80 GB (pro) |
| Memory bandwidth | 100-800 GB/s | 288-1,008 GB/s (consumer) |
| Tokens/sec (7B) | 35-80 tok/s | 60-160 tok/s |
| Power usage | 10-60W | 115-450W |
| Multi-model | Excellent (shared memory) | Limited by VRAM |
| Price | High (Mac ecosystem) | Lower entry point |

### When to Choose Apple Silicon

- You want to run very large models (70B+) on a single machine
- Power efficiency matters
- You're already in the Mac ecosystem
- You want quiet operation
- You need lots of unified memory (128-192 GB)

---

## AMD GPUs

### Current Support Status

| Runtime | AMD Support | Notes |
|---------|-------------|-------|
| llama.cpp | Vulkan + ROCm | Good |
| Ollama | ROCm (Linux) | Supported |
| vLLM | ROCm (experimental) | Improving |
| LM Studio | Vulkan | Supported |
| ExLlamaV2 | ROCm (partial) | Limited |

### AMD GPU Options

| GPU | VRAM | BW (GB/s) | Price | Notes |
|-----|------|-----------|-------|-------|
| RX 7900 XTX | 24 GB | 960 | ~$850 | Best consumer AMD |
| RX 7900 XT | 20 GB | 800 | ~$700 | Good VRAM |
| RX 7800 XT | 16 GB | 624 | ~$450 | Mid-range |
| RX 7600 | 8 GB | 288 | ~$250 | Budget |
| MI300X | 192 GB | 5,300 | ~$15,000 | Data center |

### AMD Recommendations

- **RX 7900 XTX** is competitive with RTX 4090 in VRAM (24 GB) at half the price
- ROCm support is improving but still behind CUDA
- Use **Vulkan backend** in llama.cpp for best compatibility
- Linux recommended for AMD (ROCm support is better)

---

## Multi-GPU Setups

### When Multi-GPU Makes Sense

- Single GPU can't fit the model (70B+)
- You need to serve multiple users (vLLM tensor parallelism)
- You want to run multiple models simultaneously

### Multi-GPU Options

| Method | How | Use Case |
|--------|-----|----------|
| **Tensor Parallelism** | Split layers across GPUs | vLLM, production serving |
| **Pipeline Parallelism** | Split model stages | Very large models |
| **Independent Models** | Each GPU runs different model | Multiple concurrent models |
| **CPU+GPU Split** | Partial offload | When model barely doesn't fit |

### Setup Tips

```bash
# Check multi-GPU setup
nvidia-smi -L

# vLLM tensor parallelism
vllm serve model --tensor-parallel-size 2

# Ollama multi-GPU (automatic)
CUDA_VISIBLE_DEVICES=0,1 ollama run llama3.1:70b

# llama.cpp multi-GPU
./llama-cli -m model.gguf -ngl 99 --split-mode layer
```

---

## Cloud vs Local

### Cost Comparison (Running 7B Models)

| Option | Setup Cost | Monthly Cost | Break-even |
|--------|-----------|-------------|------------|
| **RTX 3060 12GB (used)** | $200 | ~$10 electricity | 2 months |
| **RTX 4090** | $1,600 | ~$30 electricity | 8 months |
| **Mac Mini M4 Pro 24GB** | $1,399 | ~$5 electricity | 7 months |
| **RunPod (A100)** | $0 | ~$300-600 | Never (renting) |
| **Lambda Cloud** | $0 | ~$500-1000 | Never (renting) |

### When to Go Cloud

- Occasional use (< 20 hours/month)
- Need A100/H100 but can't purchase
- Experimenting before committing to hardware
- Need multi-GPU for very large models temporarily

### When to Go Local

- Regular daily use
- Privacy-sensitive data
- Want consistent latency
- Long-term cost savings
- Offline availability

---

## Model Size vs GPU VRAM

### Quick Reference Chart

```
VRAM    │ Can Run (Q4_K_M)          │ Ideal Models
────────┼───────────────────────────┼────────────────────
  8 GB  │ 3B-7B (tight)            │ 1B-3B fast
 12 GB  │ 7B comfortably           │ 3B-7B
 16 GB  │ 7B-13B                   │ 7B fast
 24 GB  │ 13B-34B (tight)          │ 7B-13B fast
 48 GB  │ 34B comfortably          │ 13B-34B
 80 GB  │ 70B comfortably          │ 34B-70B
141 GB  │ 70B FP16                 │ 70B fast
192 GB  │ 100B+ (M2/M4 Ultra)      │ Any open model
```

### Detailed Breakdown

| Model Size | Min VRAM (Q4) | Recommended VRAM | Example GPUs |
|------------|---------------|------------------|-------------|
| 1B | 2 GB | 4 GB | Any modern GPU |
| 3B | 3 GB | 6 GB | RTX 3060, RTX 4060 |
| 7B | 5 GB | 8 GB | RTX 3060 12GB, RTX 4060 Ti |
| 8B | 5 GB | 8 GB | RTX 3060 12GB, RTX 4060 Ti |
| 13B | 8 GB | 16 GB | RTX 4070 Ti Super, RTX 3090 |
| 34B | 20 GB | 24 GB | RTX 4090, RTX 3090 |
| 70B | 40 GB | 48 GB | A100, RTX 6000 Ada, 2x RTX 4090 |

---

## Benchmark Database

### Llama 3.2 3B Q4_K_M — Tokens/Second

| GPU | pp512 (prompt) | gen (decode) | VRAM Used |
|-----|---------------|-------------|-----------|
| RTX 4090 | 3,500 | 160 | 2.5 GB |
| RTX 4080 Super | 2,400 | 115 | 2.5 GB |
| RTX 4070 Ti Super | 2,100 | 100 | 2.5 GB |
| RTX 3090 | 2,800 | 110 | 2.5 GB |
| RTX 3060 12GB | 1,200 | 55 | 2.5 GB |
| M3 Max (48GB) | 1,800 | 80 | 2.5 GB |
| M3 Pro (18GB) | 900 | 45 | 2.5 GB |
| RX 7900 XTX | 1,800 | 85 | 2.5 GB |

### Llama 3.1 8B Q4_K_M — Tokens/Second

| GPU | pp512 (prompt) | gen (decode) | VRAM Used |
|-----|---------------|-------------|-----------|
| RTX 4090 | 2,800 | 110 | 5.5 GB |
| RTX 4080 Super | 1,800 | 75 | 5.5 GB |
| RTX 3090 | 2,200 | 70 | 5.5 GB |
| RTX 3060 12GB | 900 | 35 | 5.5 GB |
| M3 Max (48GB) | 1,400 | 52 | 5.5 GB |

### Qwen 2.5 7B Q4_K_M — Tokens/Second

| GPU | pp512 | gen | VRAM |
|-----|-------|-----|------|
| RTX 4090 | 2,600 | 105 | 5.0 GB |
| RTX 3090 | 2,000 | 65 | 5.0 GB |
| M3 Max | 1,200 | 48 | 5.0 GB |

---

## Buying Decision Flowchart

```
What's your budget?
│
├── Under $300
│   └── RTX 3060 12GB (used) — Run 7B Q4 models
│
├── $300-$600
│   ├── Need 24GB VRAM? → RTX 3090 (used)
│   └── Want latest gen? → RTX 4060 Ti 16GB
│
├── $600-$1000
│   ├── Best performance? → RTX 4070 Ti Super (16GB)
│   └── Best VRAM? → RTX 3090 (used, 24GB)
│
├── $1000-$2000
│   └── RTX 4090 (24GB) — Best consumer GPU
│
├── $2000-$5000
│   ├── Mac Studio M4 Max (128GB unified)
│   └── RTX 6000 Ada (48GB)
│
└── $5000+
    ├── Mac Studio M2/M4 Ultra (192GB)
    ├── A100 80GB (used)
    └── H100 80GB
```

### Top Picks by Use Case

| Use Case | Recommended | Why |
|----------|-------------|-----|
| **Best value overall** | RTX 3060 12GB (used, $200) | 12 GB VRAM, cheap |
| **Best new GPU** | RTX 4070 Ti Super ($800) | 16 GB, fast, efficient |
| **Best for 7B models** | RTX 4060 Ti 16GB ($450) | Enough VRAM, low power |
| **Best for 13B models** | RTX 3090 ($600 used) | 24 GB VRAM, great value |
| **Best for 70B models** | M4 Max 128GB ($4,000+) | Unified memory, quiet |
| **Best for production** | H100 80GB | Maximum throughput |
| **Best overall** | RTX 4090 ($1,600) | Fastest consumer GPU |

---

## Troubleshooting

### Common Issues

**1. "My GPU isn't detected"**
```bash
# Check NVIDIA drivers
nvidia-smi

# Check CUDA
nvcc --version

# Update drivers
# Download from https://www.nvidia.com/drivers
```

**2. "Model loads on CPU instead of GPU"**
```bash
# Check if model fits in VRAM
nvidia-smi  # Check free memory

# Force GPU offload
ollama run llama3.2  # Ollama auto-detects
./llama-cli -m model.gguf -ngl 99  # Force all layers to GPU
```

**3. "Out of memory with a model that should fit"**
- Other apps using VRAM (browsers, video players)
- KV cache growing with context length
- Solution: Reduce context length, close other GPU apps

**4. "Multi-GPU not working"**
```bash
# Verify both GPUs visible
CUDA_VISIBLE_DEVICES=0,1 python -c "import torch; print(torch.cuda.device_count())"

# For Ollama
CUDA_VISIBLE_DEVICES=0,1 ollama run model
```

---

## 中文版本

### GPU 选择要点

选择 GPU 时最重要的因素：
1. **显存大小** — 决定能运行多大的模型
2. **显存带宽** — 决定生成 token 的速度
3. **算力** — 决定处理速度

### 推荐配置

| 预算 | 推荐 GPU | 显存 | 可运行模型 |
|------|---------|------|-----------|
| ¥1500 | RTX 3060 12GB（二手） | 12 GB | 7B Q4 |
| ¥3000 | RTX 3090（二手） | 24 GB | 13B-34B Q4 |
| ¥5000 | RTX 4060 Ti 16GB | 16 GB | 7B-13B Q4 |
| ¥10000 | RTX 4090 | 24 GB | 34B Q4，70B 分片 |
| ¥30000+ | Mac Studio M4 Max 128GB | 128 GB | 70B+ |

### 模型大小 vs 显存

| 模型大小 | 最小显存（Q4） | 推荐显存 |
|---------|-------------|---------|
| 3B | 3 GB | 6 GB |
| 7B | 5 GB | 8 GB |
| 13B | 8 GB | 16 GB |
| 34B | 20 GB | 24 GB |
| 70B | 40 GB | 48 GB |

### Apple Silicon 优势

Mac 的统一内存架构非常适合大模型推理：
- M4 Pro 24GB → 7B-13B
- M4 Max 128GB → 70B
- M4 Ultra 192GB → 任何开源模型

### 最佳性价比

**RTX 3060 12GB 二手**（约 ¥1500）：12GB 显存，可以流畅运行 7B Q4 模型，性价比最高。

**RTX 3090 二手**（约 ¥3000）：24GB 显存，与 RTX 4090 相同，价格只有 1/3。

---

*Last updated: 2025-01 | Prices are approximate and vary by region and market conditions.*
