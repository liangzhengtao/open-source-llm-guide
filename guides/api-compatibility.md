# OpenAI API Compatible Local Servers

> Run a local LLM server that speaks the **OpenAI API protocol** — any application that works with OpenAI's API can seamlessly switch to your local model. No code changes required.

---

## Table of Contents

- [Why OpenAI API Compatibility?](#why-openai-api-compatibility)
- [Comparison of Options](#comparison-of-options)
- [Ollama](#ollama)
- [llama.cpp Server](#llamacpp-server)
- [vLLM](#vllm)
- [LM Studio](#lm-studio)
- [llamafile](#llamafile)
- [Jan](#jan)
- [LocalAI](#localai)
- [TabbyAPI](#tabbyapi)
- [Msty](#msty)
- [Switching from OpenAI to Local](#switching-from-openai-to-local)
- [Python SDK Integration](#python-sdk-integration)
- [JavaScript SDK Integration](#javascript-sdk-integration)
- [Application Integrations](#application-integrations)
- [Nginx Reverse Proxy](#nginx-reverse-proxy)
- [Performance Comparison](#performance-comparison)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## Why OpenAI API Compatibility?

The OpenAI API has become the **de facto standard** for LLM interaction. By running a local server that speaks the same protocol, you get:

- **Zero code changes:** Swap `api_base` from OpenAI to localhost
- **Drop-in replacement:** Works with LangChain, LlamaIndex, Continue, etc.
- **Cost savings:** No per-token charges
- **Privacy:** Data never leaves your machine
- **Offline capability:** Works without internet
- **Customization:** Full control over model, parameters, and behavior

---

## Comparison of Options

| Server | Setup | GPU Support | Concurrent | Best For |
|--------|-------|-------------|------------|----------|
| **Ollama** | 1 command | CUDA/Metal/ROCm | Yes | Easiest setup |
| **llama.cpp** | Build | CUDA/Metal/Vulkan | Yes | Max performance |
| **vLLM** | pip install | CUDA only | Yes | Production |
| **LM Studio** | GUI | CUDA/Metal/Vulkan | Yes | Desktop users |
| **llamafile** | Single binary | CUDA/Metal | No | Single file |
| **LocalAI** | Docker | CUDA/Metal | Yes | Multi-model |
| **Jan** | GUI | CUDA/Metal | Yes | Desktop users |
| **TabbyAPI** | pip install | CUDA | Yes | ExLlamaV2 |
| **Msty** | GUI | CUDA/Metal | Yes | User-friendly |

### Decision Guide

```
Want the easiest setup?
└── Ollama (1 command install, auto-detects GPU)

Need maximum throughput / production serving?
└── vLLM (continuous batching, PagedAttention)

Want a desktop GUI?
└── LM Studio or Jan

Need a single portable binary?
└── llamafile

Want ExLlamaV2 models (fastest single GPU)?
└── TabbyAPI

Running multiple models simultaneously?
└── LocalAI or Ollama
```

---

## Ollama

### Setup

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull llama3.2

# Server starts automatically on port 11434
# API available at http://localhost:11434/v1
```

### Configuration

```bash
# Bind to all interfaces (for network access)
OLLAMA_HOST=0.0.0.0 ollama serve

# Custom port
OLLAMA_HOST=0.0.0.0:8080 ollama serve

# Enable flash attention
OLLAMA_FLASH_ATTENTION=1 ollama serve
```

### API Usage

```bash
# List models
curl http://localhost:11434/v1/models

# Chat completion
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2",
    "messages": [
      {"role": "system", "content": "You are helpful."},
      {"role": "user", "content": "Hello!"}
    ],
    "temperature": 0.7,
    "max_tokens": 200,
    "stream": false
  }'

# Streaming
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2",
    "messages": [{"role": "user", "content": "Count to 5"}],
    "stream": true
  }'

# Text completion
curl http://localhost:11434/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2",
    "prompt": "The meaning of life is",
    "max_tokens": 100
  }'

# Embeddings
curl http://localhost:11434/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nomic-embed-text",
    "input": "Hello world"
  }'
```

---

## llama.cpp Server

### Setup

```bash
# Build llama.cpp
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)

# Start server
./build/bin/llama-server \
  -m models/llama-3.2-3b-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \
  -c 4096 \
  --chat-template llama3
```

### Configuration

```bash
./build/bin/llama-server \
  -m models/model.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \             # GPU layers
  -c 8192 \             # Context size
  -np 4 \               # Parallel request slots
  --chat-template llama3 \
  --flash-attn \        # Flash attention
  --cont-batching \     # Continuous batching
  --metrics \           # Prometheus metrics
  --api-key sk-local    # Optional API key
```

### API Usage

```bash
# Same endpoints as OpenAI
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'

# Health check
curl http://localhost:8080/health

# List models
curl http://localhost:8080/v1/models
```

---

## vLLM

### Setup

```bash
pip install vllm

# Start server
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --host 0.0.0.0 \
  --port 8000 \
  --served-model-name qwen2.5-7b \
  --max-model-len 8192
```

### Configuration

```bash
vllm serve model-name \
  --host 0.0.0.0 \
  --port 8000 \
  --dtype auto \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.9 \
  --max-num-seqs 256 \
  --tensor-parallel-size 1 \
  --served-model-name my-model \
  --api-key sk-local \
  --enable-prefix-caching
```

### API Usage

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-local" \
  -d '{
    "model": "qwen2.5-7b",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

---

## LM Studio

### Setup

1. Download from [lmstudio.ai](https://lmstudio.ai)
2. Load a model
3. Go to **Local Server** tab
4. Click **Start Server** (default port: 1234)

### API Usage

```bash
# Same as OpenAI API
curl http://localhost:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "loaded-model",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Features

- GUI-based model management
- Automatic prompt template detection
- Real-time performance monitoring
- Easy multi-model switching
- Built-in chat interface

---

## llamafile

### What is llamafile?

A **single executable file** that contains both the model and the inference engine. Just download and run.

### Setup

```bash
# Download a llamafile (example: Phi-3)
wget https://huggingface.co/jartine/Phi-3-mini-4k-instruct-llamafile/resolve/main/phi-3-mini-4k-instruct.Q4_K_M.llamafile

# Make executable (Linux/macOS)
chmod +x phi-3-mini-4k-instruct.Q4_K_M.llamafile

# Run
./phi-3-mini-4k-instruct.Q4_K_M.llamafile --server --port 8080
```

### Windows

```
# Just double-click the .llamafile or:
.\phi-3-mini-4k-instruct.Q4_K_M.llamafile.exe --server --port 8080
```

### API Usage

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Advantages

- **Single file:** No installation needed
- **Portable:** Copy to USB, run anywhere (same OS)
- **Self-contained:** Model + runtime in one file
- **Cross-platform:** Separate builds for Windows/macOS/Linux

---

## Jan

### Setup

1. Download from [jan.ai](https://jan.ai)
2. Install and launch
3. Download a model from the built-in library
4. Enable **Local API Server** in settings (default port: 1337)

### API Usage

```bash
curl http://localhost:1337/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "model-id",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Features

- Desktop application (Electron-based)
- Built-in model hub
- Chat interface
- Plugin system
- Offline-first design

---

## LocalAI

### Setup

```bash
# Docker (recommended)
docker run -p 8080:8080 \
  --gpus all \
  -v localai_models:/models \
  localai/localai:latest-gpu-nvidia-cuda-12

# Or with docker-compose
curl https://raw.githubusercontent.com/mudler/LocalAI/master/docker-compose.yml -o docker-compose.yml
docker compose up -d
```

### Features

- **Multi-model support:** Run multiple models simultaneously
- **Drop-in OpenAI replacement:** Exact same API endpoints
- **Function calling support**
- **Image generation** (Stable Diffusion)
- **Audio transcription** (Whisper)
- **Embeddings** support

### API Usage

```bash
# List models
curl http://localhost:8080/v1/models

# Chat
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3.2",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'

# Embeddings
curl http://localhost:8080/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{
    "model": "text-embedding-ada-002",
    "input": "Hello world"
  }'
```

---

## TabbyAPI

### Setup

```bash
pip install tabbyapi

# Start with ExLlamaV2 model
tabbyapi --model-dir ./models --api-port 5000
```

### Features

- ExLlamaV2 backend (fastest single-GPU inference)
- EXL2 format support
- Multiple concurrent models
- LoRA hot-swap

### API Usage

```bash
curl http://localhost:5000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "my-exl2-model",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

---

## Msty

### Setup

1. Download from [msty.app](https://msty.app)
2. Install and launch
3. Download models in the app
4. Local API server runs automatically

### Features

- Clean, modern UI
- Multiple conversation threads
- Knowledge base integration (RAG)
- Model comparison view
- Built-in prompt library

---

## Switching from OpenAI to Local

### Python

```python
from openai import OpenAI

# Before (OpenAI)
client = OpenAI(api_key="sk-xxxxx")

# After (Local — Ollama)
client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama"  # Any non-empty string
)

# After (Local — vLLM)
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="token"  # Any non-empty string
)

# After (Local — LM Studio)
client = OpenAI(
    base_url="http://localhost:1234/v1",
    api_key="lm-studio"
)

# Code stays exactly the same!
response = client.chat.completions.create(
    model="llama3.2",  # Use local model name
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### JavaScript

```javascript
import OpenAI from 'openai';

// Change these two lines, everything else stays the same
const client = new OpenAI({
  baseURL: 'http://localhost:11434/v1',  // Ollama
  apiKey: 'ollama',
});

const response = await client.chat.completions.create({
  model: 'llama3.2',
  messages: [{ role: 'user', content: 'Hello!' }],
});
```

### Environment Variable

```bash
# Set environment variables
export OPENAI_API_BASE=http://localhost:11434/v1
export OPENAI_API_KEY=ollama

# Many tools automatically pick these up
# No code changes needed!
```

### .env File

```env
OPENAI_API_BASE=http://localhost:11434/v1
OPENAI_API_KEY=ollama
OPENAI_MODEL=llama3.2
```

---

## Python SDK Integration

### Basic Chat

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

response = client.chat.completions.create(
    model="llama3.2",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is the capital of France?"}
    ],
    temperature=0.7,
    max_tokens=200
)

print(response.choices[0].message.content)
```

### Streaming

```python
stream = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Write a story"}],
    stream=True,
    max_tokens=500
)

for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

### Function Calling (Tool Use)

```python
import json

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get current weather for a city",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "City name"},
                    "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
                },
                "required": ["city"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}],
    tools=tools,
    tool_choice="auto"
)

# Check if model wants to call a function
if response.choices[0].message.tool_calls:
    tool_call = response.choices[0].message.tool_calls[0]
    args = json.loads(tool_call.function.arguments)
    print(f"Function: {tool_call.function.name}")
    print(f"Arguments: {args}")
```

### Embeddings

```python
# Using Ollama
response = client.embeddings.create(
    model="nomic-embed-text",
    input=["Hello world", "How are you?"]
)

for i, embedding in enumerate(response.data):
    print(f"Text {i}: {len(embedding.embedding)} dimensions")
```

---

## JavaScript SDK Integration

### Node.js

```javascript
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'http://localhost:11434/v1',
  apiKey: 'ollama',
});

// Chat
const response = await client.chat.completions.create({
  model: 'llama3.2',
  messages: [
    { role: 'system', content: 'You are helpful.' },
    { role: 'user', content: 'Hello!' },
  ],
  temperature: 0.7,
  max_tokens: 200,
});

console.log(response.choices[0].message.content);

// Streaming
const stream = await client.chat.completions.create({
  model: 'llama3.2',
  messages: [{ role: 'user', content: 'Write a poem' }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

### Browser (fetch)

```javascript
async function chat(message) {
  const response = await fetch('http://localhost:11434/v1/chat/completions', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      model: 'llama3.2',
      messages: [{ role: 'user', content: message }],
      stream: true,
    }),
  });

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    const text = decoder.decode(value);
    // Parse SSE format
    const lines = text.split('\n').filter(l => l.startsWith('data: '));
    for (const line of lines) {
      if (line === 'data: [DONE]') continue;
      const data = JSON.parse(line.slice(6));
      const content = data.choices[0]?.delta?.content;
      if (content) process.stdout.write(content);
    }
  }
}
```

---

## Application Integrations

### LangChain

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama",
    model="llama3.2",
    temperature=0.7,
)

response = llm.invoke("Hello!")
print(response.content)
```

### Continue (VS Code Extension)

```json
// .continue/config.json
{
  "models": [
    {
      "title": "Local Llama 3.2",
      "provider": "ollama",
      "model": "llama3.2",
      "apiBase": "http://localhost:11434"
    }
  ],
  "tabAutocompleteModel": {
    "title": "Qwen Coder",
    "provider": "ollama",
    "model": "qwen2.5-coder:7b"
  }
}
```

### Open WebUI

```bash
# Docker compose
docker compose up -d

# Set OLLAMA_BASE_URL in environment
# Open http://localhost:3000
```

### LlamaIndex

```python
from llama_index.llms.openai_like import OpenAILike

llm = OpenAILike(
    model="llama3.2",
    api_base="http://localhost:11434/v1",
    api_key="ollama",
    context_window=8192,
)

response = llm.complete("Hello!")
print(response)
```

### Spring AI (Java)

```java
@Bean
public OpenAiChatModel chatModel() {
    return OpenAiChatModel.builder()
        .baseUrl("http://localhost:11434/v1")
        .apiKey("ollama")
        .modelName("llama3.2")
        .build();
}
```

---

## Nginx Reverse Proxy

For production use, put your local server behind Nginx with TLS and authentication.

### nginx.conf

```nginx
upstream ollama_backend {
    server 127.0.0.1:11434;
}

server {
    listen 443 ssl;
    server_name llm.local;

    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=30r/s;

    location /v1/ {
        limit_req zone=api burst=50 nodelay;

        # API key authentication
        if ($http_authorization != "Bearer sk-your-secret-key") {
            return 401;
        }

        proxy_pass http://ollama_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # Important for streaming
        proxy_buffering off;
        proxy_cache off;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

---

## Performance Comparison

### Tokens/Second (Llama 3.2 3B Q4_K_M, RTX 4090)

| Server | Prompt Processing | Token Generation | Concurrent |
|--------|------------------|-----------------|------------|
| vLLM | 3,200 | 140 | 256 |
| llama.cpp | 3,500 | 160 | 4-32 |
| Ollama | 3,000 | 145 | 1-4 |
| LM Studio | 2,800 | 130 | 1 |
| TabbyAPI | 3,800 | 170 | 4-16 |

### Latency (First Token, Single User)

| Server | Latency |
|--------|---------|
| llama.cpp | ~25ms |
| TabbyAPI | ~20ms |
| Ollama | ~50ms |
| vLLM | ~80ms |
| LM Studio | ~60ms |

### Best Server by Scenario

| Scenario | Recommended | Why |
|----------|-------------|-----|
| **Development** | Ollama | Easiest setup |
| **Production** | vLLM | Continuous batching |
| **Single user, max speed** | llama.cpp | Lowest latency |
| **Desktop app** | LM Studio | GUI + server |
| **Portable** | llamafile | Single binary |
| **ExLlamaV2 models** | TabbyAPI | Native EXL2 |
| **Multiple model types** | LocalAI | Multi-backend |

---

## Troubleshooting

### Common Issues

**1. "Connection refused"**
```bash
# Check if server is running
curl http://localhost:11434/v1/models  # Ollama
curl http://localhost:8080/v1/models   # llama.cpp
curl http://localhost:8000/v1/models   # vLLM

# Check if listening on all interfaces
OLLAMA_HOST=0.0.0.0 ollama serve
```

**2. "Model not found"**
```bash
# List available models
curl http://localhost:11434/v1/models | jq

# Pull the model
ollama pull llama3.2
```

**3. "Invalid API key"**
```bash
# Local servers typically don't require real API keys
# Pass any non-empty string: "ollama", "lm-studio", "token"
```

**4. "Slow responses"**
```bash
# Check GPU utilization
nvidia-smi -l 1

# Ensure model is on GPU
ollama run llama3.2 --verbose  # Check for "using GPU"
```

**5. "CORS errors in browser"**
```bash
# Ollama: set OLLAMA_ORIGINS
OLLAMA_ORIGINS="*" ollama serve

# llama.cpp: enable CORS
./llama-server --cors-origin "*"
```

**6. "Timeout on long responses"**
```python
# Increase client timeout
client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama",
    timeout=120.0  # 2 minutes
)
```

---

## 中文版本

### 简介

通过运行本地 OpenAI 兼容 API 服务器，任何使用 OpenAI API 的应用都可以无缝切换到本地模型，无需修改代码。

### 服务器对比

| 服务器 | 安装难度 | 适用场景 | 推荐度 |
|--------|---------|---------|--------|
| **Ollama** | 最简单 | 日常使用 | ★★★★★ |
| **vLLM** | pip install | 生产部署 | ★★★★★ |
| **llama.cpp** | 需编译 | 极致性能 | ★★★★ |
| **LM Studio** | 下载安装 | 桌面用户 | ★★★★ |
| **llamafile** | 单文件 | 便携使用 | ★★★★ |

### 快速开始（Ollama）

```bash
# 安装
curl -fsSL https://ollama.com/install.sh | sh

# 下载模型
ollama pull qwen2.5:7b

# API 已自动在 http://localhost:11434/v1 可用
```

### Python 切换示例

```python
from openai import OpenAI

# 原来（OpenAI）
# client = OpenAI(api_key="sk-xxxxx")

# 切换到本地（只需改两行）
client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama"
)

# 其他代码完全不变
response = client.chat.completions.create(
    model="qwen2.5:7b",
    messages=[{"role": "user", "content": "你好！"}]
)
print(response.choices[0].message.content)
```

### 常见应用集成

| 应用 | 配置方式 |
|------|---------|
| **LangChain** | `ChatOpenAI(base_url=...)` |
| **Continue (VS Code)** | `.continue/config.json` |
| **Open WebUI** | `OLLAMA_BASE_URL` 环境变量 |
| **LlamaIndex** | `OpenAILike(api_base=...)` |

### 常见问题

| 问题 | 解决方案 |
|------|---------|
| 连接被拒绝 | 检查服务器是否运行，设置 `OLLAMA_HOST=0.0.0.0` |
| 模型未找到 | 先 `ollama pull model-name` |
| 浏览器 CORS 错误 | 设置 `OLLAMA_ORIGINS="*"` |
| 响应超时 | 增加客户端 timeout 设置 |

---

*Last updated: 2025-01 | [Ollama](https://ollama.com) | [vLLM](https://docs.vllm.ai) | [llama.cpp](https://github.com/ggerganov/llama.cpp)*
