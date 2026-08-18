# Contributing to Open Source LLM Guide

Thank you for your interest in contributing! This project is a community resource and we welcome improvements from everyone.

## Ways to Contribute

### 1. Fix Errors
- Typos, broken links, outdated commands
- Incorrect hardware requirements or benchmarks
- Outdated model versions or download URLs

### 2. Add Benchmarks
- Test models on your hardware and share results
- Include: GPU model, RAM, model name, quantization, tokens/sec
- Format as a markdown table

### 3. Improve Guides
- Add missing steps or clarify instructions
- Add troubleshooting solutions you discovered
- Improve code examples

### 4. Translate
- Translate guides to other languages
- Add a `<language>` section at the end of any guide

### 5. Add New Guides
- New runtime (e.g., SGLang, TensorRT-LLM, Apple MLX)
- New model family coverage
- New use case (e.g., voice agents, image generation)

---

## How to Contribute

### Step 1: Fork & Clone

```bash
git clone https://github.com/YOUR_USERNAME/open-source-llm-guide.git
cd open-source-llm-guide
```

### Step 2: Create a Branch

```bash
git checkout -b fix/your-change-description
# Examples:
#   fix/ollama-install-command
#   feat/add-sglang-guide
#   bench/rtx4070-qwen25-7b
```

### Step 3: Make Changes

- Edit the relevant guide file(s)
- Follow the existing format and structure
- Include code examples where applicable
- Add benchmarks with hardware details

### Step 4: Submit a Pull Request

```bash
git add .
git commit -m "Brief description of changes"
git push origin fix/your-change-description
```

Then open a Pull Request on GitHub.

---

## Style Guide

### Guide Format

Each guide should follow this structure:

```markdown
# Title

> One-line description

---

## Table of Contents
- [Section 1](#section-1)
...

## What is X?
Brief introduction (2-3 paragraphs)

## Hardware Requirements
Table format

## Installation
Step-by-step with code blocks

## Basic Usage
Code examples

## Advanced Features
Detailed options

## Performance Benchmarks
Tables with hardware details

## Troubleshooting
Common issues and solutions

## 中文版本
Chinese translation of key sections
```

### Code Examples

- Use fenced code blocks with language hints
- Include comments explaining each step
- Make examples copy-pasteable
- Test examples before submitting

### Benchmarks

Always include:
- GPU model and VRAM
- RAM amount
- Model name and quantization
- Metric (tokens/sec, latency, etc.)
- Number of runs for averaging

Format:
```markdown
| Model | GPU | pp512 t/s | gen t/s | VRAM |
|-------|-----|-----------|---------|------|
| Llama 3.2 3B Q4 | RTX 4090 | 3500 | 160 | 2.5 GB |
```

### Writing Style

- Be direct and concise
- Use active voice
- Avoid marketing language
- Include "why" not just "how"
- Use tables for comparisons

---

## Reporting Issues

### Bug Reports

Include:
- Guide name and section
- What you expected
- What actually happened
- Your hardware (GPU, RAM, OS)
- Steps to reproduce

### Feature Requests

Include:
- What you want to add/change
- Why it's useful
- Any references or sources

---

## Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md). We expect all contributors to follow it.

---

## Questions?

Open a [GitHub Discussion](https://github.com/liangzhengtao/open-source-llm-guide/discussions) for questions about contributing.

---

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

## 中文版本

### 贡献方式

1. **修复错误** — 错别字、过时的命令、错误的链接
2. **添加基准测试** — 在你的硬件上测试模型并分享结果
3. **改进指南** — 添加缺失步骤或澄清说明
4. **翻译** — 将指南翻译为其他语言
5. **新增指南** — 新的运行时、模型或用例

### 提交流程

```bash
# 1. Fork 并克隆
git clone https://github.com/你的用户名/open-source-llm-guide.git

# 2. 创建分支
git checkout -b fix/修改描述

# 3. 修改并提交
git add . && git commit -m "修改说明"
git push origin fix/修改描述

# 4. 在 GitHub 上创建 Pull Request
```

感谢你的贡献！
