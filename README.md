[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Open Source LLM Guide

### Run AI models on your own hardware. 10 practical guides from setup to production deployment.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## What is this?

A curated collection of practical, hands-on guides for running Large Language Models locally. Whether you're a developer wanting a private AI assistant, a researcher exploring open-source models, or an engineer building production inference pipelines — this guide has you covered.

**No cloud APIs. No data sharing. Full control.**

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
├── README.zh.md                       # Chinese version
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

*Inspired by the community that made [Ollama](https://github.com/ollama/ollama) a 178k-star project. Built for everyone who wants to run AI on their own terms.*
