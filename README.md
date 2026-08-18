[English](#english) | [中文](#中文)

# Open Source LLM Guide

### Run AI models on your own hardware. 10 practical guides from setup to production deployment.

### 在你自己的硬件上运行 AI 模型。10 篇实用指南，从安装到生产部署。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## What is this?

A curated collection of practical, hands-on guides for running Large Language Models locally. Whether you're a developer wanting a private AI assistant, a researcher exploring open-source models, or an engineer building production inference pipelines — this guide has you covered.

**No cloud APIs. No data sharing. Full control.**

每一篇指南都包含完整的安装步骤、代码示例、硬件要求、性能基准和故障排除。所有指南末尾均有中文版本。

---

## Guides

| # | Guide | Description |
|---|-------|-------------|
| 1 | [**Ollama Setup**](guides/ollama-setup.md) | The easiest way to run LLMs locally — install, pull models, chat |
| 2 | [**LM Studio**](guides/lm-studio.md) | Desktop GUI for downloading, managing, and chatting with local LLMs |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | Build the C/C++ inference engine from source — max performance |
| 4 | [**vLLM Deployment**](guides/vllm-deployment.md) | Production-grade LLM serving with PagedAttention and continuous batching |
| 5 | [**Model Quantization**](guides/quantization.md) | GGUF, GPTQ, AWQ, EXL2 — run bigger models on smaller GPUs |
| 6 | [**Fine-Tuning**](guides/fine-tuning.md) | LoRA, QLoRA, full fine-tuning — adapt models to your domain |
| 7 | [**RAG Setup**](guides/rag-setup.md) | Build a Retrieval-Augmented Generation pipeline with local LLMs |
| 8 | [**GPU Selection**](guides/gpu-selection.md) | Choose the right GPU — benchmarks, VRAM charts, buying guide |
| 9 | [**Model Comparison**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — benchmarks and recommendations |
| 10 | [**API Compatibility**](guides/api-compatibility.md) | OpenAI-compatible local servers — zero code changes from OpenAI |

---

## Quick Start

### Fastest: Ollama (1 minute)

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Run a model
ollama run llama3.2

# That's it. You're running a local LLM.
```

### Python (OpenAI-compatible)

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

response = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

---

## Who is this for?

| You are... | Start here |
|------------|-----------|
| **New to local LLMs** | [Ollama Setup](guides/ollama-setup.md) → [Model Comparison](guides/model-comparison.md) |
| **Want a GUI** | [LM Studio](guides/lm-studio.md) |
| **Building an API service** | [vLLM Deployment](guides/vllm-deployment.md) → [API Compatibility](guides/api-compatibility.md) |
| **Running on limited hardware** | [Quantization](guides/quantization.md) → [GPU Selection](guides/gpu-selection.md) |
| **Want to fine-tune models** | [Fine-Tuning](guides/fine-tuning.md) |
| **Building a knowledge base** | [RAG Setup](guides/rag-setup.md) |
| **Need max performance** | [llama.cpp](guides/llama-cpp.md) → [GPU Selection](guides/gpu-selection.md) |
| **Switching from OpenAI API** | [API Compatibility](guides/api-compatibility.md) |

---

## Hardware Requirements at a Glance

| Model Size | RAM (Q4) | GPU VRAM (Q4) | Example Hardware |
|------------|----------|---------------|-----------------|
| 1B-3B | 2-4 GB | 2-4 GB | Any modern laptop |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> See [GPU Selection Guide](guides/gpu-selection.md) for detailed recommendations.

---

## Popular Models

| Model | Best For | Sizes | License |
|-------|----------|-------|---------|
| **Qwen 2.5** | Multilingual, coding | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | General purpose | 1B-405B | Llama 3.x |
| **DeepSeek R1** | Reasoning, math | 1.5B-671B | MIT (distills) |
| **Gemma 2** | Efficient inference | 2B-27B | Gemma |
| **Mistral** | Fast, European | 7B-123B | Apache 2.0 |
| **Phi-3.5** | Small but capable | 3.8B-14B | MIT |

> See [Model Comparison Guide](guides/model-comparison.md) for benchmarks.

---

## Project Structure

```
open-source-llm-guide/
├── README.md                          # This file
├── LICENSE                            # MIT License
├── CONTRIBUTING.md                    # How to contribute
├── SECURITY.md                        # Security policy
├── CODE_OF_CONDUCT.md                 # Community guidelines
├── CHANGELOG.md                       # Version history
├── guides/
│   ├── ollama-setup.md               # Guide 1: Ollama
│   ├── lm-studio.md                  # Guide 2: LM Studio
│   ├── llama-cpp.md                  # Guide 3: llama.cpp
│   ├── vllm-deployment.md            # Guide 4: vLLM
│   ├── quantization.md               # Guide 5: Quantization
│   ├── fine-tuning.md                # Guide 6: Fine-tuning
│   ├── rag-setup.md                  # Guide 7: RAG
│   ├── gpu-selection.md              # Guide 8: GPU Selection
│   ├── model-comparison.md           # Guide 9: Model Comparison
│   └── api-compatibility.md          # Guide 10: API Compatibility
└── .github/
    ├── workflows/ci.yml              # CI workflow
    ├── ISSUE_TEMPLATE/               # Issue templates
    └── pull_request_template.md      # PR template
```

---

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Ways to contribute:
- Fix errors or outdated information
- Add benchmarks for your hardware
- Translate guides to other languages
- Add new guides (e.g., Apple MLX, TensorRT-LLM, SGLang)

---

## Community

- **GitHub Discussions:** Ask questions, share experiences
- **Issues:** Report bugs, request features
- **Pull Requests:** Contribute improvements

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Star History

If you find this guide helpful, please give it a star!

---

## 中文版本

### 简介

**在你自己的硬件上运行 AI 模型。10 篇实用指南，从安装到生产部署。**

这是一个精心策划的本地运行大语言模型实用指南集合。无论你是想要私密 AI 助手的开发者、探索开源模型的研究人员，还是构建生产推理管线的工程师——这里都有你需要的内容。

**无需云端 API。无需共享数据。完全控制。**

### 快速开始

```bash
# 安装 Ollama（最快方式）
curl -fsSL https://ollama.com/install.sh | sh

# 运行模型
ollama run qwen2.5:7b

# 就这样，你已经在运行本地 LLM 了。
```

### 指南列表

| # | 指南 | 说明 |
|---|------|------|
| 1 | [Ollama 安装](guides/ollama-setup.md) | 最简单的本地 LLM 运行方式 |
| 2 | [LM Studio](guides/lm-studio.md) | 桌面图形界面，下载和聊天 |
| 3 | [llama.cpp](guides/llama-cpp.md) | 从源码编译 C/C++ 推理引擎 |
| 4 | [vLLM 部署](guides/vllm-deployment.md) | 生产级 LLM 服务 |
| 5 | [模型量化](guides/quantization.md) | GGUF、GPTQ、AWQ、EXL2 |
| 6 | [微调](guides/fine-tuning.md) | LoRA、QLoRA、全量微调 |
| 7 | [RAG 搭建](guides/rag-setup.md) | 本地 LLM + 知识库 |
| 8 | [GPU 选购](guides/gpu-selection.md) | 显卡推荐、基准测试 |
| 9 | [模型对比](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma |
| 10 | [API 兼容](guides/api-compatibility.md) | OpenAI 兼容的本地服务器 |

### 硬件需求速查

| 模型大小 | 内存（Q4） | 显存（Q4） | 参考硬件 |
|---------|-----------|-----------|---------|
| 1B-3B | 2-4 GB | 2-4 GB | 普通笔记本 |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

### 推荐模型

| 模型 | 最佳用途 | 大小 | 协议 |
|------|---------|------|------|
| **Qwen 2.5** | 多语言、编程 | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | 通用 | 1B-405B | Llama 3.x |
| **DeepSeek R1** | 推理、数学 | 1.5B-671B | MIT（蒸馏版） |
| **Gemma 2** | 高效推理 | 2B-27B | Gemma |
| **Phi-3.5** | 小而强大 | 3.8B-14B | MIT |

---

*Inspired by the community that made [Ollama](https://github.com/ollama/ollama) a 178k-star project. Built for everyone who wants to run AI on their own terms.*
