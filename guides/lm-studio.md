# LM Studio: Desktop GUI for Local LLMs

> **LM Studio** provides a polished desktop application for downloading, managing, and chatting with local LLMs — no terminal required.

---

## Table of Contents

- [What is LM Studio?](#what-is-lm-studio)
- [Hardware Requirements](#hardware-requirements)
- [Installation](#installation)
- [First Launch Setup](#first-launch-setup)
- [Downloading Models](#downloading-models)
- [Chat Interface](#chat-interface)
- [Local Server (API)](#local-server-api)
- [Model Configuration](#model-configuration)
- [GPU Settings](#gpu-settings)
- [Python Integration](#python-integration)
- [Advanced Features](#advanced-features)
- [Performance Benchmarks](#performance-benchmarks)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## What is LM Studio?

LM Studio is a cross-platform desktop application (Windows, macOS, Linux) that lets you:

- **Browse & download** models from Hugging Face directly in the app
- **Chat** with models through a clean GUI
- **Serve** models with an OpenAI-compatible REST API
- **Configure** model parameters without touching a CLI
- **Monitor** GPU/CPU usage in real time

**Key advantages over CLI tools:**
- No command-line knowledge needed
- Visual model management and configuration
- Built-in model search across Hugging Face
- Real-time performance monitoring
- Multi-model session support

---

## Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **RAM** | 8 GB | 32 GB |
| **GPU VRAM** | 6 GB (NVIDIA/AMD) | 12+ GB |
| **Storage** | 20 GB free | 200+ GB SSD |
| **OS** | Windows 10+, macOS 13+, Ubuntu 20.04+ | Latest version |

### Supported Hardware

| Platform | GPU Backend | Status |
|----------|-------------|--------|
| NVIDIA (GTX 10xx+) | CUDA | Fully supported |
| Apple Silicon (M1/M2/M3/M4) | Metal | Fully supported |
| AMD (RX 6000+) | Vulkan / ROCm | Supported |
| Intel Arc | Vulkan | Experimental |
| CPU-only | AVX2 / ARM NEON | Always works |

---

## Installation

### Windows

1. Download from [https://lmstudio.ai/download](https://lmstudio.ai/download)
2. Run `LM-Studio-Setup.exe`
3. Follow the installer wizard
4. Launch from Start Menu or desktop shortcut

### macOS

```bash
# Option 1: Download from website
# https://lmstudio.ai/download

# Option 2: Homebrew
brew install --cask lm-studio
```

### Linux (AppImage)

```bash
# Download the AppImage
wget https://s3.amazonaws.com/releases.lmstudio.ai/linux/x64/LM-Studio-latest.AppImage

# Make executable
chmod +x LM-Studio-latest.AppImage

# Run
./LM-Studio-latest.AppImage

# Optional: Install to system
mv LM-Studio-latest.AppImage /usr/local/bin/lm-studio
```

### First Launch Checklist

1. Accept the license agreement
2. Choose your default model download directory (SSD recommended)
3. LM Studio auto-detects your GPU — verify in Settings > Hardware

---

## Downloading Models

### Via the GUI

1. Click the **magnifying glass** icon (Discover tab)
2. Search for a model (e.g., `llama 3.2`, `qwen 2.5`, `deepseek`)
3. Browse available quantizations
4. Click **Download** on your preferred version
5. Monitor download progress in the bottom status bar

### Recommended Starter Models

| Model | Size | Quant | Best For |
|-------|------|-------|----------|
| `llama-3.2-3b-instruct` | ~2 GB | Q4_K_M | Fast chat, low VRAM |
| `qwen2.5-7b-instruct` | ~4.5 GB | Q4_K_M | Multilingual, coding |
| `mistral-7b-instruct-v0.3` | ~4.1 GB | Q4_K_M | General purpose |
| `deepseek-r1-7b` | ~4.7 GB | Q4_K_M | Reasoning tasks |
| `phi-3.5-mini-instruct` | ~2.3 GB | Q4_K_M | Small but capable |
| `gemma-2-9b-it` | ~5.5 GB | Q4_K_M | High quality |

### Model Quantization Guide

When downloading, you'll see quantization options:

| Quant | Quality | Speed | Size (7B) | When to Use |
|-------|---------|-------|-----------|-------------|
| `Q2_K` | Low | Fastest | ~2.8 GB | Extreme low memory |
| `Q4_0` | Good | Fast | ~4.0 GB | Balanced default |
| `Q4_K_M` | Good+ | Fast | ~4.5 GB | **Recommended default** |
| `Q5_K_M` | Better | Medium | ~5.3 GB | When you have VRAM to spare |
| `Q6_K` | Great | Slower | ~5.9 GB | High quality |
| `Q8_0` | Excellent | Slower | ~7.2 GB | Near-lossless |
| `FP16` | Lossless | Slowest | ~14 GB | Maximum quality |

### Importing Local Models

```bash
# Place GGUF files in LM Studio's model directory
# Default paths:
#   Windows: C:\Users\<name>\.cache\lm-studio\models
#   macOS:   ~/.cache/lm-studio/models
#   Linux:   ~/.cache/lm-studio/models

# Or drag-and-drop a .gguf file into the app
```

---

## Chat Interface

### Starting a Chat

1. Click the **chat icon** (Chat tab)
2. Select a model from the top dropdown
3. Wait for the model to load (first time takes a few seconds)
4. Start typing!

### Chat Features

- **System Prompt:** Set in the left sidebar to customize model behavior
- **Context Length:** Adjust in model settings (default: 4096)
- **Temperature:** Controls randomness (0.0 = deterministic, 1.0+ = creative)
- **Multi-turn memory:** Conversation history is maintained within context window
- **Markdown rendering:** Model responses render with full Markdown support
- **Code highlighting:** Syntax-highlighted code blocks

### Prompt Templates

LM Studio auto-detects the correct prompt template for each model. You can customize it:

1. Click the **gear icon** next to the model name
2. Go to **Prompt Template**
3. Edit the template format (chatml, llama3, mistral, etc.)

### Chat Presets

Save and load conversation presets:
1. Configure your system prompt, temperature, etc.
2. Click **Save Preset** in the sidebar
3. Load presets for different use cases (coding, creative writing, analysis)

---

## Local Server (API)

LM Studio includes a built-in OpenAI-compatible API server.

### Starting the Server

1. Click the **server icon** (Local Server tab)
2. Select a model from the dropdown
3. Click **Start Server**
4. Server runs on `http://localhost:1234` by default

### Server Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Port** | 1234 | Server listen port |
| **Auto-load model** | Off | Load model on server start |
| **CORS** | Off | Enable cross-origin requests |
| **Verbose logging** | Off | Detailed request logging |

### API Endpoints

```bash
# List available models
curl http://localhost:1234/v1/models

# Chat completion
curl http://localhost:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "loaded-model-name",
    "messages": [
      {"role": "system", "content": "You are helpful."},
      {"role": "user", "content": "Hello!"}
    ],
    "temperature": 0.7,
    "max_tokens": 500,
    "stream": false
  }'

# Text completion
curl http://localhost:1234/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "loaded-model-name",
    "prompt": "The meaning of life is",
    "max_tokens": 100
  }'

# Embeddings
curl http://localhost:1234/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{
    "model": "embedding-model-name",
    "input": "Hello world"
  }'
```

### Streaming Responses

```bash
curl http://localhost:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "my-model",
    "messages": [{"role": "user", "content": "Count to 10"}],
    "stream": true
  }'
```

---

## Model Configuration

### Inference Parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| **Temperature** | 0.0 – 2.0 | Randomness. Lower = more deterministic |
| **Top P** | 0.0 – 1.0 | Nucleus sampling threshold |
| **Top K** | 1 – 100 | Limits token selection to top K |
| **Repeat Penalty** | 1.0 – 2.0 | Penalizes repeated tokens |
| **Max Tokens** | 1 – context length | Maximum response length |
| **Context Length** | 512 – 128K | Conversation memory window |
| **Stop Sequences** | Custom | Tokens that end generation |

### Recommended Settings by Use Case

**Coding Assistant:**
```
Temperature: 0.1 – 0.3
Top P: 0.9
Repeat Penalty: 1.05
Context Length: 8192+
```

**Creative Writing:**
```
Temperature: 0.8 – 1.2
Top P: 0.95
Repeat Penalty: 1.1
Context Length: 4096+
```

**Factual Q&A:**
```
Temperature: 0.0 – 0.2
Top P: 0.85
Repeat Penalty: 1.0
Context Length: 4096
```

**Reasoning / Math:**
```
Temperature: 0.0 – 0.1
Top P: 1.0
Repeat Penalty: 1.0
Context Length: 8192+
```

---

## GPU Settings

### Managing GPU Offload

1. Go to **Settings > Hardware**
2. Adjust **GPU Offload** slider:
   - **0 layers:** CPU only
   - **Half:** Split between CPU and GPU
   - **All layers:** Full GPU (fastest, requires enough VRAM)

### Multi-GPU Support

LM Studio supports splitting models across multiple GPUs:
- The model layers are distributed evenly
- Settings > Hardware shows all detected GPUs

### Memory Management

```
VRAM Usage (approximate, 7B model):
  Q4_K_M: ~4.5 GB  → Fits on RTX 3060 12GB, RTX 4060 8GB
  Q8_0:   ~7.2 GB  → Fits on RTX 3070 8GB+, RTX 4070 12GB
  FP16:   ~14 GB   → Fits on RTX 4080 16GB, RTX 3090 24GB
```

---

## Python Integration

### Using OpenAI SDK

```python
from openai import OpenAI

# Point to LM Studio's local server
client = OpenAI(
    base_url="http://localhost:1234/v1",
    api_key="lm-studio"  # Any non-empty string
)

# Chat completion
response = client.chat.completions.create(
    model="your-loaded-model",
    messages=[
        {"role": "system", "content": "You are a Python expert."},
        {"role": "user", "content": "Explain list comprehensions"}
    ],
    temperature=0.5,
    max_tokens=500
)

print(response.choices[0].message.content)
```

### Streaming with Python

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:1234/v1",
    api_key="lm-studio"
)

stream = client.chat.completions.create(
    model="your-loaded-model",
    messages=[{"role": "user", "content": "Write a Python fibonacci function"}],
    stream=True
)

for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

### Using LangChain

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    base_url="http://localhost:1234/v1",
    api_key="lm-studio",
    model="your-loaded-model",
    temperature=0.7
)

response = llm.invoke("What is machine learning?")
print(response.content)
```

### Using llama-index

```python
from llama_index.llms.openai_like import OpenAILike

llm = OpenAILike(
    model="your-loaded-model",
    api_base="http://localhost:1234/v1",
    api_key="lm-studio",
    context_window=8192
)

response = llm.complete("Explain quantum entanglement")
print(response)
```

---

## Advanced Features

### Model Discovery Filters

In the Discover tab, you can filter by:
- **Model family:** Llama, Mistral, Qwen, Gemma, Phi, etc.
- **Size:** Small (<4GB), Medium (4-10GB), Large (10GB+)
- **Quantization:** Q4, Q5, Q6, Q8, FP16
- **License:** Apache 2.0, MIT, custom

### Developer Console

Press `Ctrl+Shift+I` (Windows/Linux) or `Cmd+Option+I` (macOS) to open:
- Request/response logs
- Token-by-token generation view
- Performance metrics (tokens/sec, latency)
- Model loading diagnostics

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + N` | New chat |
| `Ctrl/Cmd + Shift + S` | Save conversation |
| `Ctrl/Cmd + Enter` | Send message |
| `Ctrl/Cmd + L` | Clear chat |
| `Ctrl/Cmd + ,` | Open settings |

---

## Performance Benchmarks

### Tokens/Second Comparison (LM Studio)

| Model | RTX 4090 | RTX 3060 12GB | M3 Pro | CPU (i7-13700) |
|-------|----------|---------------|--------|-----------------|
| Llama 3.2 3B Q4 | ~145 | ~55 | ~52 | ~14 |
| Qwen 2.5 7B Q4 | ~95 | ~38 | ~35 | ~7 |
| DeepSeek R1 7B Q4 | ~88 | ~34 | ~30 | ~6 |
| Gemma 2 9B Q4 | ~80 | ~30 | ~28 | ~5 |
| Llama 3.1 70B Q4 | ~25 | N/A (VRAM) | ~10 | ~1.5 |

### Memory Usage Tips

1. **Reduce context length** if you don't need long conversations
2. **Use Q4_K_M** quantization for best quality/size ratio
3. **Close other GPU applications** (browsers, video players)
4. **Monitor with Task Manager / Activity Monitor** during inference

---

## Troubleshooting

### Common Issues

**1. Model won't load — "Out of Memory"**
- Use a smaller model or more aggressive quantization (Q2_K, Q3_K_M)
- Reduce GPU offload layers to split between CPU and GPU
- Reduce context length in model settings

**2. Very slow inference**
- Check that GPU offload is enabled (Settings > Hardware)
- Ensure no other apps are using the GPU
- Verify GPU drivers are up to date

**3. Model gives repetitive/garbage output**
- Check the **prompt template** — wrong template = bad output
- Ensure the model file is not corrupted (re-download)
- Reset parameters to defaults

**4. Server not responding**
- Verify the server is started (green indicator)
- Check the port number (default: 1234)
- Ensure no firewall is blocking localhost connections

**5. Download fails or is very slow**
- Check internet connection
- Try a different model size/quantization
- Models are downloaded from Hugging Face — try during off-peak hours

**6. App crashes on launch**
```bash
# Windows: Run from command line to see error output
"C:\Users\<name>\AppData\Local\LM-Studio\LM Studio.exe"

# macOS: Check Console.app for crash logs
# Linux: Run from terminal
./LM-Studio-latest.AppImage
```

---

## 中文版本

### 简介

LM Studio 是一个跨平台桌面应用，让您可以：
- 从 Hugging Face 浏览和下载模型
- 通过图形界面与模型对话
- 启动 OpenAI 兼容的本地 API 服务器
- 可视化配置模型参数

### 安装

- **Windows:** 从 https://lmstudio.ai/download 下载安装程序
- **macOS:** `brew install --cask lm-studio` 或官网下载
- **Linux:** 下载 AppImage 文件

### 快速开始

1. 打开 LM Studio
2. 在 Discover 标签页搜索模型（如 `qwen2.5-7b`）
3. 点击下载（推荐 Q4_K_M 量化版本）
4. 切换到 Chat 标签页开始对话
5. 如需 API 服务，切换到 Local Server 标签页启动

### 下载模型

推荐的入门模型：

| 模型 | 大小 | 用途 |
|------|------|------|
| `llama-3.2-3b-instruct` | ~2 GB | 快速对话 |
| `qwen2.5-7b-instruct` | ~4.5 GB | 中文对话、编程 |
| `deepseek-r1-7b` | ~4.7 GB | 推理任务 |

### Python 调用

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:1234/v1",
    api_key="lm-studio"
)

response = client.chat.completions.create(
    model="你的模型名",
    messages=[{"role": "user", "content": "你好！请介绍一下自己。"}]
)
print(response.choices[0].message.content)
```

### 常见问题

| 问题 | 解决方案 |
|------|---------|
| 内存不足 | 使用更小的模型或更激进的量化 |
| 推理速度慢 | 启用 GPU offload，更新显卡驱动 |
| 输出乱码 | 检查 prompt template 是否正确 |
| 服务器无响应 | 检查端口和防火墙设置 |
| 下载失败 | 检查网络，尝试其他量化版本 |

---

*Last updated: 2025-01 | [LM Studio Website](https://lmstudio.ai) | [LM Studio Docs](https://lmstudio.ai/docs)*
