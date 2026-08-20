[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Guia de LLMs Open Source

### Execute modelos de IA no seu próprio hardware. 10 guias práticos da configuração ao deploy em produção.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## O que é isso?

Uma coleção curada de guias práticos e hands-on para executar Large Language Models localmente. Seja você um desenvolvedor querendo um assistente de IA privado, um pesquisador explorando modelos open source, ou um engenheiro construindo pipelines de inferência em produção — este guia tem tudo que você precisa.

**Sem APIs na nuvem. Sem compartilhamento de dados. Controle total.**

---

## Guias

| # | Guia | Descrição |
|---|------|-----------|
| 1 | [**Configuração Ollama**](guides/ollama-setup.md) | A maneira mais fácil de executar LLMs localmente — instale, baixe modelos, converse |
| 2 | [**LM Studio**](guides/lm-studio.md) | GUI desktop para baixar, gerenciar e conversar com LLMs locais |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | Compile o motor de inferência C/C++ a partir do código-fonte — máximo desempenho |
| 4 | [**Deploy vLLM**](guides/vllm-deployment.md) | Servindo LLMs em nível de produção com PagedAttention e batching contínuo |
| 5 | [**Quantização de Modelos**](guides/quantization.md) | GGUF, GPTQ, AWQ, EXL2 — execute modelos maiores em GPUs menores |
| 6 | [**Fine-Tuning**](guides/fine-tuning.md) | LoRA, QLoRA, fine-tuning completo — adapte modelos ao seu domínio |
| 7 | [**Configuração RAG**](guides/rag-setup.md) | Construa um pipeline de Retrieval-Augmented Generation com LLMs locais |
| 8 | [**Seleção de GPU**](guides/gpu-selection.md) | Escolha a GPU certa — benchmarks, gráficos de VRAM, guia de compra |
| 9 | [**Comparação de Modelos**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — benchmarks e recomendações |
| 10 | [**Compatibilidade de API**](guides/api-compatibility.md) | Servidores locais compatíveis com OpenAI — zero alterações no código |

---

## Início Rápido

### Mais rápido: Ollama (1 minuto)

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Run a model
ollama run llama3.2

# That's it. You're running a local LLM.
```

### Python (compatível com OpenAI)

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

## Para quem é isso?

| Você é... | Comece aqui |
|-----------|------------|
| **Novo em LLMs locais** | [Configuração Ollama](guides/ollama-setup.md) → [Comparação de Modelos](guides/model-comparison.md) |
| **Quer uma GUI** | [LM Studio](guides/lm-studio.md) |
| **Construindo um serviço de API** | [Deploy vLLM](guides/vllm-deployment.md) → [Compatibilidade de API](guides/api-compatibility.md) |
| **Executando em hardware limitado** | [Quantização](guides/quantization.md) → [Seleção de GPU](guides/gpu-selection.md) |
| **Quer fazer fine-tuning** | [Fine-Tuning](guides/fine-tuning.md) |
| **Construindo uma base de conhecimento** | [Configuração RAG](guides/rag-setup.md) |
| **Precisa de máximo desempenho** | [llama.cpp](guides/llama-cpp.md) → [Seleção de GPU](guides/gpu-selection.md) |
| **Migrando da API OpenAI** | [Compatibilidade de API](guides/api-compatibility.md) |

---

## Requisitos de Hardware Resumidos

| Tamanho do Modelo | RAM (Q4) | GPU VRAM (Q4) | Hardware Exemplo |
|-------------------|----------|---------------|-----------------|
| 1B-3B | 2-4 GB | 2-4 GB | Qualquer laptop moderno |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> Veja o [Guia de Seleção de GPU](guides/gpu-selection.md) para recomendações detalhadas.

---

## Modelos Populares

| Modelo | Melhor Para | Tamanhos | Licença |
|--------|------------|----------|---------|
| **Qwen 2.5** | Multilíngue, programação | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | Uso geral | 1B-405B | Llama 3.x |
| **DeepSeek R1** | Raciocínio, matemática | 1.5B-671B | MIT (distills) |
| **Gemma 2** | Inferência eficiente | 2B-27B | Gemma |
| **Mistral** | Rápido, europeu | 7B-123B | Apache 2.0 |
| **Phi-3.5** | Pequeno mas capaz | 3.8B-14B | MIT |

> Veja o [Guia de Comparação de Modelos](guides/model-comparison.md) para benchmarks.

---

## Estrutura do Projeto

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

## Contribuindo

Aceitamos contribuições! Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para diretrizes.

Formas de contribuir:
- Corrigir erros ou informações desatualizadas
- Adicionar benchmarks para seu hardware
- Traduzir guias para outros idiomas
- Adicionar novos guias (ex: Apple MLX, TensorRT-LLM, SGLang)

---

## Comunidade

- **GitHub Discussions:** Faça perguntas, compartilhe experiências
- **Issues:** Reporte bugs, solicite funcionalidades
- **Pull Requests:** Contribua com melhorias

---

## Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).

---

## Histórico de Estrelas

Se este guia foi útil para você, por favor dê uma estrela!

---

*Inspirado pela comunidade que transformou o [Ollama](https://github.com/ollama/ollama) em um projeto com 178K estrelas. Construído para todos que querem executar IA nos seus próprios termos.*
