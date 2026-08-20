[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# オープンソース LLM ガイド

### 自分のハードウェアで AI モデルを動かそう。セットアップから本番デプロイまでの実践ガイド全10本。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## これは何か？

大規模言語モデル（LLM）をローカルで実行するための実践ガイド集です。プライベート AI アシスタントを開発したい方、オープンソースモデルを調査したい研究者、本番環境の推論パイプラインを構築するエンジニアまで、あらゆる方に対応しています。

**クラウド API は不要。データ共有なし。完全なコントロール。**

---

## ガイド一覧

| # | ガイド | 説明 |
|---|-------|-------------|
| 1 | [**Ollama セットアップ**](guides/ollama-setup.md) | LLM をローカルで実行する最も簡単な方法 — インストール、モデル取得、チャット |
| 2 | [**LM Studio**](guides/lm-studio.md) | ローカル LLM のダウンロード・管理・チャットができるデスクトップ GUI |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | C/C++ 推論エンジンをソースからビルド — 最大パフォーマンス |
| 4 | [**vLLM デプロイ**](guides/vllm-deployment.md) | PagedAttention と連続バッチ処理による本番向け LLM サービス |
| 5 | [**モデル量子化**](guides/quantization.md) | GGUF、GPTQ、AWQ、EXL2 — 小さい GPU で大きなモデルを動かす |
| 6 | [**ファインチューニング**](guides/fine-tuning.md) | LoRA、QLoRA、フルファインチューニング — モデルをドメインに適応 |
| 7 | [**RAG 構築**](guides/rag-setup.md) | ローカル LLM で RAG（検索拡張生成）パイプラインを構築 |
| 8 | [**GPU 選定**](guides/gpu-selection.md) | 適切な GPU の選び方 — ベンチマーク、VRAM 表、購入ガイド |
| 9 | [**モデル比較**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — ベンチマークと推奨事項 |
| 10 | [**API 互換性**](guides/api-compatibility.md) | OpenAI 互換のローカルサーバー — OpenAI からゼロコード変更で移行 |

---

## クイックスタート

### 最速：Ollama（1分）

```bash
# インストール
curl -fsSL https://ollama.com/install.sh | sh

# モデルを実行
ollama run llama3.2

# これだけでローカル LLM が動作します。
```

### Python（OpenAI 互換）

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

## 対象読者

| あなたは... | ここから始めましょう |
|------------|-----------|
| **ローカル LLM 初心者** | [Ollama セットアップ](guides/ollama-setup.md) → [モデル比較](guides/model-comparison.md) |
| **GUI が欲しい** | [LM Studio](guides/lm-studio.md) |
| **API サービスを構築中** | [vLLM デプロイ](guides/vllm-deployment.md) → [API 互換性](guides/api-compatibility.md) |
| **ハードウェアが限定的** | [量子化](guides/quantization.md) → [GPU 選定](guides/gpu-selection.md) |
| **モデルをファインチューニングしたい** | [ファインチューニング](guides/fine-tuning.md) |
| **ナレッジベースを構築中** | [RAG 構築](guides/rag-setup.md) |
| **最高性能が必要** | [llama.cpp](guides/llama-cpp.md) → [GPU 選定](guides/gpu-selection.md) |
| **OpenAI API から移行中** | [API 互換性](guides/api-compatibility.md) |

---

## ハードウェア要件 早見表

| モデルサイズ | RAM（Q4） | GPU VRAM（Q4） | 例となるハードウェア |
|------------|----------|---------------|-----------------|
| 1B-3B | 2-4 GB | 2-4 GB | 最新のノートPC |
| 7B-8B | 5-6 GB | 6 GB | RTX 3060, M1 Mac |
| 13B | 8-10 GB | 12 GB | RTX 4070, M2 Pro |
| 34B | 20-24 GB | 24 GB | RTX 4090, M3 Max |
| 70B | 40+ GB | 48+ GB | A100, M2 Ultra |

> 詳細な推奨事項は [GPU 選定ガイド](guides/gpu-selection.md) をご覧ください。

---

## 人気モデル

| モデル | 最適用途 | サイズ | ライセンス |
|-------|----------|-------|---------|
| **Qwen 2.5** | 多言語、コーディング | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | 汎用 | 1B-405B | Llama 3.x |
| **DeepSeek R1** | 推論、数学 | 1.5B-671B | MIT（蒸留版） |
| **Gemma 2** | 高効率推論 | 2B-27B | Gemma |
| **Mistral** | 高速、ヨーロッパ製 | 7B-123B | Apache 2.0 |
| **Phi-3.5** | 小型高性能 | 3.8B-14B | MIT |

> ベンチマークは [モデル比較ガイド](guides/model-comparison.md) をご覧ください。

---

## プロジェクト構成

```
open-source-llm-guide/
├── README.md                          # 本ファイル
├── README.zh.md                       # 中国語版
├── LICENSE                            # MIT ライセンス
├── CONTRIBUTING.md                    # コントリビューションガイド
├── SECURITY.md                        # セキュリティポリシー
├── CODE_OF_CONDUCT.md                 # コミュニティガイドライン
├── CHANGELOG.md                       # バージョン履歴
├── guides/
│   ├── ollama-setup.md               # ガイド 1：Ollama
│   ├── lm-studio.md                  # ガイド 2：LM Studio
│   ├── llama-cpp.md                  # ガイド 3：llama.cpp
│   ├── vllm-deployment.md            # ガイド 4：vLLM
│   ├── quantization.md               # ガイド 5：量子化
│   ├── fine-tuning.md                # ガイド 6：ファインチューニング
│   ├── rag-setup.md                  # ガイド 7：RAG
│   ├── gpu-selection.md              # ガイド 8：GPU 選定
│   ├── model-comparison.md           # ガイド 9：モデル比較
│   └── api-compatibility.md          # ガイド 10：API 互換性
└── .github/
    ├── workflows/ci.yml              # CI ワークフロー
    ├── ISSUE_TEMPLATE/               # Issue テンプレート
    └── pull_request_template.md      # PR テンプレート
```

---

## コントリビューション

コントリビューションを歓迎します！ガイドラインは [CONTRIBUTING.md](CONTRIBUTING.md) をご覧ください。

コントリビューションの方法：
- 誤りや古い情報を修正
- お使いのハードウェアのベンチマークを追加
- ガイドを他の言語に翻訳
- 新しいガイドを追加（例：Apple MLX、TensorRT-LLM、SGLang）

---

## コミュニティ

- **GitHub Discussions:** 質問、経験の共有
- **Issues:** バグ報告、機能リクエスト
- **Pull Requests:** 改善のコントリビューション

---

## ライセンス

本プロジェクトは [MIT ライセンス](LICENSE) の下で公開されています。

---

## Star History

このガイドが役に立ったら、ぜひ Star をお願いします！

---

*[Ollama](https://github.com/ollama/ollama) コミュニティに触発されました。178Kスターを獲得したこのプロジェクトは、ローカル AI の力を証明しています。自分の手で AI を動かしたいすべての方のために。*
