<div align="center">

**English** · [简体中文](README_zh.md)

<img src="https://iili.io/2Gn6ZhB.png" alt="ZhengMing logo" width="120" />

# ZhengMing (争鸣)

**A Comprehensive Ecosystem for Benchmarking Large Language Models in Chinese Literature**

*数据集 · 基准 · 竞赛 · 开放榜单 —— 面向中文文学的大模型评测生态系统*

[![Datasets](https://img.shields.io/badge/Datasets-19-2563EB?style=flat-square)](#datasets)
[![Tasks](https://img.shields.io/badge/Tasks-7-7C3AED?style=flat-square)](#task-taxonomy)
[![Samples](https://img.shields.io/badge/Samples-34.7K-059669?style=flat-square)](#-overview)
[![LLMs Evaluated](https://img.shields.io/badge/LLMs%20Evaluated-17-D97706?style=flat-square)](#overall-results)

[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](ZhengMing/LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)](#-installation)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.1.2-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](#-installation)
[![GitHub Stars](https://img.shields.io/github/stars/isShayulajiao/ZhengMing?style=flat-square&logo=github&label=Stars)](https://github.com/isShayulajiao/ZhengMing/stargazers)

[![HuggingFace Datasets](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Datasets-FFD21E?style=flat-square)](https://huggingface.co/isShire)
[![Leaderboard](https://img.shields.io/badge/%F0%9F%8F%86%20Leaderboard-Live-FF9D00?style=flat-square)](https://huggingface.co/spaces/hzkkk/ZhengMing)
[![CCL 2025 Eval Workshop](https://img.shields.io/badge/CCL%202025%20Eval%20Workshop-E4572E?style=flat-square)](https://github.com/isShayulajiao/CCL25-Eval-ZhengMing)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#-contributing)

[🤗 Datasets](https://huggingface.co/isShire) ·
[🏆 Leaderboard](https://huggingface.co/spaces/hzkkk/ZhengMing) ·
[⚔️ CCL 2025 Eval Workshop](https://github.com/isShayulajiao/CCL25-Eval-ZhengMing) ·
[🚀 Evaluation](#-evaluation)

</div>

> [!NOTE]
> **中文简介**｜**ZhengMing（争鸣）** 是一个面向中文文学的开放式大模型评测生态系统，集 **数据、基准、竞赛、开放榜单** 于一体：覆盖古代汉语与现代汉语、7 类文学任务、19 个数据集（约 3.47 万条评测样本），对 17 个代表性大模型进行了系统评测，并在 **CCL 2025 Eval Workshop** 上举办了中文文学语言理解评测竞赛。

---

## 📑 Table of Contents

- [🔭 Overview](#-overview) · [✨ Key Features](#-key-features) · [📦 Benchmark](#-benchmark)
- [🏆 Leaderboard and Results](#-leaderboard-and-results) · [⚔️ CCL 2025 Evaluation Competition](#-ccl-2025-evaluation-competition)
- [🛠️ Installation](#-installation) · [🚀 Evaluation](#-evaluation) · [🗂️ Repository Structure](#-repository-structure)
- [🤝 Contributing](#-contributing) · [📄 License](#-license) · [⚠️ Disclaimer](#-disclaimer)

---

## 🔭 Overview

Large language models have made remarkable progress on general NLP tasks, yet their understanding of **Chinese literature** — which is rich in artistry, history, culture, and emotion — remains underexplored. Data scarcity and linguistic complexity (classical syntax, rhetorical devices, stylistic nuance, implicit evaluation) further limit literature-specific capabilities. Existing Chinese benchmarks either favor modern general-domain text or evaluate isolated literary tasks with inconsistent taxonomies and metrics.

**ZhengMing (争鸣)** closes this gap with an open, evolving evaluation ecosystem built from four tightly integrated components:

| 🧩 Component | 📌 What It Provides |
| :--- | :--- |
| 📚 **Dataset** | **19** Chinese literary datasets across **7** literary tasks, covering classical and modern Chinese, multiple genres, and sentence-/paragraph-/passage-level inputs. Combines reconstructed public datasets with domain-expert-built and expert-annotated data. |
| 📏 **Benchmark** | A unified zero-shot evaluation protocol with 4 structured label schemas and task-specific metrics (ACC, Weighted/Macro F1, MCC, EM, Entity-F1, BARTScore, BERTScore F1). |
| ⚔️ **Competition** | Chinese Literary Language Understanding Evaluation hosted at the **CCL 2025-Eval Workshop**: 89 registered teams, 5 valid final submissions, winning score **0.65**. |
| 🏆 **Open Leaderboard** | A continuously updated [HuggingFace Space](https://huggingface.co/spaces/hzkkk/ZhengMing) offering holistic ranking, task-level results, interactive side-by-side model comparison, and literary-AI readiness analysis. |

<p align="center">
  <img src="overall.png" alt="ZhengMing ecosystem overview" width="92%" />
</p>
<p align="center"><sub><b>Figure 1.</b> The ZhengMing ecosystem: data, benchmark, competition, and open leaderboard.</sub></p>

---

## ✨ Key Features

- 📚 **Large-Scale Benchmark** — 19 datasets, 7 literary tasks, and 34.7K evaluation samples.
- 🏛️ **Broad Literary Coverage** — spans classical and modern Chinese literature, diverse genres, and multiple text formats.
- 🧑‍🏫 **Expert-Annotated Data** — reconstructed public corpora plus domain-expert-built datasets (including a rare Republican-era newspaper literary criticism corpus) and expert-verified prompts.
- 🤖 **Comprehensive Evaluation** — evaluates 17 representative LLMs, including 15 general-purpose models and 2 literature-specific models, across generation, comprehension, classification, and fine-grained literary analysis.
- 🌐 **Open Evaluation Ecosystem** — integrates benchmark, competition, and an open leaderboard for reproducible and continuously updated evaluation.

---

## 📦 Benchmark

ZhengMing is a diverse, multi-task benchmark for Chinese literary NLP. Unlike benchmarks that rely heavily on LLM-generated data, it combines ancient and modern Chinese corpora with expert annotation, reducing synthetic bias while keeping construction cost-efficient.

<p align="center">
  <img src="overview.png" alt="ZhengMing benchmark overview" width="92%" />
</p>
<p align="center"><sub><b>Figure 2.</b> Overview of ZhengMing: 7 tasks and 19 datasets, from data construction to benchmark evaluation.</sub></p>

### Task Taxonomy

The 7 literary tasks are organized along Bloom's Taxonomy of cognitive levels:

| Task | Full Name | 中文 | What It Evaluates | Datasets | Primary Metrics |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LitKU** | Literary Knowledge Understanding | 古代文学知识理解 | Understanding and applying literary, historical, and cultural knowledge in classical Chinese texts | ACLUE, CHED | ACC, Weighted F1, Macro F1, MCC |
| **LitRC** | Literary Reading Comprehension | 文学阅读理解 | Contextual and semantic understanding of modern Chinese texts via completion and reading comprehension | ReadCom, PDRC, NCR | EM; ACC / F1 / MCC (NCR) |
| **LitLC** | Literary Language Comprehension | 文学语言理解 | Fine-grained linguistic and semantic analysis: adverbial extraction, NER, text classification, lexical semantics | AdvExt, CLNER, TouTiao, CINLID | EM, Entity-F1; ACC / F1 / MCC (TouTiao) |
| **LitSP** | Literary Style Prediction | 文学作品风格预测 | Authorship and source-text identification from stylistic and contextual cues | AuthIDE, PoePred, SSWJCls, PoeGen, TPoePred, AnalectGen | EM; ACC / F1 / MCC (AuthIDE) |
| **LitST** | Literary Style Transfer | 文学风格迁移 | Semantic-preserving transformation: classical-to-modern translation and idiom restoration | ClaTrans, CIPred | BARTScore, BERTScore F1; EM |
| **LitCT** | Literary Criticism Tendency | 现代文学批评倾向 | Sentiment and evaluative tendency in modern literary criticism (positive / neutral / negative) | CritSent | ACC, Weighted F1, Macro F1, MCC |
| **LitCM** | Literary Criticism Mining | 现代文学批评挖掘 | Extracting the literary work or publication being reviewed from modern literary criticism | CritNext | EM |

### Datasets

All 19 datasets are released on HuggingFace under [`isShire`](https://huggingface.co/isShire). Dataset names below link directly to their HuggingFace pages.

| Task | Dataset | Era | Format | Test Size | Label Schema | Metrics |
| :---: | :--- | :---: | :---: | ---: | :---: | :--- |
| LitKU | [ACLUE](https://huggingface.co/datasets/isShire/ACLUE) | Classical | Sentence | 2,000 | CLS | ACC, Weighted F1, Macro F1, MCC |
| LitKU | [CHED](https://huggingface.co/datasets/isShire/CHED) | Classical | Sentence | 2,000 | CLS | ACC, Weighted F1, Macro F1, MCC |
| LitRC | [ReadCom](https://huggingface.co/datasets/isShire/ReadCom) | Modern | Paragraph | 2,000 | REA | EM |
| LitRC | [PDRC](https://huggingface.co/datasets/isShire/PDRC) | Modern | Paragraph | 3,034 | REA | EM |
| LitRC | [NCR](https://huggingface.co/datasets/isShire/NCR) | Modern | Sentence | 2,596 | CLS | ACC, Weighted F1, Macro F1, MCC |
| LitLC | [AdvExt](https://huggingface.co/datasets/isShire/AdvExt) | Modern | Sentence | 2,000 | REA | EM |
| LitLC | [CLNER](https://huggingface.co/datasets/isShire/CLNER) | Modern | Sentence | 2,750 | NER | Entity-F1 |
| LitLC | [TouTiao](https://huggingface.co/datasets/isShire/TouTiao) | Modern | Sentence | 2,000 | CLS | ACC, Weighted F1, Macro F1, MCC |
| LitLC | [CINLID](https://huggingface.co/datasets/isShire/CINLID) | Modern | Sentence | 2,000 | REA | EM |
| LitSP | [AuthIDE](https://huggingface.co/datasets/isShire/AuthIDE) | Modern | Sentence | 6,064 | CLS | ACC, Weighted F1, Macro F1, MCC |
| LitSP | [PoePred](https://huggingface.co/datasets/isShire/PoePred) | Classical | Sentence | 1,723 | REA | EM |
| LitSP | [SSWJCls](https://huggingface.co/datasets/isShire/SSWJCls) | Classical | Sentence | 1,472 | REA | EM |
| LitSP | [PoeGen](https://huggingface.co/datasets/isShire/PoeGen) | Classical | Sentence | 610 | REA | EM |
| LitSP | [TPoePred](https://huggingface.co/datasets/isShire/TPoePred) | Classical | Sentence | 352 | REA | EM |
| LitSP | [AnalectGen](https://huggingface.co/datasets/isShire/AnalectGen) | Classical | Sentence | 1,024 | REA | EM |
| LitST | [ClaTrans](https://huggingface.co/datasets/isShire/ClaTrans) | Classical | Sentence | 2,000 | GEN | BARTScore, BERTScore F1 |
| LitST | [CIPred](https://huggingface.co/datasets/isShire/CIPred) | Modern | Sentence | 2,000 | REA | EM |
| LitCT | [CritSent](https://huggingface.co/datasets/isShire/Critbias) | Modern | Passage | 141 | CLS | ACC, Weighted F1, Macro F1, MCC |
| LitCM | [CritNext](https://huggingface.co/datasets/isShire/CritPred) | Modern | Passage | 829 | REA | EM |

> [!TIP]
> On HuggingFace, **CritSent** and **CritNext** are released as [`isShire/Critbias`](https://huggingface.co/datasets/isShire/Critbias) and [`isShire/CritPred`](https://huggingface.co/datasets/isShire/CritPred), respectively. Source corpora retain their original licenses (MIT, CC BY-SA 4.0, or public domain); see each dataset card for details.

### Evaluation Metrics

Each dataset is cast into a structured JSON instance (`id`, `query`, `text`, `answer`, plus a task-specific label field) and evaluated under one of four label schemas:

| Schema | Label Type | Typical Output | Metrics |
| :---: | :--- | :--- | :--- |
| **(a) CLS** | Classification | Option or class label | ACC, Weighted F1, Macro F1, MCC |
| **(b) REA** | Exact-match reasoning / prediction | Short normalized string or label | EM Accuracy |
| **(c) GEN** | Free-form generation | Sentence / paragraph | BARTScore, BERTScore F1 |
| **(d) NER** | Structured entity extraction | Entity spans and types | Entity-F1 |

**Metric definitions**

- **ACC** — accuracy over all instances.
- **Weighted F1 / Macro F1** — class-weighted and class-balanced F1, respectively; Macro F1 exposes weaknesses on minority labels.
- **MCC** — Matthews Correlation Coefficient; robust to class imbalance, with `0` indicating chance-level prediction.
- **EM** — exact-match accuracy after standard normalization of the response and gold answer.
- **Entity-F1** — span-level F1 for named entity recognition.
- **BARTScore** — generation quality scored by a BART model (may be negative; higher is better).
- **BERTScore F1** — semantic similarity F1 computed with `bert-base-multilingual-cased`.

All metrics except BARTScore lie in `[0, 1]`; higher values are always better.

### Prompt Construction and Quality Control

- For each dataset, **20 candidate prompts** were drafted by domain experts in literature and linguistics, incorporating task-specific prompting (TSP) and domain-specific prompting (DSP).
- An independent group of 10 experts rated prompts on **Accuracy (AC)**, **Naturalness (NA)**, and **Informativeness (IN)** on a 4-point scale; prompts with an average score **> 2** were retained.
- Annotation reliability improved steadily across five rounds: Fleiss' **κ** rose from **0.38–0.56** to **0.81–0.91**, and Krippendorff's **α** from **0.43–0.61** to **0.86–0.97**.
- Large datasets pair each sample with one randomly assigned prompt; smaller datasets pair each sample with all retained prompts to maximize prompt coverage.

**Reference evaluation protocol (as in the paper):** zero-shot, no external information, temperature and top-p both `1.0`, generation capped at 300 tokens for QA datasets and 1,024 tokens for others; closed-source LLMs accessed via API, open-weight LLMs run on a single A100 80GB GPU; each run repeated 5 times and averaged.

---

## 🏆 Leaderboard and Results

The continuously updated **[ZhengMing Open Leaderboard](https://huggingface.co/spaces/hzkkk/ZhengMing)** provides:

- 🥇 **Holistic benchmarking** — overall ranking plus task-level scores under a unified protocol;
- 🔍 **Interactive evaluation** — side-by-side comparison of model outputs across literary tasks;
- 🧭 **Literary AI readiness** — connecting benchmark scores to practical scenarios such as literary services, creative writing, academic research, and education.

### Overall Results

Overall average scores (ALL.Avg, zero-shot) of the 17 representative LLMs evaluated in the paper. Higher is better; **bold** marks the best score per category.

| # | Model | Category | Size | Overall Avg. |
| :---: | :--- | :--- | :---: | ---: |
| 1 | **Grok-3** | Proprietary (API) | — | 0.599 |
| 2 | GPT-4o | Proprietary (API) | — | 0.549 |
| 3 | GPT-3.5 | Proprietary (API) | — | 0.408 |
| 4 | InternLM2-7B | Open-source | 7B | 0.310 |
| 5 | Qwen2-7B | Open-source | 7B | 0.236 |
| 6 | Qwen1.5-7B | Open-source | 7B | 0.217 |
| 7 | Xunzi-7B | Literature-specific | 7B | 0.197 |
| 8 | Qwen2.5-7B | Open-source | 7B | 0.173 |
| 9 | Firefly-7B | Literature-specific | 7B | 0.159 |
| 10 | Qwen-7B | Open-source | 7B | 0.141 |
| 10 | Yi-6B | Open-source | 6B | 0.141 |
| 12 | Baichuan2-7B | Open-source | 7B | 0.127 |
| 13 | Llama3-8B | Open-source | 8B | 0.125 |
| 14 | Llama2-7B | Open-source | 7B | 0.115 |
| 15 | DeepSeekLLM-7B | Open-source | 7B | 0.108 |
| 15 | Bloomz-7B | Open-source | 7B | 0.108 |
| 17 | Baichuan-7B | Open-source | 7B | 0.105 |

<sub>Xunzi-7B and Firefly-7B are literature-specific models fine-tuned from Qwen2-7B and Baichuan-7B, respectively. Ties share a rank.</sub>

### Key Findings

- ⚖️ **Strong yet uneven literary capabilities.** Performance varies sharply across models and tasks. Even the best model, Grok-3, reaches only **0.599** under the zero-shot setting, and the best 7B open-source model, InternLM2-7B, reaches **0.310**.
- 🎯 **Literary proficiency is highly task-dependent.** Models perform relatively well on generation and contextual comprehension, but struggle with tasks requiring deep semantic integration and fine-grained linguistic analysis — relation-oriented reasoning (REA) shows the widest model spread (0.028–0.551), and NER remains particularly hard for most models.
- 🏛️ **Literary eras induce systematic disparities.** Stronger models tend to show larger advantages on modern literature, while smaller models are often relatively more competitive on classical literature — a scale-dependent gap between eras.
- 📈 **Scaling and alignment bring model-dependent gains.** Larger scale and SFT/RLHF alignment generally help, but the gains are non-monotonic and vary across model families. Notably, literature-specific fine-tuning does not always outperform general-purpose models (e.g., Xunzi-7B 0.197 vs. Qwen1.5-7B 0.217; Firefly-7B 0.159 vs. InternLM2-7B 0.310), suggesting it redistributes rather than uniformly improves capability.

---

## ⚔️ CCL 2025 Evaluation Competition

At the **CCL 2025-Eval Workshop** (the 24th China National Conference on Computational Linguistics, Jinan), ZhengMing hosted the **Chinese Literary Language Understanding Evaluation** competition. The competition attracted **2,000+ participants** and **89 registered teams** from academia and industry, with **5 teams** submitting valid final results. GPT-3.5-Turbo served as the baseline, and submitted models were capped at 7B parameters.

| Rank | Team | Affiliation | Score | Winning Strategy |
| :---: | :--- | :--- | :---: | :--- |
| 🥇 1 | 麦麦 | East China Normal University | **0.65** | Two-stage pipeline: continued pre-training (CPT) on classical Chinese corpora + supervised fine-tuning |
| 🥈 2 | V | Yunnan University | **0.60** | LoRA fine-tuning of InternLM2-7B + prompt optimization, one-shot demonstrations, and step-wise inference |
| 🥉 3 | 黑咖啡品味UDK | Beijing Normal University | **0.54** | Few-shot prompting + LoRA fine-tuning of Qwen2.5-7B-Instruct |
| 4 | cs1 | Beijing Institute of Technology | 0.50 | Unsupervised data + dual-instruction training with LoRA and Adapter-based sparse fine-tuning |
| 5 | 河豚帝国 | Shanghai University of Electric Power | −0.20 | Zero-shot evaluation of Qwen2-7B across the seven literary tasks |

The participating systems explored a wide spectrum of techniques — continued pre-training, SFT, LoRA/Adapter-based parameter-efficient tuning, prompt learning, few-shot learning, step-wise inference, and zero-shot evaluation. The winning strategy surpassed the GPT-3.5 baseline.

**Competition resources:** [CCL25-Eval-ZhengMing repository](https://github.com/isShayulajiao/CCL25-Eval-ZhengMing) · [Tianchi competition page](https://tianchi.aliyun.com/competition/entrance/532327) · [CCL 2025-Eval task list](https://cips-cl.org/static/CCL2025/cclEval/taskEvaluation) · [CCL 2025-Eval Overview (ACL Anthology)](https://aclanthology.org/2025.ccl-2.34/)

---

## 🛠️ Installation

**Prerequisites:** Linux, an NVIDIA GPU with CUDA, and [Conda](https://docs.conda.io/). The reference environment is defined in `environment.yml` (Python 3.10, PyTorch 2.1.2, Transformers 4.39.3, vLLM 0.4.0). The paper's experiments were conducted on a single A100 80GB GPU; smaller GPUs may require adjusting `dtype` or quantization options.

```bash
# 1. Clone the repository
git clone https://github.com/isShayulajiao/ZhengMing.git
cd ZhengMing/ZhengMing          # the nested folder containing src/, scripts/, environment.yml

# 2. Create and activate the Conda environment
conda env create -f environment.yml
conda activate zhengming_environment

# 3. Install the literary evaluation harness (based on lm-eval-harness)
cd src/literature-evaluation
pip install -e ".[multilingual]"
cd ../..
```

**Download the BART checkpoint (required for BARTScore):** download [bart_score.pth](https://drive.google.com/u/0/uc?id=1_7JfF7KOInb7ZrxKHIigTMR4ChVET01m&export=download) and place it at:

```text
src/metrics/BARTScore/bart_score.pth
```

> [!TIP]
> Users in mainland China may accelerate HuggingFace downloads with a mirror:
> ```bash
> export HF_ENDPOINT=https://hf-mirror.com
> ```

---

## 🚀 Evaluation

> All commands below assume your working directory is the **inner `ZhengMing/` folder** — the one containing `src/` and `scripts/`, i.e. `<repo>/ZhengMing`.

### Evaluate a HuggingFace Model

```bash
python src/eval.py \
    --model hf-causal-vllm \
    --tasks ZM_critsent \
    --model_args use_accelerate=True,pretrained=baichuan-inc/Baichuan2-7B-Base,tokenizer=baichuan-inc/Baichuan2-7B-Base,max_gen_toks=1024,use_fast=False,dtype=float16,trust_remote_code=True
```

### Evaluate a Local Model

If your model is stored locally, point both `pretrained` and `tokenizer` to the local model directory:

```bash
python src/eval.py \
    --model hf-causal-vllm \
    --tasks ZM_aclue \
    --model_args use_accelerate=True,pretrained=/path/to/your/model,tokenizer=/path/to/your/model,max_gen_toks=1024,dtype=float16,trust_remote_code=True
```

### Evaluate an API Model

```bash
export OPENAI_API_SECRET_KEY=YOUR_KEY_HERE

python src/eval.py \
    --model gpt-3.5-turbo \
    --tasks ZM_aclue,ZM_authide,ZM_critpred
```

### Supported Models and Useful Flags

Task identifiers use the `ZM_` prefix — e.g., `ZM_aclue`, `ZM_authide`, `ZM_critsent`, `ZM_critpred` — and multiple tasks can be passed as a comma-separated list. Common model backends:

| Model | Backend (`--model`) | Model | Backend (`--model`) | Model | Backend (`--model`) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Grok-3 / GPT-3.5 / GPT-4o | API | Llama2 | `llama` | Llama3 | `vllm` |
| BLOOM | `vllm` | Qwen / Qwen1.5 / Qwen2 / Qwen2.5 | `vllm` | DeepSeek | `vllm` |
| Baichuan / Baichuan2 | `llama` | InternLM2 | `llama` | Yi | `vllm` |
| Xunzi | `vllm` | Firefly | `llama` | — | — |

| Flag | Description |
| :--- | :--- |
| `--model` | Model backend shown in the table above (usually `hf-causal-vllm` supports most open-weight models). |
| `--model_args` | Comma-separated `key=value` pairs passed to the backend (`pretrained`, `tokenizer`, `dtype`, `max_gen_toks`, `trust_remote_code`, ...). |
| `--tasks` | One or more task IDs, comma-separated. |
| `--batch_size` | Evaluation batch size, e.g. `--batch_size 5`. |
| `--num_fewshot` | Number of few-shot demonstrations; defaults to `0` (zero-shot). |
| `--limit` | Evaluate only a subset of samples — intended for debugging only. |
| `--write_out` | Dump per-sample prompts, predictions, and gold answers. |
| `--output_path` | Write the JSON results to a file, e.g. `--output_path results/baichuan2.json`. |
| `--no_cache` | Disable response caching. |

The evaluator prints a Markdown result table and, when `--output_path` is set, saves the full JSON report. Preparation scripts showing the exact launch configuration are available in [`scripts/run_evaluation.sh`](ZhengMing/scripts/run_evaluation.sh).

> [!NOTE]
> If you encounter import errors for `lm_eval`, `tasks`, or `metrics` when running outside the Conda environment, add the source directories to `PYTHONPATH` (same as `scripts/run_evaluation.sh`):
> ```bash
> export PYTHONPATH="$PWD/src:$PWD/src/literature-evaluation:$PWD/src/metrics/BARTScore:$PYTHONPATH"
> ```

---

## 🗂️ Repository Structure

```text
ZhengMing/
├── README.md                     # This file (English)
├── README_zh.md                  # Chinese documentation
├── overall.png                   # Ecosystem overview figure
├── overview.png                  # Benchmark overview figure
└── ZhengMing/                    # Code, environment, and evaluation harness
    ├── environment.yml           # Full Conda environment (Python 3.10)
    ├── requirements.txt          # Minimal pip requirements
    ├── LICENSE                   # MIT License
    ├── scripts/
    │   ├── run_evaluation.sh     # Reference evaluation launch script
    │   └── run_interface.sh      # Reference interactive-interface launch script
    └── src/
        ├── eval.py               # Main evaluation entry point
        ├── evaluator.py          # Evaluation loop, caching, metric aggregation
        ├── chatlm.py             # Chat-style LLM wrapper for API models
        ├── interface.py          # Gradio interactive interface
        ├── literature-evaluation/ # Customized lm-eval-harness with ZM_* tasks
        ├── metrics/              # Metric implementations (BARTScore, etc.)
        └── factscore_package/    # FactScore utilities
```

---

## 🤝 Contributing

We welcome contributions from the NLP, digital humanities, and literary studies communities:

- 🐛 **Report issues** — data errors, reproducibility problems, or documentation improvements.
- 📚 **Add tasks or datasets** — expand coverage to new genres, eras, and low-resource literary scenarios.
- 🏆 **Submit your model** — evaluate on ZhengMing and share results for inclusion in the open leaderboard (via the [HuggingFace Space](https://huggingface.co/spaces/hzkkk/ZhengMing) or a GitHub issue).

Please open an issue or pull request, and include the task IDs, model/version, and evaluation configuration used.

---

## 📄 License

- The **ZhengMing codebase** is released under the [MIT License](ZhengMing/LICENSE).
- The **datasets** are released for academic and educational use and retain the licenses and terms of their original sources (MIT, CC BY-SA 4.0, or public domain). Please consult each dataset card on [HuggingFace](https://huggingface.co/isShire) before use.

---

## ⚠️ Disclaimer

ZhengMing and its contents are provided for **academic and educational research purposes only**. The benchmark, datasets, and leaderboard are intended for studying the literary capabilities of language models and must not be used for harmful, misleading, or unlawful purposes. The authors and contributors make no warranties regarding the accuracy or completeness of the data and accept no liability for any consequences arising from its use. Users are responsible for complying with the licenses and terms of the original source corpora. Model rankings reflect performance under a specific zero-shot protocol on the benchmark and should not be interpreted as a comprehensive assessment of model quality.

---

<div align="center">

**⭐ If you find ZhengMing useful, please consider starring the repository!**

[![GitHub stars](https://img.shields.io/github/stars/isShayulajiao/ZhengMing?style=social)](https://github.com/isShayulajiao/ZhengMing/stargazers)
[![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97-Follow%20on%20HuggingFace-FFD21E?style=flat-square)](https://huggingface.co/isShire)

</div>
