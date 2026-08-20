[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Руководство по Open Source LLM

### Запускайте модели ИИ на собственном оборудовании. 10 практических руководств от настройки до промышленного развёртывания.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## Что это?

Тщательно подобранная коллекция практических руководств по локальному запуску больших языковых моделей. Независимо от того, являетесь ли вы разработчиком, желающим приватного ИИ-ассистента, исследователем, изучающим модели с открытым исходным кодом, или инженером, строящим производственные пайплайны инференса — это руководство для вас.

**Нет облачных API. Нет передачи данных. Полный контроль.**

---

## Руководства

| # | Руководство | Описание |
|---|------------|----------|
| 1 | [**Настройка Ollama**](guides/ollama-setup.md) | Самый простой способ запустить LLM локально — установка, скачивание моделей, чат |
| 2 | [**LM Studio**](guides/lm-studio.md) | Десктопный GUI для скачивания, управления и чата с локальными LLM |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | Сборка движка инференса C/C++ из исходников — максимальная производительность |
| 4 | [**Развёртывание vLLM**](guides/vllm-deployment.md) | Промышленное обслуживание LLM с PagedAttention и непрерывным батчингом |
| 5 | [**Квантизация моделей**](guides/quantization.md) | GGUF, GPTQ, AWQ, EXL2 — запускайте большие модели на малых GPU |
| 6 | [**Fine-Tuning**](guides/fine-tuning.md) | LoRA, QLoRA, полный fine-tuning — адаптируйте модели под вашу задачу |
| 7 | [**Настройка RAG**](guides/rag-setup.md) | Построение пайплайна RAG с локальными LLM |
| 8 | [**Выбор GPU**](guides/gpu-selection.md) | Подберите подходящую GPU — бенчмарки, диаграммы VRAM, гид по покупке |
| 9 | [**Сравнение моделей**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — бенчмарки и рекомендации |
| 10 | [**Совместимость API**](guides/api-compatibility.md) | Локальные серверы, совместимые с OpenAI — без изменений кода |

---

## Быстрый старт

### Самый быстрый способ: Ollama (1 минута)

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Run a model
ollama run llama3.2

# That's it. You're running a local LLM.
```

### Python (совместимость с OpenAI)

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

## Для кого это руководство?

| Вы... | Начните здесь |
|-------|--------------|
| **Новичок в локальных LLM** | [Настройка Ollama](guides/ollama-setup.md) → [Сравнение моделей](guides/model-comparison.md) |
| **Хотите GUI** | [LM Studio](guides/lm-studio.md) |
| **Создаёте API-сервис** | [Развёртывание vLLM](guides/vllm-deployment.md) → [Совместимость API](guides/api-compatibility.md) |
| **Работаете на ограниченном железе** | [Квантизация](guides/quantization.md) → [Выбор GPU](guides/gpu-selection.md) |
| **Хотите делать fine-tuning** | [Fine-Tuning](guides/fine-tuning.md) |
| **Создаёте базу знаний** | [Настройка RAG](guides/rag-setup.md) |
| **Нужна максимальная производительность** | [llama.cpp](guides/llama-cpp.md) → [Выбор GPU](guides/gpu-selection.md) |
| **Переходите с OpenAI API** | [Совместимость API](guides/api-compatibility.md) |

---

## Требования к оборудованию

| Размер модели | RAM (Q4) | GPU VRAM (Q4) | Пример оборудования |
|--------------|----------|---------------|-------------------|
| 1B-3B | 2-4 GB | 2-4 GB | Любой современный ноутбук |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> Подробные рекомендации см. в [Руководстве по выбору GPU](guides/gpu-selection.md).

---

## Популярные модели

| Модель | Лучше всего для | Размеры | Лицензия |
|--------|----------------|---------|----------|
| **Qwen 2.5** | Многоязычность, программирование | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | Универсальное использование | 1B-405B | Llama 3.x |
| **DeepSeek R1** | Рассуждения, математика | 1.5B-671B | MIT (distills) |
| **Gemma 2** | Эффективный инференс | 2B-27B | Gemma |
| **Mistral** | Быстрый, европейский | 7B-123B | Apache 2.0 |
| **Phi-3.5** | Маленький, но мощный | 3.8B-14B | MIT |

> Бенчмарки см. в [Руководстве по сравнению моделей](guides/model-comparison.md).

---

## Структура проекта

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

## Участие

Приветствуется вклад! Смотрите [CONTRIBUTING.md](CONTRIBUTING.md) для инструкций.

Спобы участия:
- Исправление ошибок или устаревшей информации
- Добавление бенчмарков для вашего оборудования
- Перевод руководств на другие языки
- Добавление новых руководств (например, Apple MLX, TensorRT-LLM, SGLang)

---

## Сообщество

- **GitHub Discussions:** Задавайте вопросы, делитесь опытом
- **Issues:** Сообщайте об ошибках, запрашивайте функции
- **Pull Requests:** Вносите улучшения

---

## Лицензия

Проект распространяется под [лицензией MIT](LICENSE).

---

## История звёзд

Если это руководство оказалось полезным, поставьте звезду!

---

*Вдохновлено сообществом, которое сделало [Ollama](https://github.com/ollama/ollama) проектом с 178K звёзд. Создано для всех, кто хочет запускать ИИ на своих условиях.*
