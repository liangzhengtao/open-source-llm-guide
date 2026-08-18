# Open-Source Model Comparison Guide

> A practical comparison of the most popular open-source LLMs: **Llama**, **Qwen**, **DeepSeek**, **Gemma**, **Mistral**, and **Phi**. Find the best model for your use case.

---

## Table of Contents

- [Quick Recommendation](#quick-recommendation)
- [Model Families Overview](#model-families-overview)
- [Llama (Meta)](#llama-meta)
- [Qwen (Alibaba)](#qwen-alibaba)
- [DeepSeek](#deepseek)
- [Gemma (Google)](#gemma-google)
- [Mistral](#mistral)
- [Phi (Microsoft)](#phi-microsoft)
- [Head-to-Head Benchmarks](#head-to-head-benchmarks)
- [Task-Specific Recommendations](#task-specific-recommendations)
- [Choosing the Right Size](#choosing-the-right-size)
- [Running Locally](#running-locally)
- [中文版本](#中文版本)

---

## Quick Recommendation

| Use Case | Best Model | Runner-Up |
|----------|-----------|-----------|
| **General chat** | Llama 3.3 70B | Qwen 2.5 72B |
| **Coding** | DeepSeek Coder V2 | Qwen 2.5 Coder |
| **Reasoning/Math** | DeepSeek R1 | Qwen 2.5 72B |
| **Small & fast** | Phi-3.5 Mini 3.8B | Llama 3.2 3B |
| **Multilingual (Chinese)** | Qwen 2.5 | DeepSeek V3 |
| **Creative writing** | Llama 3.3 70B | Mistral Large |
| **RAG / Knowledge** | Qwen 2.5 72B | Llama 3.3 70B |
| **Edge/Mobile** | Phi-3.5 Mini | Gemma 2 2B |
| **Best 7B model** | Qwen 2.5 7B | Llama 3.1 8B |

---

## Model Families Overview

| Family | Maker | Latest | Sizes | License | Strengths |
|--------|-------|--------|-------|---------|-----------|
| **Llama 3** | Meta | 3.3 (70B) | 1B-405B | Llama 3.3 License | Balanced, well-documented |
| **Qwen 2.5** | Alibaba | 2.5 (72B) | 0.5B-72B | Apache 2.0 | Multilingual, coding, math |
| **DeepSeek** | DeepSeek | V3, R1 | 7B-671B | DeepSeek License | Reasoning, coding, MoE |
| **Gemma 2** | Google | 2.0 | 2B-27B | Gemma License | Efficient, well-designed |
| **Mistral** | Mistral AI | Large 2 | 7B-123B | Apache 2.0 | Fast, efficient, European |
| **Phi** | Microsoft | 3.5 Mini | 1.3B-14B | MIT | Tiny but capable |

### Model Size Tiers

| Tier | Parameters | VRAM (Q4) | Best Options |
|------|-----------|-----------|-------------|
| **Nano** | 0.5B-1.3B | <1 GB | Qwen 2.5 0.5B, Phi-3 Mini |
| **Small** | 2B-3B | 2-3 GB | Llama 3.2 3B, Gemma 2 2B, Qwen 2.5 3B |
| **Medium** | 7B-9B | 4-6 GB | Qwen 2.5 7B, Llama 3.1 8B, Gemma 2 9B |
| **Large** | 13B-14B | 7-9 GB | Qwen 2.5 14B, Phi-3.5 14B |
| **XLarge** | 27B-34B | 16-20 GB | Gemma 2 27B, DeepSeek Coder V2 Lite |
| **XXLarge** | 70B-72B | 35-40 GB | Llama 3.3 70B, Qwen 2.5 72B |
| **Massive** | 405B-671B | 200+ GB | Llama 3.1 405B, DeepSeek V3 671B |

---

## Llama (Meta)

### Current Models

| Model | Params | Context | License | Notes |
|-------|--------|---------|---------|-------|
| Llama 3.2 | 1B, 3B | 128K | Llama 3.2 | Lightweight, text-only |
| Llama 3.2 Vision | 11B, 90B | 128K | Llama 3.2 | Multimodal |
| Llama 3.1 | 8B, 70B, 405B | 128K | Llama 3.1 | Flagship |
| Llama 3.3 | 70B | 128K | Llama 3.3 | Latest, improved |

### Strengths
- Excellent all-around performance
- Massive community and ecosystem
- Best documentation and tutorials
- Widely supported by all tools (Ollama, vLLM, etc.)
- Strong instruction following

### Weaknesses
- License restrictions (not fully open source for large commercial use)
- Not the strongest at coding or math
- Multilingual (especially Chinese) not as strong as Qwen

### Running Llama Locally

```bash
# Ollama
ollama pull llama3.2:3b        # Lightweight
ollama pull llama3.2            # 3B default
ollama pull llama3.1:8b         # 8B
ollama pull llama3.3:70b        # Large (needs 40GB+ VRAM)

# Specific quantization
ollama pull llama3.1:8b-q4_K_M
ollama pull llama3.1:8b-q8_0
```

### License Note
The Llama 3.x license allows commercial use with some restrictions (700M monthly active users threshold). Check [https://llama.meta.com/license](https://llama.meta.com/license) for details.

---

## Qwen (Alibaba)

### Current Models

| Model | Params | Context | License | Notes |
|-------|--------|---------|---------|-------|
| Qwen 2.5 | 0.5B-72B | 128K | Apache 2.0 | Latest flagship |
| Qwen 2.5 Coder | 1.5B-32B | 128K | Apache 2.0 | Code-focused |
| Qwen 2.5 Math | 1.5B-72B | 128K | Apache 2.0 | Math-focused |
| Qwen 2.5 VL | 3B-72B | 128K | Apache 2.0 | Vision-language |

### Strengths
- **Best multilingual** (Chinese + English + many others)
- **Strong coding** capabilities
- **Apache 2.0 license** — truly open source
- Excellent math performance
- Wide range of sizes (0.5B to 72B)
- GGUF versions officially provided

### Weaknesses
- Slightly behind Llama 3.3 at creative writing (English)
- Smaller community than Llama (but growing fast)

### Running Qwen Locally

```bash
# Ollama
ollama pull qwen2.5:0.5b       # Tiny
ollama pull qwen2.5:3b          # Small
ollama pull qwen2.5:7b          # Medium (recommended)
ollama pull qwen2.5:14b         # Large
ollama pull qwen2.5:32b         # Very large
ollama pull qwen2.5:72b         # Largest (needs 40GB+ VRAM)

# Coder variant
ollama pull qwen2.5-coder:7b
ollama pull qwen2.5-coder:32b
```

### Why Qwen 2.5 7B is Special

Qwen 2.5 7B punches above its weight:
- Competitive with Llama 3.1 8B on most benchmarks
- Better at Chinese and multilingual tasks
- Better at math (Qwen 2.5 Math variant)
- Strong coding (Qwen 2.5 Coder variant)
- Apache 2.0 license

---

## DeepSeek

### Current Models

| Model | Params | Context | License | Notes |
|-------|--------|---------|---------|-------|
| DeepSeek V3 | 671B (37B active) | 128K | DeepSeek | MoE, general |
| DeepSeek R1 | 671B (37B active) | 128K | MIT | Reasoning |
| DeepSeek R1 Distill | 1.5B-70B | 128K | MIT | Distilled reasoning |
| DeepSeek Coder V2 | 236B (21B active) | 128K | DeepSeek | Code-focused |

### Strengths
- **Best reasoning** capabilities (R1)
- **Best coding** (Coder V2)
- MoE architecture = efficient inference (only activate subset of parameters)
- R1 distills are excellent small reasoning models
- MIT license for R1 distills

### Weaknesses
- V3 and full R1 require massive hardware (671B params)
- Distilled versions are good but not equal to full models
- Smaller ecosystem than Llama

### Running DeepSeek Locally

```bash
# Distilled versions (practical for local use)
ollama pull deepseek-r1:1.5b    # Tiny reasoning model
ollama pull deepseek-r1:7b      # Good balance
ollama pull deepseek-r1:8b      # Llama distill
ollama pull deepseek-r1:14b     # Qwen distill
ollama pull deepseek-r1:32b     # Large
ollama pull deepseek-r1:70b     # Biggest practical distill

# DeepSeek V3 (MoE, only 37B active but needs 671B in memory)
# Requires ~350 GB RAM/VRAM for full model
# Use Q4 quantization: ~130 GB
```

### DeepSeek R1 Reasoning

R1 uses "thinking" tokens (wrapped in `<think>` tags) to show its reasoning process:

```
User: What is 137 × 248?

Assistant:
<think>
Let me calculate 137 × 248 step by step.
137 × 248
= 137 × 200 + 137 × 48
= 27,400 + 137 × 48
= 27,400 + 137 × 50 - 137 × 2
= 27,400 + 6,850 - 274
= 33,976
</think>The answer is 33,976.
```

---

## Gemma (Google)

### Current Models

| Model | Params | Context | License | Notes |
|-------|--------|---------|---------|-------|
| Gemma 2 | 2B, 9B, 27B | 8K | Gemma 2 | Latest |
| Gemma | 2B, 7B | 8K | Gemma | Original |
| CodeGemma | 2B, 7B | 8K | Gemma | Code-focused |
| PaliGemma | 3B | 8K | Gemma | Vision-language |

### Strengths
- **Excellent efficiency** — punches above its weight
- Clean architecture (based on Gemini research)
- Good for fine-tuning
- 9B model is very competitive

### Weaknesses
- Smaller context window (8K vs 128K for others)
- Fewer sizes available
- License has restrictions

### Running Gemma Locally

```bash
# Ollama
ollama pull gemma2:2b           # Tiny
ollama pull gemma2:9b           # Excellent medium model
ollama pull gemma2:27b          # Large (needs 16GB+ VRAM)
```

---

## Mistral

### Current Models

| Model | Params | Context | License | Notes |
|-------|--------|---------|---------|-------|
| Mistral Large 2 | 123B | 128K | Mistral Research | Flagship |
| Mistral Small | 22B | 32K | Apache 2.0 | Efficient |
| Mistral Nemo | 12B | 128K | Apache 2.0 | Balanced |
| Mixtral 8x22B | 176B (39B active) | 64K | Apache 2.0 | MoE |
| Mistral 7B | 7B | 32K | Apache 2.0 | Classic |

### Strengths
- European company (EU compliance)
- Strong MoE models (Mixtral)
- Fast inference
- Apache 2.0 for many models

### Weaknesses
- Smaller community than Llama/Qwen
- Fewer specialized variants

### Running Mistral Locally

```bash
ollama pull mistral:7b          # Classic 7B
ollama pull mistral-nemo:12b    # 12B balanced
ollama pull mixtral:8x22b       # MoE large (needs lots of RAM)
```

---

## Phi (Microsoft)

### Current Models

| Model | Params | Context | License | Notes |
|-------|--------|---------|---------|-------|
| Phi-3.5 Mini | 3.8B | 128K | MIT | Latest small model |
| Phi-3.5 MoE | 41.9B (6.6B active) | 128K | MIT | MoE |
| Phi-3 Medium | 14B | 128K | MIT | Larger |
| Phi-3 Mini | 3.8B | 128K | MIT | Small |

### Strengths
- **Smallest capable models** — 3.8B is surprisingly good
- MIT license (fully open)
- Long context (128K)
- Great for edge/mobile deployment

### Weaknesses
- Not competitive at 70B+ tier (doesn't have one)
- Less community tooling than Llama

### Running Phi Locally

```bash
ollama pull phi3.5:3.8b         # Excellent tiny model
ollama pull phi3:14b            # Medium
```

---

## Head-to-Head Benchmarks

### MMLU (General Knowledge)

| Model | MMLU Score |
|-------|-----------|
| DeepSeek V3 671B | 88.5 |
| Llama 3.3 70B | 86.0 |
| Qwen 2.5 72B | 86.1 |
| Mistral Large 2 123B | 84.0 |
| Llama 3.1 70B | 85.2 |
| Gemma 2 27B | 75.2 |
| Qwen 2.5 7B | 74.2 |
| Llama 3.1 8B | 73.0 |
| Mistral 7B | 62.5 |
| Phi-3.5 Mini 3.8B | 69.0 |

### HumanEval (Coding)

| Model | HumanEval Score |
|-------|----------------|
| DeepSeek Coder V2 | 90.2 |
| DeepSeek V3 | 82.6 |
| Qwen 2.5 Coder 32B | 92.7 |
| Qwen 2.5 72B | 86.6 |
| Llama 3.3 70B | 78.0 |
| Llama 3.1 8B | 62.2 |
| Qwen 2.5 7B | 68.9 |
| Phi-3.5 Mini 3.8B | 61.5 |

### MATH (Mathematical Reasoning)

| Model | MATH Score |
|-------|-----------|
| DeepSeek R1 | 97.3 |
| Qwen 2.5 Math 72B | 83.1 |
| Qwen 2.5 72B | 83.0 |
| DeepSeek V3 | 90.2 |
| Llama 3.3 70B | 77.0 |
| Gemma 2 27B | 56.0 |
| Qwen 2.5 7B | 75.5 |
| Llama 3.1 8B | 51.9 |
| Phi-3.5 Mini 3.8B | 51.4 |

### Chinese (C-Eval / CMMLU)

| Model | C-Eval |
|-------|--------|
| Qwen 2.5 72B | 89.5 |
| DeepSeek V3 | 86.5 |
| Llama 3.3 70B | 72.0 |
| Gemma 2 27B | 58.0 |
| Mistral 7B | 45.0 |

### Inference Speed (7B-class models, RTX 4090)

| Model | Tokens/sec | VRAM (Q4) |
|-------|-----------|-----------|
| Phi-3.5 Mini 3.8B | ~165 | 2.5 GB |
| Llama 3.2 3B | ~160 | 2.5 GB |
| Gemma 2 2B | ~190 | 2.0 GB |
| Qwen 2.5 7B | ~105 | 5.0 GB |
| Llama 3.1 8B | ~110 | 5.5 GB |
| Gemma 2 9B | ~100 | 5.5 GB |
| DeepSeek R1 7B | ~95 | 5.0 GB |
| Mistral 7B | ~115 | 4.5 GB |

---

## Task-Specific Recommendations

### For Coding

```bash
# Best coding models (ranked)
ollama pull qwen2.5-coder:32b    # Best overall (needs 20GB VRAM)
ollama pull deepseek-coder-v2:16b # Excellent
ollama pull qwen2.5-coder:7b     # Best 7B coder
ollama pull codellama:13b         # Classic
ollama pull llama3.1:8b           # Good general coding
```

**Recommendation:** Qwen 2.5 Coder 7B for daily use, 32B for complex projects.

### For Math & Reasoning

```bash
ollama pull deepseek-r1:7b        # Best reasoning at small size
ollama pull deepseek-r1:14b       # Great reasoning
ollama pull deepseek-r1:32b       # Excellent
ollama pull qwen2.5:7b            # Good general math
```

**Recommendation:** DeepSeek R1 distills are the best reasoning models at each size tier.

### For Chinese Language Tasks

```bash
ollama pull qwen2.5:7b            # Best Chinese 7B
ollama pull qwen2.5:14b           # Even better
ollama pull deepseek-r1:14b       # Great reasoning in Chinese
```

**Recommendation:** Qwen 2.5 is the clear winner for Chinese tasks.

### For Creative Writing (English)

```bash
ollama pull llama3.3:70b          # Best creative writing
ollama pull llama3.1:8b           # Good at smaller size
ollama pull mistral:7b            # Good alternative
```

**Recommendation:** Llama 3.3 70B for best quality, Llama 3.1 8B for local convenience.

### For RAG (Retrieval-Augmented Generation)

```bash
ollama pull qwen2.5:7b            # Great context following
ollama pull llama3.1:8b           # Good all-around
ollama pull command-r:35b         # Built for RAG
```

**Recommendation:** Qwen 2.5 7B or Llama 3.1 8B for most RAG applications.

### For Edge / Mobile / Embedded

```bash
ollama pull phi3.5:3.8b           # Best tiny model
ollama pull qwen2.5:0.5b          # Smallest
ollama pull gemma2:2b             # Efficient
ollama pull llama3.2:1b           # Meta's smallest
```

**Recommendation:** Phi-3.5 Mini 3.8B is the most capable tiny model.

---

## Choosing the Right Size

### Decision Tree

```
How much VRAM/RAM do you have?
│
├── 4 GB or less
│   └── Use Qwen 2.5 0.5B, Llama 3.2 1B, or Gemma 2 2B (Q4)
│
├── 8 GB
│   └── Use Phi-3.5 3.8B, Llama 3.2 3B, or Qwen 2.5 3B (Q4)
│
├── 12 GB
│   └── Use Qwen 2.5 7B, Llama 3.1 8B, Gemma 2 9B (Q4)
│
├── 16 GB
│   └── Use Qwen 2.5 14B, Gemma 2 27B (Q4), or 7B (Q8/F16)
│
├── 24 GB
│   └── Use Qwen 2.5 32B (Q4), Gemma 2 27B (Q6), or 7B (F16)
│
└── 48+ GB
    └── Use Llama 3.3 70B, Qwen 2.5 72B (Q4-Q8)
```

### Quality vs Speed Trade-off

| Priority | Model Choice | Quantization |
|----------|-------------|-------------|
| **Maximum quality** | Largest that fits | Q8_0 or higher |
| **Balanced** | Medium size | Q4_K_M |
| **Maximum speed** | Smallest acceptable | Q4_0 or Q4_K_S |
| **Best value** | 7B class | Q4_K_M |

---

## Running Locally

### Universal Setup with Ollama

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull and run any model
ollama pull qwen2.5:7b && ollama run qwen2.5:7b
ollama pull llama3.2:3b && ollama run llama3.2:3b
ollama pull deepseek-r1:7b && ollama run deepseek-r1:7b
```

### Python with OpenAI-Compatible API

```python
from openai import OpenAI

# Works with Ollama, LM Studio, vLLM, or any OpenAI-compatible server
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

models = ["llama3.2", "qwen2.5:7b", "deepseek-r1:7b", "gemma2:9b"]

for model in models:
    response = client.chat.completions.create(
        model=model,
        messages=[{"role": "user", "content": "Explain quantum computing in 3 sentences."}],
        temperature=0.3,
        max_tokens=200
    )
    print(f"=== {model} ===")
    print(response.choices[0].message.content)
    print()
```

### Benchmarking Multiple Models

```python
import time
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

models = ["qwen2.5:7b", "llama3.1:8b", "gemma2:9b", "deepseek-r1:7b"]
prompt = "Write a Python function to find prime numbers up to N."

for model in models:
    start = time.time()
    response = client.chat.completions.create(
        model=model,
        messages=[{"role": "user", "content": prompt}],
        max_tokens=500
    )
    elapsed = time.time() - start
    content = response.choices[0].message.content
    print(f"=== {model} ({elapsed:.1f}s) ===")
    print(content[:300] + "...\n")
```

---

## 中文版本

### 快速推荐

| 用途 | 推荐模型 | 备选 |
|------|---------|------|
| **日常对话** | Qwen 2.5 7B | Llama 3.1 8B |
| **编程** | Qwen 2.5 Coder 7B | DeepSeek Coder V2 |
| **推理/数学** | DeepSeek R1 7B | Qwen 2.5 Math |
| **中文任务** | Qwen 2.5 | DeepSeek V3 |
| **轻量/边缘** | Phi-3.5 Mini 3.8B | Llama 3.2 3B |
| **创意写作** | Llama 3.3 70B | Qwen 2.5 72B |

### 模型对比

| 模型 | 中文能力 | 编程 | 推理 | 速度 | 开源协议 |
|------|---------|------|------|------|---------|
| Qwen 2.5 7B | ★★★★★ | ★★★★ | ★★★★ | 快 | Apache 2.0 |
| Llama 3.1 8B | ★★★ | ★★★★ | ★★★ | 快 | Llama 3.1 |
| DeepSeek R1 7B | ★★★★ | ★★★★ | ★★★★★ | 中 | MIT |
| Gemma 2 9B | ★★★ | ★★★ | ★★★ | 快 | Gemma 2 |
| Phi-3.5 Mini | ★★★ | ★★★ | ★★★ | 极快 | MIT |

### Ollama 快速开始

```bash
# 安装 Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 下载并运行
ollama pull qwen2.5:7b          # 最佳中文 7B
ollama pull deepseek-r1:7b       # 最佳推理
ollama pull llama3.2:3b          # 轻量快速

# 对话
ollama run qwen2.5:7b
```

### 选择建议

1. **中文场景首选 Qwen 2.5：** 中文能力最强，Apache 2.0 协议
2. **推理任务首选 DeepSeek R1：** 思维链推理，数学能力强
3. **资源有限选 Phi-3.5：** 3.8B 参数但能力不错
4. **通用场景选 Llama 3.1：** 生态最完善，工具支持最广
5. **编程任务选 Qwen 2.5 Coder：** 代码专用优化

---

*Last updated: 2025-01 | Benchmark data from official model reports and community evaluations.*
