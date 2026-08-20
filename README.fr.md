[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Guide des LLM Open Source

### Exécutez des modèles d'IA sur votre propre matériel. 10 guides pratiques, de l'installation au déploiement en production.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## Qu'est-ce que c'est ?

Une collection de guides pratiques pour exécuter des modèles de langage de grande taille (LLM) en local. Que vous soyez un développeur souhaitant un assistant IA privé, un chercheur explorant des modèles open source, ou un ingénieur construisant des pipelines d'inférence en production — ce guide est fait pour vous.

**Pas d'API cloud. Pas de partage de données. Contrôle total.**

---

## Guides

| # | Guide | Description |
|---|-------|-------------|
| 1 | [**Installation d'Ollama**](guides/ollama-setup.md) | Le moyen le plus simple d'exécuter des LLM en local — installation, récupération de modèles, chat |
| 2 | [**LM Studio**](guides/lm-studio.md) | Interface graphique de bureau pour télécharger, gérer et discuter avec des LLM locaux |
| 3 | [**llama.cpp**](guides/llama-cpp.md) | Compiler le moteur d'inférence C/C++ depuis les sources — performances maximales |
| 4 | [**Déploiement vLLM**](guides/vllm-deployment.md) | Service LLM de niveau production avec PagedAttention et traitement par lots continu |
| 5 | [**Quantisation de modèles**](guides/quantization.md) | GGUF, GPTQ, AWQ, EXL2 — exécutez de plus grands modèles sur de plus petits GPU |
| 6 | [**Ajustement fin (Fine-Tuning)**](guides/fine-tuning.md) | LoRA, QLoRA, ajustement complet — adaptez les modèles à votre domaine |
| 7 | [**Mise en place du RAG**](guides/rag-setup.md) | Construisez un pipeline de génération augmentée par la recherche avec des LLM locaux |
| 8 | [**Choix du GPU**](guides/gpu-selection.md) | Choisissez le bon GPU — benchmarks, tableaux VRAM, guide d'achat |
| 9 | [**Comparaison de modèles**](guides/model-comparison.md) | Llama vs Qwen vs DeepSeek vs Gemma — benchmarks et recommandations |
| 10 | [**Compatibilité API**](guides/api-compatibility.md) | Serveurs locaux compatibles OpenAI — migration depuis OpenAI sans modifier le code |

---

## Démarrage rapide

### Le plus rapide : Ollama (1 minute)

```bash
# Installer
curl -fsSL https://ollama.com/install.sh | sh

# Exécuter un modèle
ollama run llama3.2

# C'est tout. Vous exécutez un LLM local.
```

### Python (compatible OpenAI)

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

## Pour qui ?

| Vous êtes... | Commencez ici |
|------------|-----------|
| **Débutant en LLM local** | [Installation d'Ollama](guides/ollama-setup.md) → [Comparaison de modèles](guides/model-comparison.md) |
| **Vous souhaitez une interface graphique** | [LM Studio](guides/lm-studio.md) |
| **Vous construisez un service API** | [Déploiement vLLM](guides/vllm-deployment.md) → [Compatibilité API](guides/api-compatibility.md) |
| **Matériel limité** | [Quantisation](guides/quantization.md) → [Choix du GPU](guides/gpu-selection.md) |
| **Vous voulez ajuster des modèles** | [Ajustement fin](guides/fine-tuning.md) |
| **Construction d'une base de connaissances** | [Mise en place du RAG](guides/rag-setup.md) |
| **Performances maximales requises** | [llama.cpp](guides/llama-cpp.md) → [Choix du GPU](guides/gpu-selection.md) |
| **Migration depuis l'API OpenAI** | [Compatibilité API](guides/api-compatibility.md) |

---

## Exigences matérielles en un coup d'œil

| Taille du modèle | RAM (Q4) | VRAM GPU (Q4) | Exemple de matériel |
|------------|----------|---------------|-----------------|
| 1B-3B | 2-4 Go | 2-4 Go | Tout ordinateur portable récent |
| 7B-8B | 5-6 Go | 6 Go | RTX 3060, M1 Mac |
| 13B | 8-10 Go | 12 Go | RTX 4070, M2 Pro |
| 34B | 20-24 Go | 24 Go | RTX 4090, M3 Max |
| 70B | 40+ Go | 48+ Go | A100, M2 Ultra |

> Voir le [Guide de choix du GPU](guides/gpu-selection.md) pour des recommandations détaillées.

---

## Modèles populaires

| Modèle | Idéal pour | Tailles | Licence |
|-------|----------|-------|---------|
| **Qwen 2.5** | Multilingue, codage | 0.5B-72B | Apache 2.0 |
| **Llama 3.x** | Usage général | 1B-405B | Llama 3.x |
| **DeepSeek R1** | Raisonnement, mathématiques | 1.5B-671B | MIT (distillé) |
| **Gemma 2** | Inférence efficace | 2B-27B | Gemma |
| **Mistral** | Rapide, européen | 7B-123B | Apache 2.0 |
| **Phi-3.5** | Petit mais performant | 3.8B-14B | MIT |

> Voir le [Guide de comparaison de modèles](guides/model-comparison.md) pour les benchmarks.

---

## Structure du projet

```
open-source-llm-guide/
├── README.md                          # Ce fichier
├── README.zh.md                       # Version chinoise
├── LICENSE                            # Licence MIT
├── CONTRIBUTING.md                    # Guide de contribution
├── SECURITY.md                        # Politique de sécurité
├── CODE_OF_CONDUCT.md                 # Règles de la communauté
├── CHANGELOG.md                       # Historique des versions
├── guides/
│   ├── ollama-setup.md               # Guide 1 : Ollama
│   ├── lm-studio.md                  # Guide 2 : LM Studio
│   ├── llama-cpp.md                  # Guide 3 : llama.cpp
│   ├── vllm-deployment.md            # Guide 4 : vLLM
│   ├── quantization.md               # Guide 5 : Quantisation
│   ├── fine-tuning.md                # Guide 6 : Ajustement fin
│   ├── rag-setup.md                  # Guide 7 : RAG
│   ├── gpu-selection.md              # Guide 8 : Choix du GPU
│   ├── model-comparison.md           # Guide 9 : Comparaison de modèles
│   └── api-compatibility.md          # Guide 10 : Compatibilité API
└── .github/
    ├── workflows/ci.yml              # Workflow CI
    ├── ISSUE_TEMPLATE/               # Modèles d'issue
    └── pull_request_template.md      # Modèle de PR
```

---

## Contribuer

Les contributions sont les bienvenues ! Voir [CONTRIBUTING.md](CONTRIBUTING.md) pour les directives.

Ways to contribute :
- Corriger les erreurs ou les informations obsolètes
- Ajouter des benchmarks pour votre matériel
- Traduire les guides dans d'autres langues
- Ajouter de nouveaux guides (ex. : Apple MLX, TensorRT-LLM, SGLang)

---

## Communauté

- **GitHub Discussions :** Posez des questions, partagez vos expériences
- **Issues :** Signalez des bugs, demandez des fonctionnalités
- **Pull Requests :** Contribuez des améliorations

---

## Licence

Ce projet est sous licence [MIT](LICENSE).

---

## Historique des étoiles

Si vous trouvez ce guide utile, n'hésitez pas à lui donner une étoile !

---

*Inspiré par la communauté qui a fait d'[Ollama](https://github.com/ollama/ollama) un projet à 178K étoiles. Conçu pour tous ceux qui veulent exécuter l'IA selon leurs propres conditions.*
