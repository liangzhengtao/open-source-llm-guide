[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

# 开源 LLM 指南 — Open Source LLM Guide

### 在你自己的硬件上运行 AI 模型。10 篇实用指南，从安装到生产部署。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 简介

这是一个精心策划的本地运行大语言模型实用指南集合。无论你是想要私密 AI 助手的开发者、探索开源模型的研究人员，还是构建生产推理管线的工程师——这里都有你需要的内容。

**无需云端 API。无需共享数据。完全控制。**

---

## 指南列表

| # | 指南 | 说明 |
|---|------|------|
| 1 | [Ollama 安装](guides/ollama-setup.md) | 最简单的本地 LLM 运行方式——安装、拉取模型、聊天 |
| 2 | [LM Studio](guides/lm-studio.md) | 桌面图形界面，下载、管理和聊天 |
| 3 | [llama.cpp](guides/llama-cpp.md) | 从源码编译 C/C++ 推理引擎——极致性能 |
| 4 | [vLLM 部署](guides/vllm-deployment.md) | 生产级 LLM 服务，含 PagedAttention 和连续批处理 |
| 5 | [模型量化](guides/quantization.md) | GGUF、GPTQ、AWQ、EXL2——在小显存 GPU 上运行大模型 |
| 6 | [微调](guides/fine-tuning.md) | LoRA、QLoRA、全量微调——让模型适配你的领域 |
| 7 | [RAG 搭建](guides/rag-setup.md) | 用本地 LLM 构建检索增强生成管线 |
| 8 | [GPU 选购](guides/gpu-selection.md) | 选择合适的 GPU——基准测试、显存图表、购买指南 |
| 9 | [模型对比](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma——基准测试与推荐 |
| 10 | [API 兼容](guides/api-compatibility.md) | OpenAI 兼容的本地服务器——零代码修改从 OpenAI 迁移 |

---

## 快速开始

### 最快方式：Ollama（1 分钟）

```bash
# 安装
curl -fsSL https://ollama.com/install.sh | sh

# 运行模型
ollama run qwen2.5:7b

# 就这样，你已经在运行本地 LLM 了。
```

### Python（OpenAI 兼容）

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

response = client.chat.completions.create(
    model="qwen2.5:7b",
    messages=[{"role": "user", "content": "你好！"}]
)
print(response.choices[0].message.content)
```

---

## 适合谁？

| 你是... | 从这里开始 |
|---------|-----------|
| **本地 LLM 新手** | [Ollama 安装](guides/ollama-setup.md) → [模型对比](guides/model-comparison.md) |
| **想要图形界面** | [LM Studio](guides/lm-studio.md) |
| **构建 API 服务** | [vLLM 部署](guides/vllm-deployment.md) → [API 兼容](guides/api-compatibility.md) |
| **硬件有限** | [模型量化](guides/quantization.md) → [GPU 选购](guides/gpu-selection.md) |
| **想微调模型** | [微调](guides/fine-tuning.md) |
| **构建知识库** | [RAG 搭建](guides/rag-setup.md) |
| **需要极致性能** | [llama.cpp](guides/llama-cpp.md) → [GPU 选购](guides/gpu-selection.md) |
| **从 OpenAI API 迁移** | [API 兼容](guides/api-compatibility.md) |

---

## 硬件需求速查

| 模型大小 | 内存（Q4） | 显存（Q4） | 参考硬件 |
|---------|-----------|-----------|---------|
| 1B-3B | 2-4 GB | 2-4 GB | 普通笔记本 |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> 详细推荐请参阅 [GPU 选购指南](guides/gpu-selection.md)。

---

## 推荐模型

| 模型 | 最佳用途 | 大小 | 协议 |
|------|---------|------|------|
| **Qwen 2.5** | 多语言、编程 | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | 通用 | 1B-405B | Llama 3.x |
| **DeepSeek R1** | 推理、数学 | 1.5B-671B | MIT（蒸馏版） |
| **Gemma 2** | 高效推理 | 2B-27B | Gemma |
| **Mistral** | 快速、欧洲团队 | 7B-123B | Apache 2.0 |
| **Phi-3.5** | 小而强大 | 3.8B-14B | MIT |

> 基准测试请参阅 [模型对比指南](guides/model-comparison.md)。

---

## 项目结构

```
open-source-llm-guide/
├── README.md                          # 英文版
├── README.zh.md                       # 中文版
├── LICENSE                            # MIT 许可证
├── CONTRIBUTING.md                    # 贡献指南
├── SECURITY.md                        # 安全政策
├── CODE_OF_CONDUCT.md                 # 社区准则
├── CHANGELOG.md                       # 版本历史
├── guides/
│   ├── ollama-setup.md               # 指南 1：Ollama
│   ├── lm-studio.md                  # 指南 2：LM Studio
│   ├── llama-cpp.md                  # 指南 3：llama.cpp
│   ├── vllm-deployment.md            # 指南 4：vLLM
│   ├── quantization.md               # 指南 5：量化
│   ├── fine-tuning.md                # 指南 6：微调
│   ├── rag-setup.md                  # 指南 7：RAG
│   ├── gpu-selection.md              # 指南 8：GPU 选购
│   ├── model-comparison.md           # 指南 9：模型对比
│   └── api-compatibility.md          # 指南 10：API 兼容
└── .github/
    ├── workflows/ci.yml              # CI 工作流
    ├── ISSUE_TEMPLATE/               # Issue 模板
    └── pull_request_template.md      # PR 模板
```

---

## 贡献

欢迎贡献！请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南。

贡献方式：
- 修复错误或过时信息
- 添加你的硬件基准测试数据
- 翻译指南到其他语言
- 添加新指南（如 Apple MLX、TensorRT-LLM、SGLang）

---

## 社区

- **GitHub Discussions：** 提问、分享经验
- **Issues：** 报告 Bug、功能请求
- **Pull Requests：** 贡献改进

---

## 许可证

本项目采用 [MIT 许可证](LICENSE)。

---

## Star 历史

如果你觉得这个指南有帮助，请给我们一个 Star！

---

*受 [Ollama](https://github.com/ollama/ollama) 社区启发，这个178K星标的项目证明了本地 AI 的力量。为每一个想按自己的方式运行 AI 的人而建。*
