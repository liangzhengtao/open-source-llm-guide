# Model Quantization: Run Bigger Models on Smaller GPUs

> **Quantization** reduces model precision (FP16 → INT4/INT8) to cut memory usage by 50-75% with minimal quality loss. This guide covers every major format: GGUF, GPTQ, AWQ, EXL2, and more.

---

## Table of Contents

- [What is Quantization?](#what-is-quantization)
- [Quantization Formats Overview](#quantization-formats-overview)
- [GGUF (llama.cpp)](#gguf-llamacpp)
- [GPTQ](#gptq)
- [AWQ](#awq)
- [EXL2 (ExLlamaV2)](#exl2-exlamav2)
- [FP8 (vLLM)](#fp8-vllm)
- [BitsAndBytes (HuggingFace)](#bitsandbytes-huggingface)
- [Choosing the Right Format](#choosing-the-right-format)
- [Quality vs Size Comparison](#quality-vs-size-comparison)
- [Advanced: Custom Quantization](#advanced-custom-quantization)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## What is Quantization?

Quantization converts model weights from high-precision floating-point (FP32/FP16) to lower-precision integers (INT8/INT4), reducing memory and computation requirements.

### How It Works

```
FP16 weight:  0.03125  (16 bits)
INT8 weight:  8        (8 bits)  → 2x smaller
INT4 weight:  3        (4 bits)  → 4x smaller
```

### Benefits

| Benefit | Impact |
|---------|--------|
| **Memory reduction** | 50-75% less VRAM |
| **Faster inference** | 1.5-3x speedup on GPU |
| **Larger models** | Run 70B where only 35B fit before |
| **Lower cost** | Use cheaper/smaller GPUs |
| **Edge deployment** | Run on phones, laptops, embedded devices |

### Trade-offs

| Concern | Reality |
|---------|---------|
| Quality loss | Minimal with Q4_K_M, AWQ, GPTQ |
| Calibration time | GPTQ/AWQ need calibration data (30-60 min) |
| Format compatibility | Different formats for different runtimes |
| Numerical stability | Rare edge cases, mostly resolved in modern methods |

---

## Quantization Formats Overview

| Format | Runtime | Bits | Method | Quality | Speed | Best For |
|--------|---------|------|--------|---------|-------|----------|
| **GGUF** | llama.cpp, Ollama, LM Studio | 2-8 | Round-to-nearest / imatrix | Good | Fast | CPU/GPU inference |
| **GPTQ** | vLLM, TGI, text-gen | 4/8 | Optimal brain quantization | Good+ | Fast | GPU inference |
| **AWQ** | vLLM, TGI | 4 | Activation-aware | Great | Fast | GPU inference |
| **EXL2** | ExLlamaV2 | 2-8 | Mixed precision | Best | Fastest | Single GPU |
| **FP8** | vLLM, TRT-LLM | 8 | Native float8 | Excellent | Fast | H100/H200/B100 |
| **BNB** | HuggingFace | 4/8 | NF4 / INT8 | OK | Medium | Quick prototyping |
| **GGML** | llama.cpp (legacy) | 2-8 | Round-to-nearest | OK | Fast | Legacy only |

---

## GGUF (llama.cpp)

GGUF is the most widely used quantization format for local inference. It works on CPU and GPU.

### Quantization Methods in GGUF

| Method | Quality | Speed | Size (7B) | Notes |
|--------|---------|-------|-----------|-------|
| `Q2_K` | Low | Fastest | 2.8 GB | Extreme compression |
| `Q3_K_S` | Low+ | Fast | 3.2 GB | Small models |
| `Q3_K_M` | OK | Fast | 3.5 GB | Low memory |
| `Q4_0` | Good | Fast | 4.0 GB | Legacy balanced |
| `Q4_K_S` | Good | Fast | 4.3 GB | Default choice |
| **`Q4_K_M`** | **Good+** | **Fast** | **4.5 GB** | **Recommended** |
| `Q5_K_S` | Better | Medium | 5.3 GB | Quality focused |
| `Q5_K_M` | Better+ | Medium | 5.5 GB | Best quality/size |
| `Q6_K` | Great | Slower | 5.9 GB | Near lossless |
| `Q8_0` | Excellent | Slower | 7.2 GB | Minimal loss |
| `F16` | Lossless | Slowest | 14 GB | Maximum quality |

### Quantizing with llama.cpp

```bash
# Step 1: Clone and build llama.cpp
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build && cmake --build build -j$(nproc)

# Step 2: Convert HF model to GGUF
python convert_hf_to_gguf.py \
  /path/to/hf-model \
  --outfile model-f16.gguf \
  --outtype f16

# Step 3: Quantize
./build/bin/llama-quantize model-f16.gguf model-q4_k_m.gguf Q4_K_M

# Step 4: Verify quality
./build/bin/llama-cli -m model-q4_k_m.gguf -p "Hello" -n 50
```

### Importance Matrix (imatrix) Quantization

imatrix quantization uses calibration data to preserve the most important weights, significantly improving quality at low bit widths.

```bash
# Step 1: Generate imatrix from calibration text
./build/bin/llama-imatrix \
  -m model-f16.gguf \
  -f calibration.txt \
  -o imatrix.dat \
  --chunks 100

# Step 2: Quantize with imatrix
./build/bin/llama-quantize \
  --imatrix imatrix.dat \
  model-f16.gguf \
  model-iq4_xs.gguf \
  IQ4_XS

# IQ4_XS with imatrix often outperforms Q4_K_M without imatrix
```

### GGUF Quality Comparison (7B model, WikiText-2 perplexity)

| Quant | PPL | Size | Quality Loss |
|-------|-----|------|-------------|
| F16 | 5.89 | 14.0 GB | Baseline |
| Q8_0 | 5.90 | 7.2 GB | Negligible |
| Q6_K | 5.92 | 5.9 GB | Negligible |
| Q5_K_M | 5.95 | 5.5 GB | Minimal |
| Q4_K_M | 6.02 | 4.5 GB | Small |
| IQ4_XS (imatrix) | 5.98 | 4.2 GB | Small |
| Q3_K_M | 6.25 | 3.5 GB | Noticeable |
| Q2_K | 7.12 | 2.8 GB | Significant |

---

## GPTQ

GPTQ (GPT Quantization) uses optimal brain quantization to minimize reconstruction error. Best for GPU inference.

### When to Use GPTQ

- Running on NVIDIA GPUs via vLLM, TGI, or text-generation-inference
- Need 4-bit or 8-bit GPU quantization
- Pre-quantized models available on Hugging Face

### Using Pre-Quantized GPTQ Models

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

# Load a GPTQ model
model = AutoModelForCausalLM.from_pretrained(
    "TheBloke/Llama-2-7B-Chat-GPTQ",
    device_map="auto",
    trust_remote_code=True
)
tokenizer = AutoTokenizer.from_pretrained("TheBloke/Llama-2-7B-Chat-GPTQ")

# Use it
inputs = tokenizer("Hello, how are you?", return_tensors="pt").to("cuda")
outputs = model.generate(**inputs, max_new_tokens=100)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

### Custom GPTQ Quantization

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from gptqmodel import GPTQModel, QuantizeConfig

# Load the base model
model_id = "meta-llama/Llama-3.2-3B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, device_map="auto")

# Configure quantization
quantize_config = QuantizeConfig(
    bits=4,
    group_size=128,
    damp_percent=0.01,
    desc_act=True,  # Activation ordering (better quality)
)

# Prepare calibration data
calibration_data = [
    "Your calibration text here...",
    # More samples (128-512 recommended)
]

# Quantize
quantized_model = GPTQModel.quantize(
    model,
    quantize_config,
    calibration_data,
)

# Save
quantized_model.save("llama-3.2-3b-gptq-4bit")
tokenizer.save_pretrained("llama-3.2-3b-gptq-4bit")
```

### GPTQ with vLLM

```bash
vllm serve TheBloke/Llama-2-7B-Chat-GPTQ \
  --quantization gptq \
  --dtype auto \
  --host 0.0.0.0 --port 8000
```

### GPTQ Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `bits` | 4 | Quantization bit width (4 or 8) |
| `group_size` | 128 | Group size for quantization (smaller = better quality, slower) |
| `desc_act` | True | Activation ordering (True = better quality) |
| `damp_percent` | 0.01 | Dampening for Hessian matrix |
| `sym` | False | Symmetric vs asymmetric quantization |

---

## AWQ

AWQ (Activation-Aware Weight Quantization) identifies and protects the most important weight channels based on activation patterns, often achieving better quality than GPTQ at the same bit width.

### When to Use AWQ

- Best quality at 4-bit GPU quantization
- vLLM and TGI support native AWQ
- Generally preferred over GPTQ for new deployments

### Using Pre-Quantized AWQ Models

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, AwqConfig

# Load AWQ model
model = AutoModelForCausalLM.from_pretrained(
    "casperhansen/llama-3-8b-instruct-awq",
    device_map="auto",
    trust_remote_code=True
)
tokenizer = AutoTokenizer.from_pretrained("casperhansen/llama-3-8b-instruct-awq")
```

### Custom AWQ Quantization

```python
from awq import AutoAWQForCausalLM
from transformers import AutoTokenizer

model_path = "meta-llama/Llama-3.2-3B-Instruct"
quant_path = "llama-3.2-3b-awq"

# Load model
model = AutoAWQForCausalLM.from_pretrained(model_path)
tokenizer = AutoTokenizer.from_pretrained(model_path)

# Quantization config
quant_config = {
    "zero_point": True,
    "q_group_size": 128,
    "w_bit": 4,
    "version": "GEMM"  # GEMM kernel for better speed
}

# Quantize with calibration data
model.quantize(
    tokenizer,
    quant_config=quant_config,
    calib_data="pile"  # Uses Pile dataset subset
)

# Save
model.save_quantized(quant_path)
tokenizer.save_pretrained(quant_path)
```

### AWQ with vLLM

```bash
vllm serve casperhansen/llama-3-8b-instruct-awq \
  --quantization awq \
  --dtype auto \
  --gpu-memory-utilization 0.9 \
  --host 0.0.0.0 --port 8000
```

### AWQ vs GPTQ Comparison

| Aspect | AWQ | GPTQ |
|--------|-----|------|
| Quality (4-bit) | Better | Good |
| Quantization speed | Faster | Slower (Hessian computation) |
| Inference speed | Similar | Similar |
| Calibration data | Recommended | Required |
| vLLM support | Native | Native |
| Community models | Growing | Many available |

---

## EXL2 (ExLlamaV2)

EXL2 is a mixed-precision quantization format that assigns different bit widths to different layers, achieving the best quality-size trade-off.

### When to Use EXL2

- Single GPU inference (NVIDIA only)
- You want the best quality at a given model size
- Running with ExLlamaV2 or TabbyAPI

### EXL2 Unique Features

- **Mixed precision:** Different layers get different bit widths
- **Flexible sizing:** Any average bits-per-weight from 2 to 8
- **Cache quantization:** Can also quantize KV cache (4-bit, 6-bit, 8-bit)
- **Custom calibration:** Optimized per-model calibration

### Installing ExLlamaV2

```bash
pip install exllamav2

# For building from source (for latest features)
git clone https://github.com/turboderp/exllamav2.git
cd exllamav2
pip install -e .
```

### Using Pre-Quantized EXL2 Models

```python
from exllamav2 import ExLlamaV2, ExLlamaV2Config, ExLlamaV2Tokenizer
from exllamav2.generator import ExLlamaV2DynamicGenerator

config = ExLlamaV2Config()
config.model_dir = "turboderp/Llama-3-8B-exl2-4.0bpw"
config.prepare()

model = ExLlamaV2(config)
model.load()

tokenizer = ExLlamaV2Tokenizer(config)

generator = ExLlamaV2DynamicGenerator(
    model=model,
    tokenizer=tokenizer,
)

output = generator.generate(
    prompt="Explain quantum computing:",
    max_new_tokens=200,
    temperature=0.7
)
print(output)
```

### Custom EXL2 Quantization

```bash
# Quantize a model to EXL2 format
python convert.py \
  -i /path/to/hf-model \
  -o /path/to/output-exl2 \
  -c /path/to/calibration-data \
  -b 4.0 \          # Target bits-per-weight
  --gp_size 128 \   # Group size
  --samples 100     # Calibration samples
```

### EXL2 with Different BPW

| BPW | Quality | Size (7B) | Use Case |
|-----|---------|-----------|----------|
| 2.0 | Low | ~1.8 GB | Extreme memory |
| 3.0 | OK | ~2.7 GB | Low memory |
| 4.0 | Good | ~3.5 GB | **Recommended** |
| 4.5 | Better | ~4.0 GB | Quality focused |
| 5.0 | Great | ~4.4 GB | High quality |
| 6.0 | Excellent | ~5.3 GB | Near lossless |
| 8.0 | Lossless | ~7.0 GB | Maximum quality |

---

## FP8 (vLLM)

FP8 (8-bit floating point) is natively supported on H100/H200/B100 GPUs and provides excellent quality with minimal conversion effort.

### When to Use FP8

- You have H100, H200, or B100 GPUs
- Want the simplest quantization workflow
- Need near-FP16 quality with 50% memory savings

### FP8 in vLLM

```bash
# Serve with FP8 (requires H100/H200)
vllm serve meta-llama/Llama-3.1-70B-Instruct \
  --quantization fp8 \
  --dtype auto \
  --tensor-parallel-size 2 \
  --host 0.0.0.0 --port 8000
```

### FP8 with Pre-Quantized Model

```python
from vllm import LLM, SamplingParams

# Use an FP8 pre-quantized model
llm = LLM(
    model="neuralmagic/Meta-Llama-3.1-70B-Instruct-FP8",
    quantization="fp8",
    tensor_parallel_size=2
)

response = llm.generate(
    ["What is machine learning?"],
    SamplingParams(temperature=0.7, max_tokens=200)
)
print(response[0].outputs[0].text)
```

### FP8 vs Other Methods

| Method | Bits | Quality | VRAM (70B) | GPU Required |
|--------|------|---------|------------|-------------|
| FP16 | 16 | Lossless | ~140 GB | Any |
| FP8 | 8 | Excellent | ~70 GB | H100+ |
| AWQ | 4 | Great | ~35 GB | Any CUDA |
| GPTQ | 4 | Good | ~35 GB | Any CUDA |

---

## BitsAndBytes (HuggingFace)

BitsAndBytes provides quick 4-bit and 8-bit quantization through the `transformers` library. Best for prototyping and fine-tuning.

### 4-bit (NF4) Quantization

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

# Configure 4-bit quantization
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",          # Normalized float 4-bit
    bnb_4bit_compute_dtype="bfloat16",   # Compute dtype
    bnb_4bit_use_double_quant=True,      # Nested quantization
)

# Load model
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.2-3B-Instruct",
    quantization_config=bnb_config,
    device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-3B-Instruct")
```

### 8-bit Quantization

```python
bnb_config = BitsAndBytesConfig(
    load_in_8bit=True,
)

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.2-3B-Instruct",
    quantization_config=bnb_config,
    device_map="auto"
)
```

### When to Use BitsAndBytes

| Use Case | BNB? | Better Alternative |
|----------|------|--------------------|
| Quick prototyping | Yes | — |
| Fine-tuning (QLoRA) | Yes | — |
| Production serving | No | AWQ or GPTQ |
| CPU inference | No | GGUF |
| Maximum speed | No | EXL2 or AWQ |

---

## Choosing the Right Format

### Decision Flowchart

```
Need to run on CPU?
├── Yes → GGUF (Q4_K_M)
└── No → Running on NVIDIA GPU?
    ├── Yes → Production serving?
    │   ├── Yes → Have H100/H200?
    │   │   ├── Yes → FP8 (vLLM)
    │   │   └── No → AWQ (vLLM)
    │   └── No → Single GPU, max quality?
    │       ├── Yes → EXL2 (4.0 bpw)
    │       └── No → AWQ or GGUF
    └── No → Apple Silicon?
        └── Yes → GGUF (Q4_K_M)
```

### Format Recommendation by Use Case

| Use Case | Format | Quant | Runtime |
|----------|--------|-------|---------|
| **Local chat (desktop)** | GGUF | Q4_K_M | Ollama / LM Studio |
| **API production** | AWQ | W4A16 | vLLM |
| **Fine-tuning** | BNB | NF4 | HuggingFace |
| **Maximum speed** | EXL2 | 4.0 bpw | ExLlamaV2 |
| **Edge/embedded** | GGUF | Q4_0 / IQ4_XS | llama.cpp |
| **H100 cluster** | FP8 | W8A8 | vLLM |
| **70B on 24GB GPU** | AWQ/GPTQ | W4A16 | vLLM |
| **70B on CPU** | GGUF | Q4_K_M | llama.cpp |

---

## Quality vs Size Comparison

### Llama 3.1 8B — Perplexity by Quantization

```
Format        Bits  Size     PPL (↓ is better)  Quality
─────────────────────────────────────────────────────────
FP16          16    16.0 GB  5.89               Baseline
FP8            8     8.0 GB  5.90               99.8%
Q8_0 (GGUF)   8     8.5 GB  5.90               99.8%
Q6_K (GGUF)   6     6.6 GB  5.92               99.5%
AWQ            4     4.5 GB  5.97               98.6%
GPTQ           4     4.5 GB  6.01               98.0%
Q5_K_M(GGUF)  5.5   5.8 GB  5.95               99.0%
Q4_K_M(GGUF)  4.5   4.8 GB  6.02               97.8%
EXL2 4.0bpw    4     4.2 GB  5.94               99.2%
IQ4_XS(imat)  4.2   4.4 GB  5.98               98.5%
Q3_K_M(GGUF)  3.5   3.9 GB  6.25               94.1%
Q2_K (GGUF)   2.6   3.0 GB  7.12               79.1%
```

### Key Takeaways

1. **Q4_K_M** is the sweet spot for GGUF — good quality, small size
2. **AWQ** and **EXL2** offer the best quality at 4-bit for GPU
3. Below Q3/Q2, quality drops sharply — avoid unless memory-critical
4. **imatrix** IQ4_XS nearly matches Q5_K_M at Q4 size
5. FP8 is excellent if your GPU supports it

---

## Advanced: Custom Quantization

### Full Pipeline: HF → GGUF → Quantized

```bash
#!/bin/bash
# quantize.sh - Complete quantization pipeline

MODEL_PATH="meta-llama/Llama-3.2-3B-Instruct"
OUTPUT_DIR="./quantized-models"
LLAMA_CPP_DIR="./llama.cpp"

# Step 1: Download and convert to F16 GGUF
python $LLAMA_CPP_DIR/convert_hf_to_gguf.py \
  $MODEL_PATH \
  --outfile $OUTPUT_DIR/model-f16.gguf \
  --outtype f16

# Step 2: Generate imatrix
$LLAMA_CPP_DIR/build/bin/llama-imatrix \
  -m $OUTPUT_DIR/model-f16.gguf \
  -f calibration.txt \
  -o $OUTPUT_DIR/imatrix.dat \
  --chunks 100

# Step 3: Quantize to multiple formats
for QUANT in Q4_K_M Q5_K_M Q6_K Q8_0 IQ4_XS; do
  echo "Quantizing to $QUANT..."
  if [[ "$QUANT" == IQ* ]]; then
    $LLAMA_CPP_DIR/build/bin/llama-quantize \
      --imatrix $OUTPUT_DIR/imatrix.dat \
      $OUTPUT_DIR/model-f16.gguf \
      $OUTPUT_DIR/model-${QUANT,,}.gguf \
      $QUANT
  else
    $LLAMA_CPP_DIR/build/bin/llama-quantize \
      $OUTPUT_DIR/model-f16.gguf \
      $OUTPUT_DIR/model-${QUANT,,}.gguf \
      $QUANT
  fi
done

echo "Done! Models saved to $OUTPUT_DIR/"
ls -lh $OUTPUT_DIR/
```

### Benchmarking Different Quantizations

```bash
#!/bin/bash
# bench-quant.sh

for QUANT in model-q4_k_m.gguf model-q5_k_m.gguf model-q6_k.gguf; do
  echo "=== $QUANT ==="
  ./llama-bench -m "$QUANT" -ngl 99 -p 512 -n 128 -r 3
  echo ""
done
```

---

## Troubleshooting

### Common Issues

**1. "Quantized model produces garbage output"**
- Verify the chat template matches the model
- Ensure the GGUF was converted correctly (re-convert from HF)
- Try a different quantization level (Q4_K_M instead of Q2_K)

**2. "GPTQ quantization OOM during calibration"**
```python
# Use fewer calibration samples
model.quantize(tokenizer, nsamples=64)

# Use smaller max length
model.quantize(tokenizer, max_length=512)
```

**3. "AWQ quantization fails"**
```bash
# Ensure correct autoawq version
pip install autoawq --upgrade

# Use compatible CUDA version
pip install autoawq --index-url https://casper-hansen.github.io/autoawq/whl/cu121
```

**4. "EXL2 model won't load"**
```bash
# Check VRAM usage
nvidia-smi

# Try a lower bpw
# 4.0bpw → 3.0bpw

# Ensure exllamav2 is up to date
pip install exllamav2 --upgrade
```

**5. "vLLM rejects my quantized model"**
```bash
# Ensure quantization flag matches the model format
--quantization awq    # For AWQ models
--quantization gptq   # For GPTQ models
--quantization fp8    # For FP8 models
```

---

## 中文版本

### 简介

量化是将模型权重从高精度浮点数（FP16/FP32）转换为低精度（INT4/INT8）的技术，可以减少 50-75% 的内存使用，同时保持较好的质量。

### 常见格式对比

| 格式 | 适用场景 | 推荐量化 | 运行时 |
|------|---------|---------|--------|
| **GGUF** | CPU/本地推理 | Q4_K_M | Ollama, llama.cpp |
| **AWQ** | GPU 生产部署 | W4A16 | vLLM |
| **GPTQ** | GPU 推理 | 4bit | vLLM |
| **EXL2** | 单 GPU 极致质量 | 4.0bpw | ExLlamaV2 |
| **FP8** | H100 集群 | W8A8 | vLLM |

### GGUF 量化（最常用）

```bash
# 转换模型
python convert_hf_to_gguf.py ./model --outfile model-f16.gguf --outtype f16

# 量化
./llama-quantize model-f16.gguf model-q4_k_m.gguf Q4_K_M
```

### 推荐选择

- **新手入门：** GGUF Q4_K_M（通过 Ollama 或 LM Studio）
- **生产部署：** AWQ + vLLM
- **极致质量：** EXL2 4.0bpw
- **H100 集群：** FP8 + vLLM

### 量化对质量的影响

| 量化等级 | 大小（7B） | 质量损失 | 建议 |
|---------|-----------|---------|------|
| Q4_K_M | 4.5 GB | ~2% | **推荐** |
| Q5_K_M | 5.5 GB | ~1% | 质量优先 |
| Q8_0 | 7.2 GB | <0.5% | 接近无损 |
| Q2_K | 2.8 GB | ~20% | 仅限极端内存不足 |

---

*Last updated: 2025-01 | [GGUF Spec](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md) | [GPTQ Paper](https://arxiv.org/abs/2210.17323) | [AWQ Paper](https://arxiv.org/abs/2306.00978)*
