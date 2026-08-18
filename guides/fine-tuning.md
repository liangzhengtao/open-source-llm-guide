# Fine-Tuning LLMs: LoRA, QLoRA, and Full Fine-Tuning

> **Fine-tuning** adapts a pre-trained model to your specific task, domain, or style. This guide covers LoRA, QLoRA, and full fine-tuning with practical examples.

---

## Table of Contents

- [Why Fine-Tune?](#why-fine-tune)
- [Methods Overview](#methods-overview)
- [Hardware Requirements](#hardware-requirements)
- [Dataset Preparation](#dataset-preparation)
- [LoRA Fine-Tuning](#lora-fine-tuning)
- [QLoRA Fine-Tuning](#qlora-fine-tuning)
- [Full Fine-Tuning](#full-fine-tuning)
- [Using Hugging Face TRL](#using-hugging-face-trl)
- [Using Unsloth (Fast LoRA)](#using-unsloth-fast-lora)
- [Merging LoRA Adapters](#merging-lora-adapters)
- [Exporting to GGUF / vLLM](#exporting-to-gguf--vllm)
- [Evaluation](#evaluation)
- [Proven Patterns](#best-practices)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## Why Fine-Tune?

Fine-tuning is ideal when:
- **Domain adaptation:** Medical, legal, financial text
- **Style transfer:** Match a specific writing style or tone
- **Task specialization:** Classification, extraction, summarization
- **Language adaptation:** Improve performance in a specific language
- **Instruction following:** Better adherence to your format

**Fine-tuning vs. RAG vs. Prompt Engineering:**

| Approach | When to Use | Cost | Complexity |
|----------|-------------|------|-----------|
| Prompt Engineering | Simple tasks, few examples | Free | Low |
| RAG | Knowledge-intensive, frequently updated data | Low | Medium |
| Fine-Tuning | Complex behaviors, style, domain vocabulary | Medium | High |
| Full Fine-Tuning | Maximum quality, sufficient data and compute | High | Very High |

---

## Methods Overview

### LoRA (Low-Rank Adaptation)

```
Original weights W (frozen):  4096 × 4096 = 16.7M params
LoRA adapter A:                4096 × 16   = 65K params
LoRA adapter B:                16 × 4096   = 65K params
Total trainable:               131K params (0.8% of original)
```

- **Memory:** 2-4 GB VRAM for 7B model
- **Speed:** Fast training (minutes to hours)
- **Quality:** Good for most tasks
- **Storage:** Adapters are 10-100 MB

### QLoRA (Quantized LoRA)

- Same as LoRA, but the base model is loaded in **4-bit NF4**
- **Memory:** 6-10 GB VRAM for 7B model (vs. 16+ GB for regular LoRA)
- **Quality:** Comparable to LoRA
- **Best for:** Consumer GPUs (RTX 3060, 4060)

### Full Fine-Tuning

- Updates **all** model weights
- **Memory:** 60+ GB VRAM for 7B model
- **Speed:** Slow (hours to days)
- **Quality:** Best (when you have enough data)
- **Best for:** Large-scale domain adaptation

---

## Hardware Requirements

| Method | 7B Model | 13B Model | 70B Model |
|--------|----------|-----------|-----------|
| **LoRA (FP16)** | 16 GB VRAM | 24 GB VRAM | 2x A100 80GB |
| **QLoRA (4-bit)** | 6 GB VRAM | 10 GB VRAM | 24 GB VRAM |
| **Full Fine-Tune** | 60 GB VRAM | 120 GB VRAM | 8x A100 |

### Recommended GPUs

| GPU | VRAM | Best For |
|-----|------|----------|
| RTX 4060 8GB | 8 GB | QLoRA 7B |
| RTX 4070 Ti 12GB | 12 GB | QLoRA 7B-13B |
| RTX 4090 24GB | 24 GB | LoRA 7B, QLoRA 70B |
| A100 80GB | 80 GB | Full fine-tune 7B |
| 2x A100 80GB | 160 GB | Full fine-tune 13B |

---

## Dataset Preparation

### Dataset Formats

**Chat Format (recommended for chat models):**

```json
{
  "messages": [
    {"role": "system", "content": "You are a medical assistant."},
    {"role": "user", "content": "What are the symptoms of diabetes?"},
    {"role": "assistant", "content": "Common symptoms of diabetes include..."}
  ]
}
```

**Completion Format:**

```json
{
  "prompt": "Classify the sentiment: 'This movie was amazing!'",
  "completion": "Positive. The review expresses strong enthusiasm."
}
```

**Alpaca Format:**

```json
{
  "instruction": "Translate the following text to French.",
  "input": "Hello, how are you?",
  "output": "Bonjour, comment allez-vous?"
}
```

### Creating a Dataset

```python
import json

# Create training data
training_data = [
    {
        "messages": [
            {"role": "system", "content": "You are a helpful coding assistant specialized in Python."},
            {"role": "user", "content": "How do I read a CSV file in Python?"},
            {"role": "assistant", "content": "You can read a CSV file using pandas:\n\n```python\nimport pandas as pd\ndf = pd.read_csv('file.csv')\nprint(df.head())\n```\n\nOr with the built-in csv module:\n\n```python\nimport csv\nwith open('file.csv', 'r') as f:\n    reader = csv.reader(f)\n    for row in reader:\n        print(row)\n```"}
        ]
    },
    # Add more examples...
]

# Save as JSONL
with open("train.jsonl", "w") as f:
    for item in training_data:
        f.write(json.dumps(item) + "\n")

print(f"Saved {len(training_data)} training examples")
```

### Dataset Quality Checklist

- [ ] At least 100 examples (ideally 1000+)
- [ ] Consistent format throughout
- [ ] Diverse examples (cover edge cases)
- [ ] No contradictory examples
- [ ] Clean, well-formatted text
- [ ] Proper chat template formatting
- [ ] Train/eval split (90/10)

### Public Datasets

```python
from datasets import load_dataset

# Load popular fine-tuning datasets
dataset = load_dataset("HuggingFaceH4/ultrachat_200k", split="train[:1000]")

# Load code instruction dataset
dataset = load_dataset("niklai/evol-codealpaca-v1", split="train[:1000]")

# Load medical dataset
dataset = load_dataset("medalpaca/medical_meadow_medical_flashcards", split="train")
```

---

## LoRA Fine-Tuning

### Using Hugging Face PEFT + Transformers

```python
from transformers import (
    AutoModelForCausalLM,
    AutoTokenizer,
    TrainingArguments,
    Trainer,
)
from peft import LoraConfig, get_peft_model, TaskType
from datasets import load_dataset
import torch

# Load model
model_name = "meta-llama/Llama-3.2-3B-Instruct"
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.bfloat16,
    device_map="auto",
)
tokenizer = AutoTokenizer.from_pretrained(model_name)
tokenizer.pad_token = tokenizer.eos_token

# Configure LoRA
lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    r=16,                     # Rank (higher = more capacity, more memory)
    lora_alpha=32,            # Scaling factor
    lora_dropout=0.05,        # Dropout
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                     "gate_proj", "up_proj", "down_proj"],
    bias="none",
)

# Apply LoRA
model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# Output: trainable params: 12,583,936 || all params: 3,224,641,536 || trainable%: 0.3902

# Load dataset
dataset = load_dataset("json", data_files="train.jsonl", split="train")

# Tokenize
def tokenize_function(examples):
    texts = []
    for messages in examples["messages"]:
        text = tokenizer.apply_chat_template(messages, tokenize=False)
        texts.append(text)
    return tokenizer(texts, truncation=True, max_length=2048, padding="max_length")

tokenized_dataset = dataset.map(tokenize_function, batched=True, remove_columns=dataset.column_names)

# Training arguments
training_args = TrainingArguments(
    output_dir="./lora-llama3.2-3b",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-4,
    weight_decay=0.01,
    warmup_ratio=0.03,
    lr_scheduler_type="cosine",
    logging_steps=10,
    save_strategy="steps",
    save_steps=100,
    bf16=True,
    gradient_checkpointing=True,
    report_to="none",
)

# Train
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset,
)

trainer.train()

# Save adapter
model.save_pretrained("./lora-adapter")
tokenizer.save_pretrained("./lora-adapter")
```

### LoRA Hyperparameter Guide

| Parameter | Range | Effect | Default |
|-----------|-------|--------|---------|
| `r` (rank) | 4-64 | Higher = more capacity | 16 |
| `lora_alpha` | 16-64 | Scaling (usually 2× rank) | 32 |
| `lora_dropout` | 0.0-0.1 | Regularization | 0.05 |
| `target_modules` | List | Which layers to adapt | All linear |
| `learning_rate` | 1e-5 to 3e-4 | Step size | 2e-4 |
| `epochs` | 1-5 | Passes over data | 3 |

**Tuning tips:**
- Start with `r=16, alpha=32`
- For more capacity: increase `r` to 32 or 64
- For less overfitting: lower `r`, increase dropout
- Always use `target_modules` that include attention layers

---

## QLoRA Fine-Tuning

QLoRA loads the base model in 4-bit NF4 quantization, dramatically reducing memory usage.

```python
from transformers import (
    AutoModelForCausalLM,
    AutoTokenizer,
    BitsAndBytesConfig,
    TrainingArguments,
)
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
from trl import SFTTrainer
from datasets import load_dataset
import torch

# 4-bit quantization config
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,
)

# Load model in 4-bit
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.2-3B-Instruct",
    quantization_config=bnb_config,
    device_map="auto",
    trust_remote_code=True,
)
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-3B-Instruct")
tokenizer.pad_token = tokenizer.eos_token

# Prepare for training
model = prepare_model_for_kbit_training(model)

# LoRA config
lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                     "gate_proj", "up_proj", "down_proj"],
    bias="none",
    task_type="CAUSAL_LM",
)

model = get_peft_model(model, lora_config)

# Load dataset
dataset = load_dataset("json", data_files="train.jsonl", split="train")

# Training arguments
training_args = TrainingArguments(
    output_dir="./qlora-llama3.2-3b",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-4,
    weight_decay=0.01,
    warmup_ratio=0.03,
    lr_scheduler_type="cosine",
    logging_steps=10,
    save_steps=100,
    bf16=True,
    gradient_checkpointing=True,
    optim="paged_adamw_8bit",  # 8-bit optimizer for extra memory savings
    report_to="none",
)

# Use SFTTrainer for easier setup
trainer = SFTTrainer(
    model=model,
    args=training_args,
    train_dataset=dataset,
    dataset_text_field=None,
    max_seq_length=2048,
    packing=True,  # Pack multiple short examples into one sequence
)

trainer.train()

# Save
model.save_pretrained("./qlora-adapter")
```

### QLoRA vs LoRA Memory Comparison

| Method | 3B Model | 7B Model | 13B Model |
|--------|----------|----------|-----------|
| LoRA (FP16) | 8 GB | 16 GB | 24 GB |
| QLoRA (4-bit) | 4 GB | 6 GB | 10 GB |
| **Memory savings** | **50%** | **62%** | **58%** |

---

## Full Fine-Tuning

Full fine-tuning updates all model parameters. Requires significantly more memory.

```python
from transformers import (
    AutoModelForCausalLM,
    AutoTokenizer,
    TrainingArguments,
    Trainer,
)
from datasets import load_dataset
import torch

# Load model in FP16
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.2-3B-Instruct",
    torch_dtype=torch.bfloat16,
    device_map="auto",
)
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-3B-Instruct")
tokenizer.pad_token = tokenizer.eos_token

# Load and tokenize dataset
dataset = load_dataset("json", data_files="train.jsonl", split="train")

def tokenize(examples):
    texts = [tokenizer.apply_chat_template(m, tokenize=False) for m in examples["messages"]]
    return tokenizer(texts, truncation=True, max_length=2048, padding="max_length")

tokenized = dataset.map(tokenize, batched=True, remove_columns=dataset.column_names)

# Training
training_args = TrainingArguments(
    output_dir="./full-ft-llama3.2-3b",
    num_train_epochs=1,          # Use fewer epochs for full fine-tuning
    per_device_train_batch_size=2,
    gradient_accumulation_steps=8,
    learning_rate=5e-6,          # Lower LR for full fine-tuning
    weight_decay=0.01,
    warmup_ratio=0.1,
    lr_scheduler_type="cosine",
    bf16=True,
    gradient_checkpointing=True,
    save_strategy="steps",
    save_steps=200,
    logging_steps=10,
    report_to="none",
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized,
)

trainer.train()
trainer.save_model("./full-ft-model")
```

### LoRA vs Full Fine-Tuning

| Aspect | LoRA / QLoRA | Full Fine-Tuning |
|--------|-------------|-----------------|
| Trainable params | 0.1-1% | 100% |
| Memory | 6-16 GB | 60+ GB |
| Training time | Minutes-hours | Hours-days |
| Quality (small data) | Good | Risk of overfitting |
| Quality (large data) | Good | Best |
| Multi-task | Swap adapters | Separate models |

---

## Using Hugging Face TRL

TRL (Transformer Reinforcement Learning) provides high-level trainers for SFT, DPO, and RLHF.

### SFT (Supervised Fine-Tuning)

```python
from trl import SFTTrainer, SFTConfig
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from peft import LoraConfig
from datasets import load_dataset
import torch

model = AutoModelForCausalLM.from_pretrained(
    "Qwen/Qwen2.5-7B-Instruct",
    torch_dtype=torch.bfloat16,
    device_map="auto",
)
tokenizer = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-7B-Instruct")

dataset = load_dataset("json", data_files="train.jsonl", split="train")

sft_config = SFTConfig(
    output_dir="./sft-qwen2.5-7b",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-4,
    lr_scheduler_type="cosine",
    warmup_ratio=0.03,
    bf16=True,
    gradient_checkpointing=True,
    max_seq_length=2048,
    packing=True,
    logging_steps=10,
    save_strategy="steps",
    save_steps=100,
)

lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules="all-linear",
    task_type="CAUSAL_LM",
)

trainer = SFTTrainer(
    model=model,
    args=sft_config,
    train_dataset=dataset,
    peft_config=lora_config,
)

trainer.train()
```

### DPO (Direct Preference Optimization)

```python
from trl import DPOTrainer, DPOConfig

# DPO requires preference data with chosen/rejected pairs
# Format: {"prompt": "...", "chosen": "...", "rejected": "..."}

dpo_config = DPOConfig(
    output_dir="./dpo-model",
    num_train_epochs=1,
    per_device_train_batch_size=2,
    learning_rate=5e-7,
    beta=0.1,  # KL penalty
    bf16=True,
    gradient_checkpointing=True,
)

trainer = DPOTrainer(
    model=model,
    ref_model=ref_model,  # Reference model (frozen copy)
    args=dpo_config,
    train_dataset=preference_dataset,
    tokenizer=tokenizer,
)

trainer.train()
```

---

## Using Unsloth (Fast LoRA)

Unsloth provides 2-5x faster LoRA training with 60% less memory.

### Installation

```bash
pip install unsloth
```

### Quick Start

```python
from unsloth import FastLanguageModel
import torch

# Load model with Unsloth optimizations
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/Llama-3.2-3B-Instruct",
    max_seq_length=2048,
    dtype=None,  # Auto-detect
    load_in_4bit=True,
)

# Apply LoRA
model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                     "gate_proj", "up_proj", "down_proj"],
    lora_alpha=16,
    lora_dropout=0,
    bias="none",
    use_gradient_checkpointing="unsloth",  # Unsloth's optimized checkpointing
    random_state=42,
)

# Training with TRL
from trl import SFTTrainer, SFTConfig
from datasets import load_dataset

dataset = load_dataset("json", data_files="train.jsonl", split="train")

trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    args=SFTConfig(
        output_dir="./unsloth-output",
        per_device_train_batch_size=4,
        gradient_accumulation_steps=4,
        num_train_epochs=3,
        learning_rate=2e-4,
        bf16=True,
        logging_steps=10,
        max_seq_length=2048,
        packing=True,
    ),
)

trainer.train()

# Save
model.save_pretrained("./unsloth-lora-adapter")
```

### Unsloth vs Standard Training

| Metric | Unsloth | Standard PEFT |
|--------|---------|---------------|
| Training speed | 2-5x faster | Baseline |
| Memory usage | 40-60% less | Baseline |
| Quality | Same | Same |
| Supported models | Llama, Mistral, Qwen, Gemma, Phi | All |

---

## Merging LoRA Adapters

### Merge into Full Model

```python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

# Load base model
base_model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.2-3B-Instruct",
    torch_dtype=torch.bfloat16,
)
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-3B-Instruct")

# Load and merge LoRA
model = PeftModel.from_pretrained(base_model, "./lora-adapter")
merged_model = model.merge_and_unload()

# Save merged model
merged_model.save_pretrained("./merged-model")
tokenizer.save_pretrained("./merged-model")
```

### Merge with CLI

```bash
# Using mergekit
pip install mergekit

cat > merge-config.yaml << 'EOF'
models:
  - model: meta-llama/Llama-3.2-3B-Instruct
    parameters:
      weight: 1.0
  - model: ./lora-adapter
    parameters:
      weight: 1.0
merge_method: linear
dtype: bfloat16
EOF

mergekit-yaml merge-config.yaml ./merged-output
```

---

## Exporting to GGUF / vLLM

### Export to GGUF (for Ollama / llama.cpp)

```bash
# Convert merged HF model to GGUF
cd llama.cpp
python convert_hf_to_gguf.py \
  /path/to/merged-model \
  --outfile model-f16.gguf \
  --outtype f16

# Quantize
./build/bin/llama-quantize model-f16.gguf model-q4_k_m.gguf Q4_K_M

# Use with Ollama
ollama create my-finetuned-model -f Modelfile
# Where Modelfile contains:
# FROM ./model-q4_k_m.gguf
```

### Export for vLLM

```python
# Simply push to Hugging Face Hub
from huggingface_hub import HfApi

api = HfApi()
api.upload_folder(
    folder_path="./merged-model",
    repo_id="your-username/llama3.2-3b-finetuned",
    repo_type="model",
)

# Then serve with vLLM
# vllm serve your-username/llama3.2-3b-finetuned
```

### Convert LoRA to GGUF (without merging)

```bash
# llama.cpp can convert LoRA directly
python convert_lora_to_gguf.py \
  ./lora-adapter \
  --base-model-name meta-llama/Llama-3.2-3B-Instruct \
  --outfile adapter.gguf

# Use with Ollama
# Modelfile:
# FROM llama3.2
# ADAPTER ./adapter.gguf
```

---

## Evaluation

### Quick Evaluation

```python
from transformers import pipeline

# Test the fine-tuned model
pipe = pipeline("text-generation", model="./merged-model", device_map="auto")

test_prompts = [
    "What is the capital of France?",
    "Write a Python function to reverse a string.",
    "Explain photosynthesis to a 10-year-old.",
]

for prompt in test_prompts:
    output = pipe(prompt, max_new_tokens=200, temperature=0.3)
    print(f"Q: {prompt}")
    print(f"A: {output[0]['generated_text']}\n")
```

### Benchmark with lm-eval-harness

```bash
pip install lm-eval

# Run MMLU benchmark
lm_eval --model hf \
  --model_args pretrained=./merged-model,dtype=bfloat16 \
  --tasks mmlu \
  --num_fewshot 5 \
  --batch_size 8

# Run HumanEval (coding)
lm_eval --model hf \
  --model_args pretrained=./merged-model \
  --tasks humaneval \
  --batch_size 8
```

### Compare Before and After

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

# Load both models
base = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.2-3B-Instruct", torch_dtype=torch.bfloat16, device_map="auto")
finetuned = AutoModelForCausalLM.from_pretrained("./merged-model", torch_dtype=torch.bfloat16, device_map="auto")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-3B-Instruct")

prompt = "Your test prompt here"
inputs = tokenizer(prompt, return_tensors="pt").to("cuda")

for name, model in [("Base", base), ("Fine-tuned", finetuned)]:
    output = model.generate(**inputs, max_new_tokens=200, temperature=0.0)
    print(f"=== {name} ===")
    print(tokenizer.decode(output[0], skip_special_tokens=True))
    print()
```

---

## Proven Patterns

### Data

1. **Quality over quantity:** 500 high-quality examples > 5000 mediocre ones
2. **Diverse examples:** Cover edge cases and varied inputs
3. **Consistent format:** Same prompt template throughout
4. **Eval set:** Always hold out 10% for evaluation

### Training

1. **Start with QLoRA:** Most accessible, good quality
2. **Lower learning rate for full fine-tune:** 5e-6 vs 2e-4 for LoRA
3. **Use gradient checkpointing:** Saves 30-40% memory
4. **Use packing:** Combine short examples for efficiency
5. **Monitor eval loss:** Stop if it starts increasing (overfitting)

### LoRA Specific

1. **Rank 16 is a good default** for most tasks
2. **Target all linear layers** for best quality
3. **alpha = rank** or **alpha = 2× rank**
4. **Multiple adapters:** Train separate LoRAs for different tasks

### Common Mistakes

- [ ] Using wrong chat template
- [ ] Too few training examples (<50)
- [ ] Overfitting (no eval set)
- [ ] Learning rate too high
- [ ] Not using gradient checkpointing
- [ ] Wrong tokenizer padding token

---

## Troubleshooting

### Common Issues

**1. "CUDA out of memory" during training**
```python
# Reduce batch size
per_device_train_batch_size=1

# Increase gradient accumulation
gradient_accumulation_steps=16

# Enable gradient checkpointing
gradient_checkpointing=True

# Use 8-bit optimizer
optim="paged_adamw_8bit"

# Reduce max sequence length
max_seq_length=1024
```

**2. "Loss not decreasing"**
- Check dataset formatting (correct chat template)
- Increase learning rate (try 1e-4)
- Increase number of epochs
- Ensure data is shuffled

**3. "Model quality degraded after fine-tuning"**
- You may be overfitting — reduce epochs, add dropout
- Check for data quality issues
- Use a lower learning rate
- Ensure training data matches the model's expected format

**4. "LoRA adapter not loading"**
```python
# Ensure correct loading
from peft import PeftModel
model = AutoModelForCausalLM.from_pretrained(base_model_path)
model = PeftModel.from_pretrained(model, adapter_path)
```

**5. "Training is extremely slow"**
```bash
# Check GPU utilization
nvidia-smi -l 1

# Ensure bf16 is enabled
bf16=True

# Use packing for short examples
packing=True

# Increase batch size if memory allows
per_device_train_batch_size=8
```

---

## 中文版本

### 简介

微调（Fine-tuning）是将预训练模型适配到特定任务、领域或风格的过程。本指南涵盖三种主要方法：

| 方法 | 显存需求（7B） | 训练时间 | 质量 |
|------|-------------|---------|------|
| **LoRA** | 16 GB | 分钟-小时 | 好 |
| **QLoRA** | 6 GB | 分钟-小时 | 好 |
| **全量微调** | 60 GB | 小时-天 | 最好 |

### QLoRA 快速开始

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
from peft import LoraConfig, get_peft_model
from trl import SFTTrainer

# 4-bit 量化加载
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype="bfloat16",
)

model = AutoModelForCausalLM.from_pretrained(
    "Qwen/Qwen2.5-7B-Instruct",
    quantization_config=bnb_config,
    device_map="auto"
)

# LoRA 配置
lora_config = LoraConfig(
    r=16, lora_alpha=32,
    target_modules="all-linear",
    task_type="CAUSAL_LM"
)

model = get_peft_model(model, lora_config)
# 训练...
```

### 数据集格式

```json
{
  "messages": [
    {"role": "system", "content": "你是一个专业的医疗助手。"},
    {"role": "user", "content": "糖尿病有哪些症状？"},
    {"role": "assistant", "content": "糖尿病的常见症状包括..."}
  ]
}
```

### 最佳实践

1. **数据质量优于数量：** 500 个高质量样本 > 5000 个低质量样本
2. **从 QLoRA 开始：** 最易用，质量好
3. **监控 eval loss：** 防止过拟合
4. **使用正确的 chat template：** 匹配目标模型

### 导出和使用

```bash
# 导出为 GGUF（用于 Ollama）
python convert_hf_to_gguf.py ./merged-model --outfile model.gguf --outtype f16
./llama-quantize model.gguf model-q4_k_m.gguf Q4_K_M

# 在 Ollama 中使用
ollama create my-model -f Modelfile
```

---

*Last updated: 2025-01 | [PEFT](https://github.com/huggingface/peft) | [TRL](https://github.com/huggingface/trl) | [Unsloth](https://github.com/unslothai/unsloth)*
