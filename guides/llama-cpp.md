# llama.cpp: High-Performance C/C++ LLM Inference

> **llama.cpp** is the foundational C/C++ inference engine that powers most local LLM tools. It runs LLMs efficiently on consumer hardware with no Python dependency.

---

## Table of Contents

- [What is llama.cpp?](#what-is-llamacpp)
- [Hardware Requirements](#hardware-requirements)
- [Building from Source](#building-from-source)
- [Downloading Models](#downloading-models)
- [Running Inference](#running-inference)
- [Built-in Server](#built-in-server)
- [Python Bindings](#python-bindings)
- [CUDA / Metal / Vulkan Backends](#cuda--metal--vulkan-backends)
- [Quantization Guide](#quantization-guide)
- [Benchmarking](#benchmarking)
- [Advanced Usage](#advanced-usage)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## What is llama.cpp?

llama.cpp is an open-source project by Georgi Gerganov that:

- Implements LLM inference in **pure C/C++** with minimal dependencies
- Runs models on **CPU, CUDA, Metal, Vulkan, SYCL** backends
- Supports **GGUF** format — the standard for quantized local models
- Powers tools like Ollama, LM Studio, Jan, GPT4All, and many more
- Achieves near-native performance on consumer GPUs

**Why use llama.cpp directly?**
- Maximum control over inference parameters
- Lowest latency and highest throughput
- Embedded and edge device deployment
- Building custom applications
- Understanding how local LLM inference actually works

---

## Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **RAM** | 4 GB (1B models) | 16+ GB |
| **GPU VRAM** | 4 GB (optional) | 8+ GB |
| **Storage** | 5 GB | 50+ GB SSD |
| **Compiler** | GCC 11+, Clang 14+, MSVC 2022+ | Latest |
| **CMake** | 3.14+ | 3.21+ |

---

## Building from Source

### Prerequisites

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install -y build-essential cmake git

# For CUDA support
sudo apt install -y nvidia-cuda-toolkit

# For Vulkan support
sudo apt install -y libvulkan-dev glslang-tools
```

**macOS:**
```bash
# Install Xcode Command Line Tools
xcode-select --install

# Install CMake
brew install cmake

# Metal is built-in on macOS — no extra setup needed
```

**Windows:**
```powershell
# Install Visual Studio 2022 with C++ workload
# Install CMake: https://cmake.org/download/
# Install Git: https://git-scm.com/download/win

# Or use MSYS2/MinGW
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake make git
```

### Build (CPU only)

```bash
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp

cmake -B build
cmake --build build --config Release -j$(nproc)

# Verify
./build/bin/llama-cli --version
```

### Build with CUDA (NVIDIA GPU)

```bash
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)
```

### Build with Metal (Apple Silicon)

```bash
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release -j$(sysctl -n hw.ncpu)
```

### Build with Vulkan (AMD/Intel GPUs)

```bash
cmake -B build -DGGML_VULKAN=ON
cmake --build build --config Release -j$(nproc)
```

### Build with Multiple Backends

```bash
# CUDA + Vulkan
cmake -B build -DGGML_CUDA=ON -DGGML_VULKAN=ON

# CUDA + OpenBLAS (faster CPU fallback)
cmake -B build -DGGML_CUDA=ON -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS
```

### CMake Build Options Reference

| Option | Default | Description |
|--------|---------|-------------|
| `GGML_CUDA` | OFF | NVIDIA CUDA support |
| `GGML_METAL` | OFF | Apple Metal support |
| `GGML_VULKAN` | OFF | Vulkan support |
| `GGML_SYCL` | OFF | Intel SYCL support |
| `GGML_BLAS` | OFF | BLAS acceleration for CPU |
| `GGML_OPENMP` | ON | OpenMP parallelism |
| `BUILD_SHARED_LIBS` | ON | Build shared libraries |
| `LLAMA_BUILD_TESTS` | OFF | Build test suite |
| `LLAMA_BUILD_EXAMPLES` | ON | Build example programs |

---

## Downloading Models

### Using huggingface-cli

```bash
pip install huggingface_hub

# Download a specific GGUF file
huggingface-cli download \
  bartowski/Llama-3.2-3B-Instruct-GGUF \
  Llama-3.2-3B-Instruct-Q4_K_M.gguf \
  --local-dir models/

# Download Qwen 2.5 7B
huggingface-cli download \
  Qwen/Qwen2.5-7B-Instruct-GGUF \
  qwen2.5-7b-instruct-q4_k_m.gguf \
  --local-dir models/
```

### Popular GGUF Sources

| Repository | Models |
|------------|--------|
| `bartowski/*-GGUF` | Wide variety, well-tested |
| `TheBloke/*-GGUF` | Community standard (legacy) |
| `Qwen/*-GGUF` | Official Qwen GGUFs |
| `google/gemma-*-GGUF` | Official Gemma GGUFs |
| `mradermacher/*-GGUF` | Comprehensive collection |

### Converting Models to GGUF

```bash
# Convert a Hugging Face model to GGUF
python convert_hf_to_gguf.py \
  /path/to/huggingface/model \
  --outfile model-f16.gguf \
  --outtype f16

# Then quantize
./build/bin/llama-quantize \
  model-f16.gguf \
  model-q4_k_m.gguf \
  Q4_K_M
```

---

## Running Inference

### Interactive Chat

```bash
./build/bin/llama-cli \
  -m models/Llama-3.2-3B-Instruct-Q4_K_M.gguf \
  -c 4096 \
  -ngl 99 \
  --chat-template llama3 \
  -cnv
```

**Key flags:**
- `-m`: Model file path
- `-c`: Context size (number of tokens)
- `-ngl`: Number of layers to offload to GPU (99 = all)
- `--chat-template`: Prompt template format
- `-cnv`: Conversation mode (interactive chat)

### Single Prompt (Non-Interactive)

```bash
./build/bin/llama-cli \
  -m models/Llama-3.2-3B-Instruct-Q4_K_M.gguf \
  -c 2048 \
  -ngl 99 \
  -p "Explain the theory of relativity in simple terms:" \
  -n 512 \
  --temp 0.7 \
  --top-p 0.9
```

### Inference Parameters

| Flag | Default | Description |
|------|---------|-------------|
| `-n` / `--n-predict` | -1 (infinite) | Max tokens to generate |
| `--temp` | 0.8 | Temperature |
| `--top-k` | 40 | Top-K sampling |
| `--top-p` | 0.95 | Nucleus sampling |
| `--repeat-penalty` | 1.0 | Repetition penalty |
| `--repeat-last-n` | 64 | Lookback for repetition |
| `--seed` | -1 (random) | RNG seed for reproducibility |
| `--threads` | auto | Number of CPU threads |
| `--flash-attn` | OFF | Flash attention |
| `-ngl` | 0 | GPU offload layers |
| `-c` | 2048 | Context length |
| `--mlock` | OFF | Lock model in RAM |

### Batch Processing

```bash
# Process multiple prompts from a file
./build/bin/llama-cli \
  -m models/model.gguf \
  -f prompts.txt \
  -n 256 \
  --temp 0.3 \
  --log-disable \
  -o output.txt
```

### Benchmarking Mode

```bash
# Prompt processing speed
./build/bin/llama-bench \
  -m models/Llama-3.2-3B-Instruct-Q4_K_M.gguf \
  -ngl 99 \
  -t 8 \
  -n 128 \
  -p 512
```

---

## Built-in Server

llama.cpp includes a built-in OpenAI-compatible HTTP server.

### Starting the Server

```bash
./build/bin/llama-server \
  -m models/Llama-3.2-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \
  -c 4096 \
  --chat-template llama3
```

### API Endpoints

```bash
# Health check
curl http://localhost:8080/health

# List models
curl http://localhost:8080/v1/models

# Chat completion (OpenAI-compatible)
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [
      {"role": "user", "content": "Hello!"}
    ],
    "temperature": 0.7,
    "max_tokens": 200
  }'

# Text completion
curl http://localhost:8080/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "prompt": "Once upon a time",
    "max_tokens": 100
  }'

# Embeddings
curl http://localhost:8080/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{
    "model": "embedding-model",
    "input": "Hello world"
  }'
```

### Server Configuration

```bash
./build/bin/llama-server \
  -m models/model.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \            # GPU layers
  -c 8192 \            # Context size
  -np 4 \              # Parallel requests (slots)
  --chat-template llama3 \
  --flash-attn \       # Flash attention
  --cont-batching \    # Continuous batching
  --metrics \          # Prometheus metrics at /metrics
  --log-format json \  # JSON logging
  --path ./public      # Serve static files (web UI)
```

---

## Python Bindings

### llama-cpp-python

```bash
pip install llama-cpp-python

# With CUDA support
CMAKE_ARGS="-DGGML_CUDA=ON" pip install llama-cpp-python

# With Metal support (macOS)
CMAKE_ARGS="-DGGML_METAL=ON" pip install llama-cpp-python
```

### Basic Usage

```python
from llama_cpp import Llama

llm = Llama(
    model_path="models/Llama-3.2-3B-Instruct-Q4_K_M.gguf",
    n_ctx=4096,
    n_gpu_layers=99,       # Offload all layers to GPU
    verbose=False
)

# Text completion
output = llm(
    "The meaning of life is",
    max_tokens=256,
    temperature=0.7,
    top_p=0.9,
    echo=True
)
print(output["choices"][0]["text"])
```

### Chat Format

```python
from llama_cpp import Llama

llm = Llama(
    model_path="models/Llama-3.2-3B-Instruct-Q4_K_M.gguf",
    n_ctx=4096,
    n_gpu_layers=99,
    chat_format="llama-3",
    verbose=False
)

response = llm.create_chat_completion(
    messages=[
        {"role": "system", "content": "You are a helpful coding assistant."},
        {"role": "user", "content": "Write a Python function to sort a list."}
    ],
    temperature=0.3,
    max_tokens=500
)

print(response["choices"][0]["message"]["content"])
```

### Streaming

```python
stream = llm.create_chat_completion(
    messages=[{"role": "user", "content": "Explain recursion"}],
    stream=True,
    max_tokens=300
)

for chunk in stream:
    delta = chunk["choices"][0]["delta"]
    if "content" in delta:
        print(delta["content"], end="", flush=True)
```

### OpenAI-Compatible Server via Python

```python
from llama_cpp import Llama
from llama_cpp.server.app import create_app

llm = Llama(
    model_path="models/model.gguf",
    n_ctx=4096,
    n_gpu_layers=99
)

app = create_app(llm=llm)

# Run with: uvicorn your_app:app --host 0.0.0.0 --port 8000
```

---

## CUDA / Metal / Vulkan Backends

### CUDA Performance Tuning

```bash
# Check CUDA compute capability
nvidia-smi --query-gpu=compute_cap --format=csv

# Build with specific CUDA architectures
cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES="86;89"
# RTX 30xx = 86, RTX 40xx = 89, RTX 50xx = 100

# Flash attention (faster, less VRAM)
./build/bin/llama-cli -m model.gguf -ngl 99 --flash-attn

# Monitor GPU usage
watch -n 0.5 nvidia-smi
```

### Metal (macOS) Tips

```bash
# M1/M2/M3/M4 all use Metal automatically when built with -DGGML_METAL=ON

# Check Metal is active
./build/bin/llama-cli -m model.gguf -ngl 99 -p "Hello" 2>&1 | grep -i metal

# Metal works best with models that fit entirely in unified memory
# M1 (8GB): 7B Q4 models
# M2 Pro (16GB): 13B Q4 models
# M3 Max (64GB): 70B Q4 models
```

### Vulkan Tips (AMD/Intel)

```bash
# Verify Vulkan support
vulkaninfo | grep deviceName

# Build with Vulkan
cmake -B build -DGGML_VULKAN=ON
cmake --build build --config Release -j$(nproc)

# Check Vulkan is active at runtime
./build/bin/llama-cli -m model.gguf -ngl 99 -p "Hello" 2>&1 | grep -i vulkan
```

---

## Quantization Guide

### Available Quantization Types

```bash
# List all quantization options
./build/bin/llama-quantize --help
```

| Type | Bits/Weight | Quality | Speed | Use Case |
|------|-------------|---------|-------|----------|
| `Q2_K` | 2.6 | Low | Fast | Extreme memory constraint |
| `Q3_K_S` | 3.2 | Low+ | Fast | Very low memory |
| `Q3_K_M` | 3.5 | OK | Fast | Low memory, acceptable quality |
| `Q4_0` | 4.0 | Good | Fast | Legacy balanced |
| `Q4_K_S` | 4.3 | Good | Fast | Good default |
| `Q4_K_M` | 4.5 | Good+ | Fast | **Recommended default** |
| `Q5_0` | 5.0 | Better | Medium | Higher quality |
| `Q5_K_S` | 5.3 | Better | Medium | High quality, moderate size |
| `Q5_K_M` | 5.5 | Better+ | Medium | **Best quality/size ratio** |
| `Q6_K` | 6.0 | Great | Slower | Near-lossless |
| `Q8_0` | 8.0 | Excellent | Slower | Minimal quality loss |
| `F16` | 16.0 | Lossless | Slowest | Maximum quality |
| `IQ2_XXS` | 2.1 | Fair | Fast | Importance matrix quant |
| `IQ3_XXS` | 3.1 | OK | Fast | Importance matrix quant |
| `IQ4_XS` | 4.1 | Good | Fast | Importance matrix quant |

### Quantizing a Model

```bash
# Step 1: Convert HF model to GGUF F16
python convert_hf_to_gguf.py ./hf-model --outfile model-f16.gguf --outtype f16

# Step 2: Quantize to desired level
./build/bin/llama-quantize model-f16.gguf model-q4_k_m.gguf Q4_K_M

# Step 3: Verify
./build/bin/llama-cli -m model-q4_k_m.gguf -p "Hello" -n 10
```

### Importance Matrix (imatrix) Quantization

```bash
# Generate importance matrix from calibration data
./build/bin/llama-imatrix \
  -m model-f16.gguf \
  -f calibration-data.txt \
  -o imatrix.dat \
  --chunks 100

# Quantize with imatrix for better quality
./build/bin/llama-quantize \
  --imatrix imatrix.dat \
  model-f16.gguf \
  model-iq4_xs.gguf \
  IQ4_XS
```

---

## Benchmarking

### Quick Benchmark

```bash
# llama-bench: Built-in benchmarking tool
./build/bin/llama-bench \
  -m models/model.gguf \
  -ngl 99 \
  -t 8 \
  -p 512 \
  -n 128

# Output:
# model                          pp512 t/s    pp128 t/s    prompt eval     eval
# Llama-3.2-3B-Q4_K_M.gguf      1542.32      98.45        331.26 ms       1300.14 ms
```

### Benchmarking Script

```bash
#!/bin/bash
# benchmark.sh - Compare different models and quantizations

MODELS=(
  "models/llama-3.2-3b-q4_k_m.gguf"
  "models/qwen2.5-7b-q4_k_m.gguf"
  "models/deepseek-r1-7b-q4_k_m.gguf"
)

for model in "${MODELS[@]}"; do
  echo "=== Benchmarking: $(basename $model) ==="
  ./build/bin/llama-bench \
    -m "$model" \
    -ngl 99 \
    -p 512 -n 128 \
    -r 3  # 3 runs for averaging
  echo ""
done
```

---

## Advanced Usage

### System Prompt with File

```bash
# Create a system prompt file
cat > system-prompt.txt << 'EOF'
You are an expert Linux systems administrator.
You provide concise, accurate commands and explanations.
Always include safety warnings for destructive operations.
EOF

./build/bin/llama-cli \
  -m models/model.gguf \
  --system-prompt-file system-prompt.txt \
  -cnv \
  -c 4096 \
  -ngl 99
```

### Grammar-Constrained Output (GBNF)

```bash
# Define a JSON output grammar
cat > json.gbnf << 'EOF'
root   ::= object
value  ::= object | array | string | number | ("true" | "false" | "null")
object ::= "{" ws (string ":" ws value ("," ws string ":" ws value)*)? "}"
array  ::= "[" ws (value ("," ws value)*)? "]"
string ::= "\"" ([^"\\] | "\\" (["\\/bfnrt] | "u" [0-9a-fA-F] {4}))* "\""
number ::= ("-"? ([0-9] | [1-9] [0-9]*)) ("." [0-9]+)? (("e" | "E") ("+" | "-")? [0-9]+)?
ws     ::= ([ \t\n] ws)?
EOF

./build/bin/llama-cli \
  -m models/model.gguf \
  -p "List 3 programming languages with their years of creation as JSON:" \
  -n 200 \
  --grammar-file json.gbnf \
  -ngl 99
```

### Speculative Decoding

```bash
# Use a small "draft" model to speed up a larger "target" model
./build/bin/llama-speculative \
  -m models/llama-3.1-70b-q4.gguf \   # Target (large)
  -md models/llama-3.2-3b-q8.gguf \    # Draft (small)
  -p "Explain quantum computing:" \
  -n 512 \
  -ngl 99
```

### Multiple Models in Server

```bash
# Serve multiple models (alias approach)
./build/bin/llama-server \
  -m models/llama-3.2-3b-q4.gguf \
  --alias gpt-3.5-turbo \
  --host 0.0.0.0 --port 8080 \
  -ngl 99
```

---

## Troubleshooting

### Common Issues

**1. Build fails with CUDA errors**
```bash
# Ensure CUDA toolkit is installed
nvcc --version

# Set CUDA path explicitly
cmake -B build -DGGML_CUDA=ON \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc

# Or on Windows
cmake -B build -DGGML_CUDA=ON ^
  -DCMAKE_CUDA_COMPILER="C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v12.x/bin/nvcc.exe"
```

**2. "CUDA error: out of memory"**
```bash
# Reduce GPU layers
./build/bin/llama-cli -m model.gguf -ngl 20  # Instead of 99

# Use a smaller quantization
./build/bin/llama-quantize model-f16.gguf model-q4_0.gguf Q4_0
```

**3. Metal shader compilation error**
```bash
# Clean and rebuild
rm -rf build
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release
```

**4. Very slow CPU inference**
```bash
# Set correct thread count
./build/bin/llama-cli -m model.gguf -t $(nproc) -p "Hello"

# Enable OpenMP
export OMP_NUM_THREADS=$(nproc)
export OMP_PROC_BIND=close
export OMP_PLACES=cores
```

**5. "Invalid model file" error**
```bash
# Verify model integrity
./build/bin/llama-cli -m model.gguf --verbose 2>&1 | head -5

# Re-download if corrupted
huggingface-cli download ...
```

---

## 中文版本

### 简介

llama.cpp 是一个用纯 C/C++ 实现的大语言模型推理引擎，是 Ollama、LM Studio 等工具的底层基础。它可以在消费级硬件上高效运行模型，无需 Python 环境。

### 从源码编译

```bash
# Linux
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build -DGGML_CUDA=ON  # 如果有 NVIDIA GPU
cmake --build build --config Release -j$(nproc)

# macOS（自动使用 Metal）
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release
```

### 下载模型

```bash
pip install huggingface_hub
huggingface-cli download \
  Qwen/Qwen2.5-7B-Instruct-GGUF \
  qwen2.5-7b-instruct-q4_k_m.gguf \
  --local-dir models/
```

### 运行推理

```bash
# 交互式聊天
./build/bin/llama-cli \
  -m models/qwen2.5-7b-instruct-q4_k_m.gguf \
  -c 4096 -ngl 99 \
  --chat-template chatml \
  -cnv

# 启动 API 服务器
./build/bin/llama-server \
  -m models/model.gguf \
  --host 0.0.0.0 --port 8080 \
  -ngl 99 --chat-template chatml
```

### Python 绑定

```python
from llama_cpp import Llama

llm = Llama(
    model_path="models/qwen2.5-7b-instruct-q4_k_m.gguf",
    n_ctx=4096,
    n_gpu_layers=99,
    chat_format="chatml"
)

response = llm.create_chat_completion(
    messages=[{"role": "user", "content": "你好！"}]
)
print(response["choices"][0]["message"]["content"])
```

### 量化指南

| 量化类型 | 位宽 | 质量 | 用途 |
|---------|------|------|------|
| Q4_K_M | 4.5 bit | 好 | **推荐默认** |
| Q5_K_M | 5.5 bit | 更好 | 质量优先 |
| Q6_K | 6 bit | 很好 | 接近无损 |
| Q8_0 | 8 bit | 极好 | 最小质量损失 |

---

*Last updated: 2025-01 | [llama.cpp GitHub](https://github.com/ggerganov/llama.cpp) | [GGUF Spec](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md)*
