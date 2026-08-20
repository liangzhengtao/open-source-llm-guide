[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Open Source LLM Guide

### Führen Sie KI-Modelle auf eigener Hardware aus. 10 praxisnahe Anleitungen von der Einrichtung bis zum Produktiveinsatz.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## Was ist das?

Eine kuratierte Sammlung praxisnaher Anleitungen zum lokalen Ausführen von Large Language Models. Ob Sie ein Entwickler sind, der einen privaten KI-Assistenten möchte, ein Forscher, der Open-Source-Modelle erkundet, oder ein Ingenieur, der produktionsreife Inferenz-Pipelines aufbaut — dieser Leitfaden deckt alles ab.

**Keine Cloud-APIs. Keine Datenweitergabe. Volle Kontrolle.**

---

## Anleitungen

| # | Anleitung | Beschreibung |
|---|----------|--------------|
| 1 | [**Ollama Setup**](guides/ollama-setup.md) | Der einfachste Weg, LLMs lokal auszuführen — installieren, Modelle laden, chatten |
| 2 | [**LM Studio**](guides/lm-studio.md) | Desktop-GUI zum Herunterladen, Verwalten und Chatten mit lokalen LLMs |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | Die C/C++-Inferenzengine aus dem Quellcode bauen — maximale Leistung |
| 4 | [**vLLM Deployment**](guides/vllm-deployment.md) | Produktionsreife LLM-Bereitstellung mit PagedAttention und Continuous Batching |
| 5 | [**Modell-Quantisierung**](guides/quantization.md) | GGUF, GPTQ, AWQ, EXL2 — größere Modelle auf kleineren GPUs ausführen |
| 6 | [**Fine-Tuning**](guides/fine-tuning.md) | LoRA, QLoRA, Full Fine-Tuning — Modelle an Ihre Domäne anpassen |
| 7 | [**RAG Setup**](guides/rag-setup.md) | Eine RAG-Pipeline mit lokalen LLMs aufbauen |
| 8 | [**GPU-Auswahl**](guides/gpu-selection.md) | Die richtige GPU wählen — Benchmarks, VRAM-Diagramme, Kaufberatung |
| 9 | [**Modellvergleich**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — Benchmarks und Empfehlungen |
| 10 | [**API-Kompatibilität**](guides/api-compatibility.md) | OpenAI-kompatible lokale Server — keine Code-Änderungen nötig |

---

## Schnellstart

### Am schnellsten: Ollama (1 Minute)

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Run a model
ollama run llama3.2

# That's it. You're running a local LLM.
```

### Python (OpenAI-kompatibel)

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

## Für wen ist das?

| Sie sind... | Starten Sie hier |
|------------|-----------------|
| **Neu bei lokalen LLMs** | [Ollama Setup](guides/ollama-setup.md) → [Modellvergleich](guides/model-comparison.md) |
| **Wollen eine GUI** | [LM Studio](guides/lm-studio.md) |
| **Bauen einen API-Dienst** | [vLLM Deployment](guides/vllm-deployment.md) → [API-Kompatibilität](guides/api-compatibility.md) |
| **Arbeiten mit eingeschränkter Hardware** | [Quantisierung](guides/quantization.md) → [GPU-Auswahl](guides/gpu-selection.md) |
| **Wollen Modelle fine-tunen** | [Fine-Tuning](guides/fine-tuning.md) |
| **Bauen eine Wissensdatenbank** | [RAG Setup](guides/rag-setup.md) |
| **Benötigen Höchstleistung** | [llama.cpp](guides/llama-cpp.md) → [GPU-Auswahl](guides/gpu-selection.md) |
| **Wechseln von der OpenAI API** | [API-Kompatibilität](guides/api-compatibility.md) |

---

## Hardwareanforderungen auf einen Blick

| Modellgröße | RAM (Q4) | GPU VRAM (Q4) | Beispiel-Hardware |
|------------|----------|---------------|-------------------|
| 1B-3B | 2-4 GB | 2-4 GB | Jeder moderne Laptop |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> Detaillierte Empfehlungen im [GPU-Auswahl-Leitfaden](guides/gpu-selection.md).

---

## Beliebte Modelle

| Modell | Am besten für | Größen | Lizenz |
|--------|-------------|--------|--------|
| **Qwen 2.5** | Mehrsprachig, Programmierung | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | Allgemein | 1B-405B | Llama 3.x |
| **DeepSeek R1** | Logisches Denken, Mathematik | 1.5B-671B | MIT (distills) |
| **Gemma 2** | Effiziente Inferenz | 2B-27B | Gemma |
| **Mistral** | Schnell, europäisch | 7B-123B | Apache 2.0 |
| **Phi-3.5** | Klein, aber leistungsstark | 3.8B-14B | MIT |

> Benchmarks im [Modellvergleichs-Leitfaden](guides/model-comparison.md).

---

## Projektstruktur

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

## Mitwirken

Wir begrüßen Beiträge! Siehe [CONTRIBUTING.md](CONTRIBUTING.md) für Richtlinien.

Möglichkeiten zum Mitwirken:
- Fehler oder veraltete Informationen korrigieren
- Benchmarks für Ihre Hardware hinzufügen
- Anleitungen in andere Sprachen übersetzen
- Neue Anleitungen hinzufügen (z.B. Apple MLX, TensorRT-LLM, SGLang)

---

## Community

- **GitHub Discussions:** Fragen stellen, Erfahrungen teilen
- **Issues:** Fehler melden, Features anfragen
- **Pull Requests:** Verbesserungen beitragen

---

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).

---

## Stern-Verlauf

Wenn Ihnen dieser Leitfaden geholfen hat, vergeben Sie bitte einen Stern!

---

*Inspiriert von der Community, die [Ollama](https://github.com/ollama/ollama) zu einem 178K-Sterne-Projekt machte. Erstellt für alle, die KI nach eigenen Bedingungen ausführen möchten.*
