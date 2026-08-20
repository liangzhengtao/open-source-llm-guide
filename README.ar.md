[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# دليل نماذج LLM مفتوحة المصدر

### شغّل نماذج الذكاء الاصطناعي على جهازك. 10 أدلة عملية من الإعداد حتى النشر.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## ما هذا؟

مجموعة مختارة من الأدلة العملية لتشغيل نماذج اللغة الكبيرة محليًا. سواء كنت مطورًا يريد مساعد ذكاء اصطناعي خاص، أو باحثًا يستكشف نماذج مفتوحة المصدر، أو مهندسًا يبني خطوط إنتاج للاستدلال — هذا الدليل يغطي كل ما تحتاجه.

**لا واجهات سحابية. لا مشاركة بيانات. تحكم كامل.**

---

## الأدلة

| # | الدليل | الوصف |
|---|--------|-------|
| 1 | [**إعداد Ollama**](guides/ollama-setup.md) | أسهل طريقة لتشغيل LLM محليًا — التثبيت، سحب النماذج، المحادثة |
| 2 | [**LM Studio**](guides/lm-studio.md) | واجهة سطح مكتب لتنزيل وإدارة ومحادثة نماذج LLM المحلية |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | بناء محرك الاستدلال C/C++ من المصدر — أداء أقصى |
| 4 | [**نشر vLLM**](guides/vllm-deployment.md) | خدمة LLM بمستوى إنتاجي مع PagedAttention والمعالجة الدفعية المستمرة |
| 5 | [**تقريب النماذج**](guides/quantization.md) | GGUF، GPTQ، AWQ، EXL2 — شغّل نماذج أكبر على GPUs أصغر |
| 6 | [**الضبط الدقيق**](guides/fine-tuning.md) | LoRA، QLoRA، الضبط الكامل — وفّق النماذج لمجالك |
| 7 | [**إعداد RAG**](guides/rag-setup.md) | بناء خط استدلال Retrieval-Augmented Generation مع نماذج LLM محلية |
| 8 | [**اختيار GPU**](guides/gpu-selection.md) | اختر GPU المناسب — معايير أداء، مخططات VRAM، دليل الشراء |
| 9 | [**مقارنة النماذج**](guides/model-comparison.md) | Llama مقابل Qwen مقابل DeepSeek مقابل Gemma — معايير وتوصيات |
| 10 | [**توافق API**](guides/api-compatibility.md) | خوادم محلية متوافقة مع OpenAI — بدون تغيير الكود |

---

## البدء السريع

### الأسرع: Ollama (دقيقة واحدة)

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Run a model
ollama run llama3.2

# That's it. You're running a local LLM.
```

### Python (متوافقة مع OpenAI)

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

## لمن هذا؟

| أنت... | ابدأ هنا |
|--------|----------|
| **جديد في LLM المحلية** | [إعداد Ollama](guides/ollama-setup.md) ← [مقارنة النماذج](guides/model-comparison.md) |
| **تريد واجهة رسومية** | [LM Studio](guides/lm-studio.md) |
| **تبني خدمة API** | [نشر vLLM](guides/vllm-deployment.md) ← [توافق API](guides/api-compatibility.md) |
| **تعمل على أجهزة محدودة** | [تقريب النماذج](guides/quantization.md) ← [اختيار GPU](guides/gpu-selection.md) |
| **تريد ضبط النماذج** | [الضبط الدقيق](guides/fine-tuning.md) |
| **تبني قاعدة معرفية** | [إعداد RAG](guides/rag-setup.md) |
| **تحتاج أداء أقصى** | [llama.cpp](guides/llama-cpp.md) ← [اختيار GPU](guides/gpu-selection.md) |
| **تنتقل من OpenAI API** | [توافق API](guides/api-compatibility.md) |

---

## متطلبات الأجهزة نظرة عامة

| حجم النموذج | RAM (Q4) | GPU VRAM (Q4) | مثال الأجهزة |
|-------------|----------|---------------|-------------|
| 1B-3B | 2-4 GB | 2-4 GB | أي حديث حاسوب محمول |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> راجع [دليل اختيار GPU](guides/gpu-selection.md) للتوصيات التفصيلية.

---

## النماذج الشائعة

| النموذج | الأفضل لـ | الأحجام | الرخصة |
|---------|-----------|---------|--------|
| **Qwen 2.5** | متعدد اللغات، البرمجة | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | الاستخدام العام | 1B-405B | Llama 3.x |
| **DeepSeek R1** | التفكير، الرياضيات | 1.5B-671B | MIT (distills) |
| **Gemma 2** | الاستدلال الفعال | 2B-27B | Gemma |
| **Mistral** | سريع، أوروبي | 7B-123B | Apache 2.0 |
| **Phi-3.5** | صغير لكن قادر | 3.8B-14B | MIT |

> راجع [دليل مقارنة النماذج](guides/model-comparison.md) لمعايير الأداء.

---

## هيكل المشروع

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

## المساهمة

نرحب بالمساهمات! راجع [CONTRIBUTING.md](CONTRIBUTING.md) للإرشادات.

طرق المساهمة:
- إصلاح الأخطاء أو المعلومات القديمة
- إضافة معايير أداء لأجهزتك
- ترجمة الأدلة إلى لغات أخرى
- إضافة أدلة جديدة (مثل Apple MLX، TensorRT-LLM، SGLang)

---

## المجتمع

- **نقاشات GitHub:** اطرح أسئلة، شارك تجارب
- **المشكلات:** أبلغ عن الأخطاء، اطلب ميزات
- **طلبات السحب:** ساهم بالتحسينات

---

## الرخصة

هذا المشروع مرخص بموجب [رخصة MIT](LICENSE).

---

## سجل النجوم

إذا وجدت هذا الدليل مفيدًا، يرجى منحه نجمة!

---

*مستوحى من مجتمع جعل [Ollama](https://github.com/ollama/ollama) مشروعًا بـ 178 ألف نجمة. مُصمم لكل من يريد تشغيل الذكاء الاصطناعي بشروطه الخاصة.*
