[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# 오픈소스 LLM 가이드

### 내 하드웨어에서 AI 모델을 실행하세요. 설정부터 배포까지 10가지 실전 가이드.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 이 프로젝트는?

대규모 언어 모델을 로컬에서 실행하기 위한 실용적이고 실습 중심의 가이드 모음입니다. 프라이빗 AI 어시스턴트를 원하는 개발자든, 오픈소스 모델을 탐구하는 연구자든, 프로덕션 추론 파이프라인을 구축하는 엔지니어든 — 이 가이드가 도와드립니다.

**클라우드 API 없음. 데이터 공유 없음. 완전한 제어.**

---

## 가이드 목록

| # | 가이드 | 설명 |
|---|--------|------|
| 1 | [**Ollama 설정**](guides/ollama-setup.md) | 로컬에서 LLM을 실행하는 가장 쉬운 방법 — 설치, 모델 다운로드, 채팅 |
| 2 | [**LM Studio**](guides/lm-studio.md) | 로컬 LLM 다운로드, 관리, 채팅을 위한 데스크톱 GUI |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | C/C++ 추론 엔진을 소스에서 빌드 — 최대 성능 |
| 4 | [**vLLM 배포**](guides/vllm-deployment.md) | PagedAttention과 연속 배칭을 사용한 프로덕션급 LLM 서빙 |
| 5 | [**모델 양자화**](guides/quantization.md) | GGUF, GPTQ, AWQ, EXL2 — 작은 GPU에서 더 큰 모델 실행 |
| 6 | [**파인튜닝**](guides/fine-tuning.md) | LoRA, QLoRA, 전체 파인튜닝 — 모델을 도메인에 맞게 조정 |
| 7 | [**RAG 설정**](guides/rag-setup.md) | 로컬 LLM으로 RAG 파이프라인 구축 |
| 8 | [**GPU 선택**](guides/gpu-selection.md) | 적합한 GPU 선택 — 벤치마크, VRAM 차트, 구매 가이드 |
| 9 | [**모델 비교**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — 벤치마크 및 추천 |
| 10 | [**API 호환성**](guides/api-compatibility.md) | OpenAI 호환 로컬 서버 — 코드 변경 없이 전환 |

---

## 빠른 시작

### 가장 빠른 방법: Ollama (1분)

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Run a model
ollama run llama3.2

# That's it. You're running a local LLM.
```

### Python (OpenAI 호환)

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

## 누구를 위한 가이드인가요?

| 당신은... | 여기서 시작하세요 |
|-----------|-----------------|
| **로컬 LLM이 처음** | [Ollama 설정](guides/ollama-setup.md) → [모델 비교](guides/model-comparison.md) |
| **GUI가 필요** | [LM Studio](guides/lm-studio.md) |
| **API 서비스 구축 중** | [vLLM 배포](guides/vllm-deployment.md) → [API 호환성](guides/api-compatibility.md) |
| **제한된 하드웨어에서 실행** | [양자화](guides/quantization.md) → [GPU 선택](guides/gpu-selection.md) |
| **모델 파인튜닝 원함** | [파인튜닝](guides/fine-tuning.md) |
| **지식 베이스 구축 중** | [RAG 설정](guides/rag-setup.md) |
| **최대 성능 필요** | [llama.cpp](guides/llama-cpp.md) → [GPU 선택](guides/gpu-selection.md) |
| **OpenAI API에서 전환** | [API 호환성](guides/api-compatibility.md) |

---

## 하드웨어 요구사항 한눈에 보기

| 모델 크기 | RAM (Q4) | GPU VRAM (Q4) | 예시 하드웨어 |
|-----------|----------|---------------|-------------|
| 1B-3B | 2-4 GB | 2-4 GB | 최신 노트북 |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> 자세한 추천은 [GPU 선택 가이드](guides/gpu-selection.md)를 참조하세요.

---

## 인기 모델

| 모델 | 최적 용도 | 크기 | 라이선스 |
|------|----------|------|---------|
| **Qwen 2.5** | 다국어, 코딩 | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | 범용 | 1B-405B | Llama 3.x |
| **DeepSeek R1** | 추론, 수학 | 1.5B-671B | MIT (distills) |
| **Gemma 2** | 효율적 추론 | 2B-27B | Gemma |
| **Mistral** | 빠름, 유럽 | 7B-123B | Apache 2.0 |
| **Phi-3.5** | 작지만 강력 | 3.8B-14B | MIT |

> 벤치마크는 [모델 비교 가이드](guides/model-comparison.md)를 참조하세요.

---

## 프로젝트 구조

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

## 기여하기

기여를 환영합니다! 가이드라인은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참조하세요.

기여 방법:
- 오래된 정보나 오류 수정
- 하드웨어별 벤치마크 추가
- 다른 언어로 가이드 번역
- 새 가이드 추가 (예: Apple MLX, TensorRT-LLM, SGLang)

---

## 커뮤니티

- **GitHub Discussions:** 질문하기, 경험 공유
- **Issues:** 버그 제보, 기능 요청
- **Pull Requests:** 개선 사항 기여

---

## 라이선스

이 프로젝트는 [MIT 라이선스](LICENSE)에 따라 라이선스가 부여됩니다.

---

## 스타 히스토리

이 가이드가 유용하다고 생각되시면, 스타를 눌러주세요!

---

*[Ollama](https://github.com/ollama/ollama)를 178K 스타 프로젝트로 만든 커뮤니티에서 영감을 받았습니다. AI를 자신만의 방식으로 실행하고 싶은 모든 분을 위해 제작되었습니다.*
