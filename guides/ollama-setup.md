# Ollama: The Easiest Way to Run LLMs Locally

> **Ollama** makes it dead simple to download, configure, and run large language models on your own machine.
> With 178k+ GitHub stars, it's the most popular local LLM runtime.

---

## Table of Contents

- [What is Ollama?](#what-is-ollama)
- [Hardware Requirements](#hardware-requirements)
- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [Popular Models](#popular-models)
- [API Usage](#api-usage)
- [Custom Models with Modelfile](#custom-models-with-modelfile)
- [GPU Configuration](#gpu-configuration)
- [Environment Variables](#environment-variables)
- [Docker Deployment](#docker-deployment)
- [Performance Benchmarks](#performance-benchmarks)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## What is Ollama?

Ollama is an open-source tool that bundles model weights, configuration, and inference runtime into a single package. Think of it as "Docker for LLMs" — pull a model, run it, interact via CLI or API.

**Key features:**
- One-command model download and execution
- Built-in OpenAI-compatible API server
- Multi-model management (run multiple models simultaneously)
- Cross-platform: macOS, Linux, Windows
- GPU acceleration (NVIDIA CUDA, Apple Metal, AMD ROCm)
- Custom model creation via Modelfile

---

## Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **RAM** | 8 GB (for 7B models) | 32 GB |
| **GPU VRAM** | 6 GB (optional but recommended) | 12+ GB |
| **Storage** | 10 GB free | 100+ GB SSD |
| **CPU** | Any modern x86_64 / ARM64 | 8+ cores |

### Model Size vs. RAM Requirements

| Model Size | Quantized (Q4) | Full Precision (FP16) |
|------------|----------------|-----------------------|
| 1B params | ~0.7 GB | ~2 GB |
| 3B params | ~2 GB | ~6 GB |
| 7B params | ~4 GB | ~14 GB |
| 13B params | ~7 GB | ~26 GB |
| 34B params | ~20 GB | ~68 GB |
| 70B params | ~40 GB | ~140 GB |

> **Rule of thumb:** You need roughly **RAM ≥ model file size + 2 GB overhead**.

---

## Installation

### macOS

```bash
# Option 1: Direct download
curl -fsSL https://ollama.com/install.sh | sh

# Option 2: Homebrew
brew install ollama

# Option 3: Download the .dmg from https://ollama.com/download/mac
```

### Linux

```bash
# One-line install
curl -fsSL https://ollama.com/install.sh | sh

# Verify installation
ollama --version

# Start the service (if not auto-started)
ollama serve &
```

### Windows

1. Download the installer from [https://ollama.com/download/windows](https://ollama.com/download/windows)
2. Run `OllamaSetup.exe`
3. Ollama runs as a system service automatically

### From Source

```bash
git clone --depth 1 https://github.com/ollama/ollama.git
cd ollama
go build -o ollama .
# Ensure CGO is enabled for GPU support
```

### Verify Installation

```bash
ollama --version
# ollama version 0.6.2

ollama list
# (no models installed yet)
```

---

## Basic Usage

### Pull a Model

```bash
# Pull the default Llama 3.2 model
ollama pull llama3.2

# Pull a specific size
ollama pull llama3.2:1b
ollama pull llama3.2:3b

# Pull Qwen 2.5
ollama pull qwen2.5:7b

# Pull DeepSeek R1 (reasoning model)
ollama pull deepseek-r1:7b

# Pull Gemma 2
ollama pull gemma2:9b
```

### Run a Model (Interactive Chat)

```bash
ollama run llama3.2
# >>> Hello! How can I help you today?

# Single-shot prompt
echo "Explain quantum computing in 3 sentences" | ollama run llama3.2
```

### Manage Models

```bash
# List installed models
ollama list

# Show model details
ollama show llama3.2

# Remove a model
ollama rm llama3.2

# Copy a model
ollama cp llama3.2 my-llama
```

### Running Multiple Models

```bash
# Start model A in background
ollama run llama3.2 &

# Start model B
ollama run qwen2.5:7b
```

---

## Popular Models

### Curated List

| Model | Sizes | Best For |
|-------|-------|----------|
| **Llama 3.2** | 1B, 3B | General-purpose, fast inference |
| **Llama 3.3** | 70B | High-quality general tasks |
| **Qwen 2.5** | 0.5B–72B | Multilingual, coding |
| **DeepSeek R1** | 1.5B–671B | Reasoning, math, code |
| **Gemma 2** | 2B, 9B, 27B | Research, efficiency |
| **Mistral** | 7B, 8x7B | Fast, efficient, MoE |
| **Phi-3** | 3.8B, 14B | Small but capable |
| **CodeLlama** | 7B, 13B, 34B, 70B | Code generation |
| **Command R** | 35B, 104B | RAG, tool use |

### Discovering Models

```bash
# Search the Ollama library
# Visit https://ollama.com/library

# Pull with a specific quantization
ollama pull llama3.2:3b-q4_K_M
ollama pull llama3.2:3b-q8_0
```

---

## API Usage

Ollama exposes an **OpenAI-compatible API** on `http://localhost:11434`.

### REST API (native)

```bash
# Generate endpoint
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "Why is the sky blue?",
  "stream": false
}'

# Chat endpoint
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.2",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello!"}
  ],
  "stream": false
}'

# Streaming response
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "Write a haiku about programming"
}'
```

### OpenAI-Compatible Endpoint

```bash
# Works with any OpenAI SDK
curl http://localhost:11434/v1/chat/completions -d '{
  "model": "llama3.2",
  "messages": [
    {"role": "user", "content": "Hello!"}
  ]
}'
```

### Python SDK

```python
import ollama

# Simple chat
response = ollama.chat(
    model='llama3.2',
    messages=[
        {'role': 'user', 'content': 'Explain recursion simply'}
    ]
)
print(response['message']['content'])

# Streaming
stream = ollama.chat(
    model='llama3.2',
    messages=[{'role': 'user', 'content': 'Write a poem'}],
    stream=True
)
for chunk in stream:
    print(chunk['message']['content'], end='', flush=True)

# With OpenAI SDK
from openai import OpenAI

client = OpenAI(
    base_url='http://localhost:11434/v1',
    api_key='ollama'  # any non-empty string works
)

response = client.chat.completions.create(
    model='llama3.2',
    messages=[{'role': 'user', 'content': 'Hello!'}]
)
print(response.choices[0].message.content)
```

### JavaScript / Node.js

```javascript
// Using the OpenAI SDK
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'http://localhost:11434/v1',
  apiKey: 'ollama',
});

const response = await client.chat.completions.create({
  model: 'llama3.2',
  messages: [{ role: 'user', content: 'Hello!' }],
});

console.log(response.choices[0].message.content);
```

---

## Custom Models with Modelfile

A `Modelfile` is like a Dockerfile for LLMs.

### Basic Modelfile

```dockerfile
# Modelfile-system-assistant
FROM llama3.2

SYSTEM """
You are a senior DevOps engineer. You help with:
- Infrastructure as Code (Terraform, Pulumi)
- Container orchestration (Docker, Kubernetes)
- CI/CD pipelines (GitHub Actions, GitLab CI)
- Cloud providers (AWS, GCP, Azure)
Always provide production-ready solutions.
"""

PARAMETER temperature 0.3
PARAMETER num_ctx 4096
```

```bash
# Create the custom model
ollama create system-assistant -f Modelfile-system-assistant

# Use it
ollama run system-assistant
```

### Import from GGUF

```dockerfile
# Modelfile-local-model
FROM ./my-model-q4_k_m.gguf

TEMPLATE """{{ if .System }}<|system|>
{{ .System }}<|end|>
{{ end }}{{ if .Prompt }}<|user|>
{{ .Prompt }}<|end|>
{{ end }}<|assistant|>
{{ .Response }}<|end|>
"""

SYSTEM "You are a helpful assistant."
PARAMETER stop "<|end|>"
PARAMETER temperature 0.7
```

### Advanced Modelfile Options

```dockerfile
FROM llama3.2

PARAMETER temperature 0.8      # Creativity (0.0 - 2.0)
PARAMETER top_p 0.9            # Nucleus sampling
PARAMETER top_k 40             # Top-K sampling
PARAMETER num_ctx 8192         # Context window size
PARAMETER num_predict 256      # Max tokens to generate
PARAMETER repeat_penalty 1.1   # Repetition penalty
PARAMETER repeat_last_n 64     # Lookback for repetition
PARAMETER stop "Human:"        # Stop sequence
PARAMETER mirostat 0           # Mirostat sampling (0, 1, or 2)
PARAMETER num_gpu 999          # Number of layers on GPU

# Adapters (for LoRA)
ADAPTER ./my-lora-adapter.gguf

# License
LICENSE """
MIT License
"""
```

---

## GPU Configuration

### NVIDIA GPU (CUDA)

```bash
# Check CUDA availability
nvidia-smi

# Ollama auto-detects CUDA. To specify GPU:
CUDA_VISIBLE_DEVICES=0 ollama run llama3.2   # Use GPU 0
CUDA_VISIBLE_DEVICES=0,1 ollama run llama3.2 # Use GPU 0 and 1

# Check GPU usage during inference
watch -n 1 nvidia-smi
```

### Apple Silicon (Metal)

Ollama automatically uses Metal on macOS with Apple Silicon. No configuration needed.

```bash
# Verify Metal is active
ollama run llama3.2 --verbose
# Look for: "using Metal"
```

### AMD GPU (ROCm)

```bash
# ROCm support on Linux
# Ensure ROCm drivers are installed
rocm-smi

# Ollama detects ROCm automatically
ollama run llama3.2
```

### CPU-Only Mode

```bash
# Force CPU (disable GPU)
OLLAMA_NUM_GPU=0 ollama run llama3.2
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_HOST` | `127.0.0.1:11434` | Server bind address |
| `OLLAMA_MODELS` | `~/.ollama/models` | Model storage path |
| `OLLAMA_NUM_PARALLEL` | `1` | Max parallel requests |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | Max models in memory |
| `OLLAMA_KEEP_ALIVE` | `5m` | Model idle timeout |
| `OLLAMA_NUM_GPU` | `999` | GPU layers (999 = all) |
| `OLLAMA_FLASH_ATTENTION` | `false` | Enable flash attention |
| `OLLAMA_KV_CACHE_TYPE` | `f16` | KV cache quantization |

```bash
# Example: Serve on all interfaces with custom model path
OLLAMA_HOST=0.0.0.0 OLLAMA_MODELS=/data/ollama-models ollama serve

# Enable flash attention for faster inference
OLLAMA_FLASH_ATTENTION=1 ollama serve

# Run up to 4 concurrent requests
OLLAMA_NUM_PARALLEL=4 ollama serve
```

---

## Docker Deployment

### Basic Docker

```bash
# CPU only
docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

# With NVIDIA GPU
docker run -d --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

# Pull and run a model inside the container
docker exec -it ollama ollama pull llama3.2
docker exec -it ollama ollama run llama3.2
```

### Docker Compose

```yaml
version: '3.8'
services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    volumes:
      - open_webui_data:/app/backend/data
    depends_on:
      - ollama
    restart: unless-stopped

volumes:
  ollama_data:
  open_webui_data:
```

```bash
docker compose up -d
# Access Open WebUI at http://localhost:3000
```

---

## Performance Benchmarks

### Token Generation Speed (tokens/sec)

| Model | RTX 4090 (24GB) | RTX 3090 (24GB) | M3 Max (64GB) | CPU (i9-13900K) |
|-------|------------------|------------------|----------------|------------------|
| Llama 3.2 3B Q4 | ~160 | ~110 | ~80 | ~15 |
| Llama 3.1 8B Q4 | ~110 | ~70 | ~45 | ~8 |
| Qwen 2.5 7B Q4 | ~105 | ~65 | ~42 | ~8 |
| DeepSeek R1 7B Q4 | ~95 | ~60 | ~38 | ~7 |
| Llama 3.1 70B Q4 | ~30 | ~18 | ~12 | ~2 |

> Benchmarks are approximate and depend on quantization level, context length, and batch size.

### Tips for Faster Inference

```bash
# 1. Use a smaller quantization
ollama pull llama3.2:3b-q4_K_M  # Faster than Q8

# 2. Enable flash attention
OLLAMA_FLASH_ATTENTION=1 ollama serve

# 3. Reduce context length
ollama run llama3.2 --num-ctx 2048

# 4. Use parallel processing
OLLAMA_NUM_PARALLEL=4 ollama serve

# 5. Keep model in memory
OLLAMA_KEEP_ALIVE=24h ollama serve
```

---

## Troubleshooting

### Common Issues

**1. "model not found" error**
```bash
# Pull the model first
ollama pull llama3.2

# Check available models
ollama list
```

**2. Out of memory (OOM)**
```bash
# Use a smaller model
ollama pull llama3.2:1b

# Or a more aggressive quantization
ollama pull llama3.2:3b-q4_0

# Or reduce context window
ollama run llama3.2 --num-ctx 2048
```

**3. GPU not detected**
```bash
# Check NVIDIA drivers
nvidia-smi

# Check CUDA toolkit
nvcc --version

# Restart Ollama service
# Linux:
sudo systemctl restart ollama
# macOS: Quit and relaunch
```

**4. Slow inference on GPU**
```bash
# Check GPU utilization
nvidia-smi -l 1

# Ensure model fits in VRAM
ollama show llama3.2 --modelfile

# Try with fewer GPU layers
OLLAMA_NUM_GPU=20 ollama run llama3.2
```

**5. Connection refused on API**
```bash
# Check if Ollama is running
curl http://localhost:11434

# Bind to all interfaces
OLLAMA_HOST=0.0.0.0 ollama serve

# Check firewall
sudo ufw allow 11434
```

**6. Slow model download**
```bash
# Check network
ollama pull llama3.2 --verbose

# Models are cached in ~/.ollama/models
# Resume a partial download by re-running pull
```

---

## 中文版本

### 简介

Ollama 是一个开源工具，可以一键下载和运行大语言模型。它就像 LLM 界的 Docker——拉取模型、运行模型、通过 CLI 或 API 交互。

### 硬件要求

| 组件 | 最低配置 | 推荐配置 |
|------|---------|---------|
| **内存** | 8 GB（7B 模型） | 32 GB |
| **显存** | 6 GB（可选但推荐） | 12+ GB |
| **存储** | 10 GB 可用空间 | 100+ GB SSD |
| **CPU** | 任意现代 x86_64 / ARM64 | 8+ 核心 |

### 安装

**Linux / macOS:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Windows:** 从 https://ollama.com/download/windows 下载安装程序。

### 基本使用

```bash
# 下载模型
ollama pull llama3.2
ollama pull qwen2.5:7b
ollama pull deepseek-r1:7b

# 运行对话
ollama run llama3.2

# 列出已安装模型
ollama list

# 删除模型
ollama rm llama3.2
```

### API 使用

```bash
# 原生 API
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.2",
  "messages": [{"role": "user", "content": "你好！"}]
}'

# OpenAI 兼容 API
curl http://localhost:11434/v1/chat/completions -d '{
  "model": "llama3.2",
  "messages": [{"role": "user", "content": "你好！"}]
}'
```

### Python 调用

```python
from openai import OpenAI

client = OpenAI(
    base_url='http://localhost:11434/v1',
    api_key='ollama'
)

response = client.chat.completions.create(
    model='llama3.2',
    messages=[{'role': 'user', 'content': '用中文介绍一下自己'}]
)
print(response.choices[0].message.content)
```

### 常见问题

| 问题 | 解决方案 |
|------|---------|
| 模型加载慢 | 使用 SSD 存储，减小上下文长度 |
| 显存不足 | 使用更小的模型或更激进的量化 |
| GPU 未被识别 | 检查 NVIDIA 驱动和 CUDA |
| API 连接失败 | 检查 `OLLAMA_HOST` 和防火墙设置 |

### 性能优化建议

1. 使用 Q4_K_M 量化版本平衡质量和速度
2. 启用 flash attention：`OLLAMA_FLASH_ATTENTION=1`
3. 减少上下文长度到实际需要的大小
4. 使用 SSD 存储模型文件
5. 设置 `OLLAMA_KEEP_ALIVE=24h` 避免频繁加载

---

*Last updated: 2025-01 | [Ollama GitHub](https://github.com/ollama/ollama) | [Ollama Docs](https://ollama.com)*
