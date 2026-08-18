# vLLM: High-Throughput LLM Serving for Production

> **vLLM** is the de facto standard for production LLM serving, delivering up to 24x higher throughput than vanilla Hugging Face Transformers through PagedAttention and continuous batching.

---

## Table of Contents

- [What is vLLM?](#what-is-vllm)
- [Hardware Requirements](#hardware-requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [OpenAI-Compatible Server](#openai-compatible-server)
- [Production Configuration](#production-configuration)
- [Multi-GPU Deployment](#multi-gpu-deployment)
- [Quantization with vLLM](#quantization-with-vllm)
- [LoRA Serving](#lora-serving)
- [Docker Deployment](#docker-deployment)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Performance Tuning](#performance-tuning)
- [Benchmarks](#benchmarks)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## What is vLLM?

vLLM is a high-throughput and memory-efficient inference engine for LLMs. Key innovations:

- **PagedAttention:** Efficient memory management for attention key/value cache
- **Continuous Batching:** Dynamic request batching for maximum GPU utilization
- **Optimized CUDA Kernels:** FlashAttention, FlashInfer integration
- **OpenAI-Compatible API:** Drop-in replacement for OpenAI API
- **Distributed Inference:** Tensor parallelism, pipeline parallelism
- **Quantization:** GPTQ, AWQ, FP8, INT8, INT4 support

**When to use vLLM:**
- Serving LLMs to multiple concurrent users
- Building production API services
- Maximum throughput is critical
- You have NVIDIA GPUs (CUDA required)

---

## Hardware Requirements

| Component | Minimum | Recommended (Production) |
|-----------|---------|--------------------------|
| **GPU** | 1x NVIDIA GPU (16GB VRAM) | 2-8x A100/H100 80GB |
| **CUDA** | 11.8+ | 12.1+ |
| **RAM** | 32 GB | 64+ GB |
| **Storage** | 50 GB SSD | 500+ GB NVMe SSD |
| **Python** | 3.9+ | 3.10+ |
| **OS** | Ubuntu 20.04+ | Ubuntu 22.04+ |

### GPU Compatibility

| GPU | VRAM | Supported | Notes |
|-----|------|-----------|-------|
| RTX 4090 | 24 GB | Yes | Best consumer option |
| RTX 3090 | 24 GB | Yes | Good value |
| A100 | 40/80 GB | Yes | Data center standard |
| H100 | 80 GB | Yes | Best performance |
| H200 | 141 GB | Yes | Latest, largest VRAM |
| L40S | 48 GB | Yes | Good price/performance |
| RTX 4070 Ti | 12 GB | Yes | Small models only |

> **Note:** vLLM requires NVIDIA GPUs with CUDA support. AMD ROCm support is experimental.

---

## Installation

### pip Install

```bash
# Create a virtual environment
python -m venv vllm-env
source vllm-env/bin/activate  # Linux/macOS
# vllm-env\Scripts\activate   # Windows (WSL recommended)

# Install vLLM
pip install vllm

# Verify installation
python -c "import vllm; print(vllm.__version__)"
```

### From Source

```bash
git clone https://github.com/vllm-project/vllm.git
cd vllm
pip install -e .

# With CUDA
pip install -e . --extra-index-url https://download.pytorch.org/whl/cu121
```

### Requirements Check

```bash
# Check CUDA
nvidia-smi
nvcc --version

# Check PyTorch CUDA
python -c "import torch; print(torch.cuda.is_available()); print(torch.version.cuda)"
```

---

## Quick Start

### Offline Batch Inference

```python
from vllm import LLM, SamplingParams

# Initialize the model
llm = LLM(
    model="meta-llama/Llama-3.2-3B-Instruct",
    dtype="auto",
    gpu_memory_utilization=0.9,
    max_model_len=4096
)

# Define sampling parameters
sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.9,
    max_tokens=512
)

# Generate responses
prompts = [
    "Explain quantum computing in simple terms:",
    "Write a Python function to calculate fibonacci:",
    "What are the benefits of microservices architecture?"
]

outputs = llm.generate(prompts, sampling_params)

for output in outputs:
    prompt = output.prompt
    generated = output.outputs[0].text
    print(f"Prompt: {prompt[:50]}...")
    print(f"Generated: {generated[:200]}")
    print("---")
```

### Chat Completion

```python
from vllm import LLM, SamplingParams

llm = LLM(model="Qwen/Qwen2.5-7B-Instruct")

messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is the capital of France?"}
]

# Use the chat method
outputs = llm.chat(
    messages=[messages],
    sampling_params=SamplingParams(temperature=0.3, max_tokens=200)
)

print(outputs[0].outputs[0].text)
```

---

## OpenAI-Compatible Server

### Starting the Server

```bash
# Basic server
vllm serve meta-llama/Llama-3.2-3B-Instruct \
  --host 0.0.0.0 \
  --port 8000

# Production server with options
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --host 0.0.0.0 \
  --port 8000 \
  --dtype auto \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.9 \
  --tensor-parallel-size 1 \
  --max-num-seqs 256 \
  --served-model-name qwen2.5-7b
```

### Client Usage

```bash
# curl
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5-7b",
    "messages": [
      {"role": "user", "content": "Hello!"}
    ],
    "temperature": 0.7,
    "max_tokens": 200
  }'

# List models
curl http://localhost:8000/v1/models

# Health check
curl http://localhost:8000/health
```

### Python Client

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="token-abc123"  # Any string (auth disabled by default)
)

# Chat completion
response = client.chat.completions.create(
    model="qwen2.5-7b",
    messages=[
        {"role": "system", "content": "You are a Python expert."},
        {"role": "user", "content": "Explain decorators with examples."}
    ],
    temperature=0.3,
    max_tokens=500,
    stream=True
)

for chunk in response:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

### JavaScript Client

```javascript
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'http://localhost:8000/v1',
  apiKey: 'token-abc123',
});

const response = await client.chat.completions.create({
  model: 'qwen2.5-7b',
  messages: [{ role: 'user', content: 'Hello!' }],
  stream: true,
});

for await (const chunk of response) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

---

## Production Configuration

### Server Arguments Reference

```bash
vllm serve model-name \
  # Model settings
  --dtype auto \                    # Data type: auto, half, float16, bfloat16, float32
  --max-model-len 8192 \            # Maximum context length
  --quantization gptq \             # Quantization: awq, gptq, fp8, int8
  --enforce-eager \                 # Disable CUDA graph (for debugging)

  # Memory
  --gpu-memory-utilization 0.90 \   # GPU memory fraction (0.0-1.0)
  --max-cpu-memory 40GiB \          # CPU offload memory
  --swap-space 4 \                  # Swap space in GiB per GPU

  # Serving
  --host 0.0.0.0 \                  # Bind address
  --port 8000 \                     # Port
  --served-model-name my-model \    # Model name in API
  --max-num-seqs 256 \              # Max concurrent sequences
  --max-num-batched-tokens 8192 \   # Max batched tokens
  --disable-log-requests \          # Reduce log noise

  # Parallelism
  --tensor-parallel-size 2 \        # Tensor parallel GPUs
  --pipeline-parallel-size 2 \      # Pipeline parallel stages

  # Performance
  --enable-chunked-prefill \        # Chunked prefill for long prompts
  --enable-prefix-caching \         # Automatic prefix caching

  # API
  --api-key your-secret-key \       # API key for authentication
  --disable-log-stats               # Disable periodic stats logging
```

### Environment Variables

```bash
# vLLM reads standard environment variables
export CUDA_VISIBLE_DEVICES=0,1       # Select GPUs
export VLLM_WORKER_MULTIPROC_METHOD=spawn  # Multiprocess method
export VLLM_ATTENTION_BACKEND=FLASHINFER   # Attention backend
export VLLM_USE_MODELSCOPE=1              # Use ModelScope for downloads
export HF_TOKEN=hf_xxxxxxx               # HuggingFace auth token
```

---

## Multi-GPU Deployment

### Tensor Parallelism (Single Node)

```bash
# Use 2 GPUs with tensor parallelism
vllm serve meta-llama/Llama-3.1-70B-Instruct \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.9 \
  --max-model-len 4096 \
  --host 0.0.0.0 --port 8000

# Use 4 GPUs
vllm serve meta-llama/Llama-3.1-70B-Instruct \
  --tensor-parallel-size 4 \
  --gpu-memory-utilization 0.9 \
  --host 0.0.0.0 --port 8000
```

### Pipeline Parallelism (Multi-Node)

```bash
# Node 0 (master)
vllm serve meta-llama/Llama-3.1-405B-Instruct-FP8 \
  --tensor-parallel-size 4 \
  --pipeline-parallel-size 2 \
  --host 0.0.0.0 --port 8000 \
  --distributed-executor-backend ray

# Node 1
# Ray cluster automatically handles distribution
```

### Ray Cluster Setup

```bash
# Install Ray
pip install ray

# Start Ray head node
ray start --head --port=6379

# Start worker nodes
ray start --address=head-node-ip:6379

# Verify cluster
ray status
```

---

## Quantization with vLLM

### Supported Quantization Methods

| Method | Quant | Quality | Speed | VRAM Saving |
|--------|-------|---------|-------|-------------|
| **AWQ** | W4A16 | Good | Fast | ~60% |
| **GPTQ** | W4A16 | Good | Fast | ~60% |
| **FP8** | W8A8 | Great | Fast | ~50% |
| **INT8** | W8A16 | Great | Medium | ~50% |
| **INT4** | W4A16 | OK | Fast | ~60% |
| **BitsAndBytes** | 4/8-bit | OK | Medium | 50-75% |
| **GGUF** | Various | Good | Medium | Varies |

### AWQ Models

```bash
# Use a pre-quantized AWQ model
vllm serve TheBloke/Llama-2-7B-Chat-AWQ \
  --quantization awq \
  --dtype auto \
  --host 0.0.0.0 --port 8000
```

### GPTQ Models

```bash
vllm serve TheBloke/Llama-2-7B-Chat-GPTQ \
  --quantization gptq \
  --dtype auto \
  --host 0.0.0.0 --port 8000
```

### FP8 Quantization

```bash
# FP8 on H100/H200 GPUs
vllm serve meta-llama/Llama-3.1-70B-Instruct \
  --quantization fp8 \
  --dtype auto \
  --tensor-parallel-size 2 \
  --host 0.0.0.0 --port 8000
```

### Runtime Quantization (AWQ)

```python
from vllm import LLM

# Quantize on-the-fly (creates AWQ model)
llm = LLM(
    model="meta-llama/Llama-3.2-3B-Instruct",
    quantization="awq",
    dtype="auto"
)
```

---

## LoRA Serving

vLLM supports serving a base model with multiple LoRA adapters simultaneously.

### Setup

```bash
# Serve with LoRA support
vllm serve meta-llama/Llama-3.2-3B-Instruct \
  --enable-lora \
  --max-lora-rank 64 \
  --lora-modules sql-lora=./lora-adapters/sql-adapter \
  --host 0.0.0.0 --port 8000
```

### Request with LoRA

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sql-lora",
    "messages": [
      {"role": "user", "content": "Write a SQL query to find all active users"}
    ],
    "max_tokens": 200
  }'
```

### Multiple LoRA Adapters

```bash
vllm serve meta-llama/Llama-3.2-3B-Instruct \
  --enable-lora \
  --lora-modules \
    sql-adapter=./adapters/sql \
    code-adapter=./adapters/code \
    medical-adapter=./adapters/medical \
  --max-lora-rank 64 \
  --host 0.0.0.0 --port 8000
```

```python
# Use different adapters per request
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="token")

# SQL task
sql_response = client.chat.completions.create(
    model="sql-adapter",
    messages=[{"role": "user", "content": "Write a query..."}]
)

# Code task
code_response = client.chat.completions.create(
    model="code-adapter",
    messages=[{"role": "user", "content": "Write a function..."}]
)
```

---

## Docker Deployment

### Basic Docker

```bash
# Pull the official image
docker pull vllm/vllm-openai:latest

# Run with GPU
docker run -d \
  --gpus all \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -p 8000:8000 \
  --ipc=host \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.2-3B-Instruct \
  --host 0.0.0.0 \
  --max-model-len 4096
```

### Docker Compose

```yaml
version: '3.8'
services:
  vllm:
    image: vllm/vllm-openai:latest
    container_name: vllm-server
    ports:
      - "8000:8000"
    volumes:
      - huggingface_cache:/root/.cache/huggingface
    environment:
      - HUGGING_FACE_HUB_TOKEN=${HF_TOKEN}
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    ipc: host
    command: >
      --model meta-llama/Llama-3.2-3B-Instruct
      --host 0.0.0.0
      --port 8000
      --max-model-len 4096
      --gpu-memory-utilization 0.9
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - vllm
    restart: unless-stopped

volumes:
  huggingface_cache:
```

---

## Kubernetes Deployment

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-server
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vllm
  template:
    metadata:
      labels:
        app: vllm
    spec:
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest
          ports:
            - containerPort: 8000
          args:
            - "--model"
            - "meta-llama/Llama-3.2-3B-Instruct"
            - "--host"
            - "0.0.0.0"
            - "--max-model-len"
            - "4096"
          resources:
            limits:
              nvidia.com/gpu: 1
              memory: "32Gi"
            requests:
              nvidia.com/gpu: 1
              memory: "16Gi"
          volumeMounts:
            - name: cache
              mountPath: /root/.cache/huggingface
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 120
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 120
            periodSeconds: 5
      volumes:
        - name: cache
          persistentVolumeClaim:
            claimName: huggingface-cache
---
apiVersion: v1
kind: Service
metadata:
  name: vllm-service
spec:
  selector:
    app: vllm
  ports:
    - port: 8000
      targetPort: 8000
  type: ClusterIP
```

### Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: vllm-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: vllm-server
  minReplicas: 1
  maxReplicas: 4
  metrics:
    - type: Pods
      pods:
        metric:
          name: vllm:num_requests_running
        target:
          type: AverageValue
          averageValue: "50"
```

---

## Performance Tuning

### Key Parameters

```bash
# Increase concurrent sequences for high throughput
vllm serve model \
  --max-num-seqs 512 \
  --max-num-batched-tokens 32768 \
  --gpu-memory-utilization 0.95

# Enable chunked prefill for consistent latency
vllm serve model \
  --enable-chunked-prefill \
  --max-num-batched-tokens 8192

# Enable prefix caching for repeated prompts
vllm serve model \
  --enable-prefix-caching
```

### Throughput vs. Latency Trade-offs

| Scenario | max-num-seqs | max-batched-tokens | GPU Memory |
|----------|-------------|-------------------|------------|
| **Low latency** | 32 | 4096 | 0.85 |
| **Balanced** | 128 | 8192 | 0.90 |
| **Max throughput** | 512+ | 32768 | 0.95 |

### Load Testing

```python
# Simple load test script
import asyncio
import aiohttp
import time

async def send_request(session, url, payload):
    async with session.post(url, json=payload) as resp:
        return await resp.json()

async def load_test(num_requests=100, concurrency=20):
    url = "http://localhost:8000/v1/chat/completions"
    payload = {
        "model": "qwen2.5-7b",
        "messages": [{"role": "user", "content": "Say hello"}],
        "max_tokens": 50
    }

    semaphore = asyncio.Semaphore(concurrency)
    results = []

    async def bounded_request(session):
        async with semaphore:
            start = time.monotonic()
            result = await send_request(session, url, payload)
            elapsed = time.monotonic() - start
            return elapsed

    async with aiohttp.ClientSession() as session:
        start = time.monotonic()
        tasks = [bounded_request(session) for _ in range(num_requests)]
        latencies = await asyncio.gather(*tasks)
        total_time = time.monotonic() - start

    print(f"Total time: {total_time:.2f}s")
    print(f"Requests/sec: {num_requests / total_time:.2f}")
    print(f"Avg latency: {sum(latencies)/len(latencies):.3f}s")
    print(f"P99 latency: {sorted(latencies)[int(0.99*len(latencies))]:.3f}s")

asyncio.run(load_test())
```

---

## Benchmarks

### Throughput Comparison (Llama 3.1 8B, A100 80GB)

| Engine | Requests/sec | Avg Latency | P99 Latency |
|--------|-------------|-------------|-------------|
| vLLM | 120+ | 45ms | 180ms |
| TGI | 85 | 65ms | 250ms |
| HF Transformers | 12 | 420ms | 800ms |
| llama.cpp (server) | 55 | 95ms | 350ms |

### Scaling (Llama 3.1 70B, H100)

| Configuration | Throughput (tok/s) | Concurrency |
|---------------|-------------------|-------------|
| 1x H100 (FP8) | 2,500 | 50 |
| 2x H100 (TP=2) | 4,200 | 100 |
| 4x H100 (TP=4) | 7,800 | 200 |
| 8x H100 (TP=8) | 14,000 | 400 |

---

## Troubleshooting

### Common Issues

**1. "CUDA out of memory"**
```bash
# Reduce GPU memory utilization
--gpu-memory-utilization 0.85

# Reduce max sequences
--max-num-seqs 64

# Enable swap
--swap-space 4

# Use a smaller model or quantization
```

**2. Slow startup / model loading**
```bash
# Pre-download the model
huggingface-cli download meta-llama/Llama-3.2-3B-Instruct

# Use local model path
vllm serve /path/to/local/model
```

**3. "No available memory for the cache blocks"**
```bash
# Reduce context length
--max-model-len 2048

# Reduce GPU memory utilization
--gpu-memory-utilization 0.80

# Reduce max sequences
--max-num-seqs 32
```

**4. Import errors**
```bash
# Ensure correct PyTorch version
pip install torch --index-url https://download.pytorch.org/whl/cu121

# Reinstall vLLM
pip install --force-reinstall vllm
```

**5. Multi-GPU issues**
```bash
# Verify all GPUs are visible
CUDA_VISIBLE_DEVICES=0,1 python -c "import torch; print(torch.cuda.device_count())"

# Check NCCL
export NCCL_DEBUG=INFO
```

---

## 中文版本

### 简介

vLLM 是生产级 LLM 推理引擎，通过 PagedAttention 和连续批处理技术，吞吐量比标准 Hugging Face 高达 24 倍。

### 安装

```bash
pip install vllm
```

### 快速启动

```bash
# 启动 OpenAI 兼容 API 服务器
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --host 0.0.0.0 \
  --port 8000 \
  --max-model-len 8192
```

### Python 调用

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="token"
)

response = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[{"role": "user", "content": "你好！介绍一下你自己。"}]
)
print(response.choices[0].message.content)
```

### 多 GPU 部署

```bash
# 双 GPU 张量并行
vllm serve Qwen/Qwen2.5-72B-Instruct \
  --tensor-parallel-size 2 \
  --host 0.0.0.0 --port 8000
```

### 生产建议

1. 使用 FP8/AWQ 量化节省显存
2. 启用 prefix caching 处理重复提示
3. 使用 Docker 部署确保环境一致性
4. 配置 nginx 反向代理和 TLS
5. 监控 GPU 利用率和请求延迟

---

*Last updated: 2025-01 | [vLLM GitHub](https://github.com/vllm-project/vllm) | [vLLM Docs](https://docs.vllm.ai)*
