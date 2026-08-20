[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Guía de LLM de Código Abierto

### Ejecuta modelos de IA en tu propio hardware. 10 guías prácticas, desde la instalación hasta el despliegue en producción.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## ¿Qué es esto?

Una colección curada de guías prácticas para ejecutar modelos de lenguaje de gran escala (LLM) de forma local. Ya seas un desarrollador que quiere un asistente de IA privado, un investigador explorando modelos de código abierto, o un ingeniero construyendo pipelines de inferencia en producción — esta guía te cubre.

**Sin APIs en la nube. Sin compartir datos. Control total.**

---

## Guías

| # | Guía | Descripción |
|---|-------|-------------|
| 1 | [**Configuración de Ollama**](guides/ollama-setup.md) | La forma más fácil de ejecutar LLMs localmente — instala, descarga modelos, chatea |
| 2 | [**LM Studio**](guides/lm-studio.md) | Interfaz gráfica de escritorio para descargar, gestionar y chatear con LLMs locales |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | Compila el motor de inferencia C/C++ desde el código fuente — máximo rendimiento |
| 4 | [**Despliegue con vLLM**](guides/vllm-deployment.md) | Servicio LLM de nivel producción con PagedAttention y procesamiento por lotes continuo |
| 5 | [**Cuantización de modelos**](guides/quantization.md) | GGUF, GPTQ, AWQ, EXL2 — ejecuta modelos más grandes en GPUs más pequeñas |
| 6 | [**Ajuste fino (Fine-Tuning)**](guides/fine-tuning.md) | LoRA, QLoRA, ajuste completo — adapta los modelos a tu dominio |
| 7 | [**Configuración de RAG**](guides/rag-setup.md) | Construye un pipeline de generación aumentada por recuperación con LLMs locales |
| 8 | [**Selección de GPU**](guides/gpu-selection.md) | Elige la GPU adecuada — benchmarks, tablas de VRAM, guía de compra |
| 9 | [**Comparación de modelos**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — benchmarks y recomendaciones |
| 10 | [**Compatibilidad API**](guides/api-compatibility.md) | Servidores locales compatibles con OpenAI — migración desde OpenAI sin cambios de código |

---

## Inicio rápido

### Lo más rápido: Ollama (1 minuto)

```bash
# Instalar
curl -fsSL https://ollama.com/install.sh | sh

# Ejecutar un modelo
ollama run llama3.2

# Eso es todo. Ya estás ejecutando un LLM local.
```

### Python (compatible con OpenAI)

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

## ¿Para quién es?

| Eres... | Empieza aquí |
|------------|-----------|
| **Nuevo en LLMs locales** | [Configuración de Ollama](guides/ollama-setup.md) → [Comparación de modelos](guides/model-comparison.md) |
| **Quieres una interfaz gráfica** | [LM Studio](guides/lm-studio.md) |
| **Construyes un servicio API** | [Despliegue con vLLM](guides/vllm-deployment.md) → [Compatibilidad API](guides/api-compatibility.md) |
| **Hardware limitado** | [Cuantización](guides/quantization.md) → [Selección de GPU](guides/gpu-selection.md) |
| **Quieres ajustar modelos** | [Ajuste fino](guides/fine-tuning.md) |
| **Construyes una base de conocimiento** | [Configuración de RAG](guides/rag-setup.md) |
| **Necesitas máximo rendimiento** | [llama.cpp](guides/llama-cpp.md) → [Selección de GPU](guides/gpu-selection.md) |
| **Migrando desde la API de OpenAI** | [Compatibilidad API](guides/api-compatibility.md) |

---

## Requisitos de hardware de un vistazo

| Tamaño del modelo | RAM (Q4) | VRAM de GPU (Q4) | Hardware de ejemplo |
|------------|----------|---------------|-----------------|
| 1B-3B | 2-4 GB | 2-4 GB | Cualquier portátil moderno |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> Consulta la [Guía de selección de GPU](guides/gpu-selection.md) para recomendaciones detalladas.

---

## Modelos populares

| Modelo | Mejor para | Tamaños | Licencia |
|-------|----------|-------|---------|
| **Qwen 2.5** | Multilingüe, programación | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | Uso general | 1B-405B | Llama 3.x |
| **DeepSeek R1** | Razonamiento, matemáticas | 1.5B-671B | MIT (destilado) |
| **Gemma 2** | Inferencia eficiente | 2B-27B | Gemma |
| **Mistral** | Rápido, europeo | 7B-123B | Apache 2.0 |
| **Phi-3.5** | Pequeño pero potente | 3.8B-14B | MIT |

> Consulta la [Guía de comparación de modelos](guides/model-comparison.md) para benchmarks.

---

## Estructura del proyecto

```
open-source-llm-guide/
├── README.md                          # Este archivo
├── README.zh.md                       # Versión en chino
├── LICENSE                            # Licencia MIT
├── CONTRIBUTING.md                    # Guía de contribución
├── SECURITY.md                        # Política de seguridad
├── CODE_OF_CONDUCT.md                 # Normas de la comunidad
├── CHANGELOG.md                       # Historial de versiones
├── guides/
│   ├── ollama-setup.md               # Guía 1: Ollama
│   ├── lm-studio.md                  # Guía 2: LM Studio
│   ├── llama-cpp.md                  # Guía 3: llama.cpp
│   ├── vllm-deployment.md            # Guía 4: vLLM
│   ├── quantization.md               # Guía 5: Cuantización
│   ├── fine-tuning.md                # Guía 6: Ajuste fino
│   ├── rag-setup.md                  # Guía 7: RAG
│   ├── gpu-selection.md              # Guía 8: Selección de GPU
│   ├── model-comparison.md           # Guía 9: Comparación de modelos
│   └── api-compatibility.md          # Guía 10: Compatibilidad API
└── .github/
    ├── workflows/ci.yml              # Workflow de CI
    ├── ISSUE_TEMPLATE/               # Plantillas de issue
    └── pull_request_template.md      # Plantilla de PR
```

---

## Contribuir

¡Las contribuciones son bienvenidas! Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para las directrices.

Formas de contribuir:
- Corregir errores u obsolescencias
- Añadir benchmarks de tu hardware
- Traducir las guías a otros idiomas
- Añadir nuevas guías (p. ej., Apple MLX, TensorRT-LLM, SGLang)

---

## Comunidad

- **GitHub Discussions:** Haz preguntas, comparte experiencias
- **Issues:** Reporta errores, solicita funcionalidades
- **Pull Requests:** Contribuye mejoras

---

## Licencia

Este proyecto está licenciado bajo la [Licencia MIT](LICENSE).

---

## Historial de estrellas

Si esta guía te resulta útil, ¡dale una estrella!

---

*Inspirado por la comunidad que convirtió [Ollama](https://github.com/ollama/ollama) en un proyecto de 178K estrellas. Construido para todos los que quieren ejecutar IA en sus propios términos.*
