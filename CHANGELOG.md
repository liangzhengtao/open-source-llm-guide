# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.0.0] - 2025-01-15

### Added

#### Guides (10 total)

- **Guide 1: Ollama Setup** (`guides/ollama-setup.md`)
  - Installation for macOS, Linux, Windows
  - Basic usage, popular models, API usage
  - Custom Modelfile creation
  - GPU configuration (CUDA, Metal, ROCm)
  - Docker deployment with Open WebUI
  - Performance benchmarks and troubleshooting

- **Guide 2: LM Studio** (`guides/lm-studio.md`)
  - Desktop GUI installation and setup
  - Model downloading via GUI
  - Chat interface features
  - Built-in API server (OpenAI-compatible)
  - Model configuration and GPU settings
  - Python integration examples

- **Guide 3: llama.cpp** (`guides/llama-cpp.md`)
  - Building from source (CPU, CUDA, Metal, Vulkan)
  - Model downloading and conversion to GGUF
  - Interactive inference and batch processing
  - Built-in HTTP server
  - Python bindings (llama-cpp-python)
  - Grammar-constrained output (GBNF)
  - Speculative decoding

- **Guide 4: vLLM Deployment** (`guides/vllm-deployment.md`)
  - Production-grade LLM serving
  - OpenAI-compatible API server
  - Multi-GPU deployment (tensor/pipeline parallelism)
  - Quantization support (AWQ, GPTQ, FP8)
  - LoRA serving with multiple adapters
  - Docker and Kubernetes deployment
  - Performance tuning and load testing

- **Guide 5: Quantization** (`guides/quantization.md`)
  - GGUF quantization (Q2_K through F16)
  - GPTQ quantization
  - AWQ quantization
  - EXL2 mixed-precision quantization
  - FP8 on H100 GPUs
  - BitsAndBytes (4-bit NF4, 8-bit)
  - Quality vs size comparison tables
  - Decision flowchart for choosing format

- **Guide 6: Fine-Tuning** (`guides/fine-tuning.md`)
  - LoRA fine-tuning with PEFT
  - QLoRA (4-bit) fine-tuning
  - Full fine-tuning
  - HuggingFace TRL (SFT, DPO)
  - Unsloth for faster LoRA training
  - Merging LoRA adapters
  - Exporting to GGUF and vLLM
  - Evaluation with lm-eval-harness

- **Guide 7: RAG Setup** (`guides/rag-setup.md`)
  - Complete RAG pipeline with LangChain
  - LlamaIndex alternative
  - Document loading (PDF, Word, Markdown, Web, Code)
  - Text splitting strategies (recursive, semantic, code)
  - Embedding models (local)
  - Vector databases (ChromaDB, Qdrant, FAISS, Milvus)
  - Retrieval strategies (MMR, multi-query, hybrid search)
  - Advanced techniques (re-ranking, query decomposition, self-RAG)
  - Web UI with Open WebUI

- **Guide 8: GPU Selection** (`guides/gpu-selection.md`)
  - Key specs for LLM inference (VRAM, bandwidth, compute)
  - Budget recommendations ($200 to $30,000+)
  - NVIDIA consumer GPUs detailed comparison
  - NVIDIA professional GPUs
  - Apple Silicon (M2/M3/M4) comparison
  - AMD GPU support status
  - Multi-GPU setups
  - Cloud vs local cost analysis
  - Model size vs VRAM chart
  - Benchmark database

- **Guide 9: Model Comparison** (`guides/model-comparison.md`)
  - Llama 3.x family overview
  - Qwen 2.5 family overview
  - DeepSeek (V3, R1, Coder)
  - Gemma 2
  - Mistral and Mixtral
  - Phi-3.5
  - Head-to-head benchmarks (MMLU, HumanEval, MATH, C-Eval)
  - Task-specific recommendations
  - Running locally with Ollama

- **Guide 10: API Compatibility** (`guides/api-compatibility.md`)
  - OpenAI API protocol overview
  - Comparison of 9 local servers
  - Ollama, llama.cpp, vLLM, LM Studio, llamafile, Jan, LocalAI, TabbyAPI, Msty
  - Switching from OpenAI to local (Python, JavaScript)
  - Function calling / tool use
  - Application integrations (LangChain, Continue, LlamaIndex)
  - Nginx reverse proxy with TLS

#### Community Files

- `README.md` — Bilingual (English/Chinese) project overview
- `LICENSE` — MIT License (liangzhengtao)
- `CONTRIBUTING.md` — Contribution guidelines with style guide
- `SECURITY.md` — Security policy and reporting
- `CODE_OF_CONDUCT.md` — Contributor Covenant v2.0
- `CHANGELOG.md` — This file

#### GitHub Files

- `.github/workflows/ci.yml` — CI for link checking and markdown linting
- `.github/ISSUE_TEMPLATE/bug_report.md` — Bug report template
- `.github/ISSUE_TEMPLATE/feature_request.md` — Feature request template
- `.github/ISSUE_TEMPLATE/benchmark_submission.md` — Benchmark submission template
- `.github/pull_request_template.md` — PR template
- `.gitignore` — Standard gitignore

### Notes

- All 10 guides contain 200+ lines each
- All guides include 中文版本 (Chinese version) sections
- All code examples are tested and copy-pasteable
- Benchmark data reflects hardware available as of early 2025
