<div align="center">

[English](README.md) · **简体中文**

<img src="https://iili.io/2Gn6ZhB.png" alt="ZhengMing logo" width="120" />

# 争鸣 ZhengMing

**面向中文文学的大模型评测生态系统：数据 · 基准 · 竞赛 · 开放榜单**

*A Comprehensive Ecosystem for Benchmarking Large Language Models in Chinese Literature*

[![Datasets](https://img.shields.io/badge/Datasets-19-2563EB?style=flat-square)](#数据集)
[![Tasks](https://img.shields.io/badge/Tasks-7-7C3AED?style=flat-square)](#任务体系)
[![Samples](https://img.shields.io/badge/Samples-34.7K-059669?style=flat-square)](#-概述)
[![LLMs Evaluated](https://img.shields.io/badge/LLMs%20Evaluated-17-D97706?style=flat-square)](#总体结果)

[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](ZhengMing/LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)](#-安装)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.1.2-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](#-安装)
[![GitHub Stars](https://img.shields.io/github/stars/isShayulajiao/ZhengMing?style=flat-square&logo=github&label=Stars)](https://github.com/isShayulajiao/ZhengMing/stargazers)

[![HuggingFace Datasets](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Datasets-FFD21E?style=flat-square)](https://huggingface.co/isShire)
[![Leaderboard](https://img.shields.io/badge/%F0%9F%8F%86%20Leaderboard-Live-FF9D00?style=flat-square)](https://huggingface.co/spaces/hzkkk/ZhengMing)
[![CCL 2025 Eval Workshop](https://img.shields.io/badge/CCL%202025%20Eval%20Workshop-E4572E?style=flat-square)](https://github.com/isShayulajiao/CCL25-Eval-ZhengMing)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#-参与贡献)

[🤗 数据集](https://huggingface.co/isShire) ·
[🏆 开放榜单](https://huggingface.co/spaces/hzkkk/ZhengMing) ·
[⚔️ CCL 2025 Eval Workshop](https://github.com/isShayulajiao/CCL25-Eval-ZhengMing) ·
[🚀 评测](#-评测)

</div>

> [!NOTE]
> **ZhengMing（争鸣）** 是一个面向中文文学的开放式大模型评测生态系统，集**数据、基准、竞赛、开放榜单**于一体：覆盖古代汉语与现代汉语、7 类文学任务、19 个数据集（约 3.47 万条评测样本），对 17 个代表性大模型进行了系统评测，并在 **CCL 2025 Eval Workshop** 上举办了中文文学语言理解评测竞赛。

---

## 📑 目录

- [🔭 概述](#-概述) · [✨ 核心特性](#-核心特性) · [📦 基准](#-基准)
- [🏆 榜单与结果](#-榜单与结果) · [⚔️ CCL 2025 评测竞赛](#-ccl-2025-评测竞赛)
- [🛠️ 安装](#-安装) · [🚀 评测](#-评测) · [🗂️ 仓库结构](#-仓库结构)
- [🤝 参与贡献](#-参与贡献) · [📄 许可证](#-许可证) · [⚠️ 免责声明](#-免责声明)

---

## 🔭 概述

大语言模型在通用自然语言处理任务上进展显著，但其对**中国文学**的理解仍显不足。中国文学富含艺术性、历史、文化与情感；文学语料稀缺，加之古汉语语法、修辞手法、文体风格、隐含评价等语言现象的复杂性，进一步限制了模型的文学专项能力。现有中文基准或偏重现代通用文本，或仅孤立地考察某一类文学任务，任务分类与评价指标不统一，难以进行系统的横向比较。

**ZhengMing（争鸣）** 以四个紧密衔接的组件构建了一个开放、可持续演进的评测生态系统：

| 🧩 组件 | 📌 提供的核心能力 |
| :--- | :--- |
| 📚 **数据集** | **19** 个中文文学数据集、**7** 类文学任务，覆盖古汉语与现代汉语、多种文体，以及句子、段落、篇章级输入；融合重构的公开数据集与领域专家构建并标注的数据。 |
| 📏 **基准** | 统一的零样本评测协议，含 4 种结构化标签范式与任务专属指标（ACC、加权/宏 F1、MCC、EM、Entity-F1、BARTScore、BERTScore F1）。 |
| ⚔️ **竞赛** | 在 **CCL 2025-Eval Workshop** 举办中文文学语言理解评测竞赛：89 支队伍报名，5 支队伍提交有效结果，最高分 **0.65**。 |
| 🏆 **开放榜单** | 持续更新的 [HuggingFace Space 榜单](https://huggingface.co/spaces/hzkkk/ZhengMing)，提供总榜排名、任务级结果、交互式模型对比与文学 AI 应用成熟度分析。 |

<p align="center">
  <img src="overall.png" alt="ZhengMing 生态系统总览" width="92%" />
</p>
<p align="center"><sub><b>图 1.</b> ZhengMing 生态系统：数据、基准、竞赛与开放榜单。</sub></p>

---

## ✨ 核心特性

- 📚 **大规模基准**——19 个数据集、7 类文学任务、约 3.47 万条评测样本。
- 🏛️ **广泛的文学覆盖**——横跨古代汉语与现代汉语文学，涵盖多种文体与文本格式。
- 🧑‍🏫 **专家标注数据**——重构的公开语料，加上领域专家构建的数据集（含珍贵的民国报刊文学批评语料）与专家审校的 Prompt。
- 🤖 **全面的模型评测**——评测 17 个代表性大模型，包括 15 个通用模型与 2 个文学专用模型，覆盖生成、理解、分类与细粒度文学分析。
- 🌐 **开放评测生态**——打通基准、竞赛与开放榜单，支持可复现、可持续更新的评测研究。

---

## 📦 基准

ZhengMing 是一个面向中文文学自然语言处理的多任务基准。与重度依赖大模型生成数据的基准不同，它融合古今汉语语料与专家标注，在降低合成数据偏差的同时保持了较高的构建效率。

<p align="center">
  <img src="overview.png" alt="ZhengMing 基准总览" width="92%" />
</p>
<p align="center"><sub><b>图 2.</b> ZhengMing 总览：7 类任务、19 个数据集，从数据构建到基准评测。</sub></p>

### 任务体系

7 类文学任务依照布鲁姆教育目标分类（Bloom's Taxonomy）的认知层级进行组织：

| 任务 | 英文全称 | 中文名称 | 评测内容 | 包含数据集 | 主要指标 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LitKU** | Literary Knowledge Understanding | 古代文学知识理解 | 对古汉语文本中的文学、历史与文化知识的理解与运用 | ACLUE, CHED | ACC、加权 F1、宏 F1、MCC |
| **LitRC** | Literary Reading Comprehension | 文学阅读理解 | 通过完形填空与阅读理解考察对现代汉语文本的语境与语义理解 | ReadCom, PDRC, NCR | EM；ACC / F1 / MCC（NCR） |
| **LitLC** | Literary Language Comprehension | 文学语言理解 | 细粒度语言与语义分析：状语抽取、命名实体识别、文本分类、词汇语义 | AdvExt, CLNER, TouTiao, CINLID | EM、Entity-F1；ACC / F1 / MCC（TouTiao） |
| **LitSP** | Literary Style Prediction | 文学作品风格预测 | 依据语言风格与语境线索进行作者归属与出处识别 | AuthIDE, PoePred, SSWJCls, PoeGen, TPoePred, AnalectGen | EM；ACC / F1 / MCC（AuthIDE） |
| **LitST** | Literary Style Transfer | 文学风格迁移 | 保持语义的文学转换：古文今译与成语语义还原 | ClaTrans, CIPred | BARTScore、BERTScore F1；EM |
| **LitCT** | Literary Criticism Tendency | 现代文学批评倾向 | 现代文学批评文本中的情感与评价倾向（积极 / 中性 / 消极） | CritSent | ACC、加权 F1、宏 F1、MCC |
| **LitCM** | Literary Criticism Mining | 现代文学批评挖掘 | 从现代文学批评文本中抽取所评论的文学作品或出版物 | CritNext | EM |

### 数据集

19 个数据集均已开源于 HuggingFace 的 [`isShire`](https://huggingface.co/isShire) 组织，点击数据集名称即可跳转至对应页面。

| 任务 | 数据集 | 语域 | 文本粒度 | 测试集规模 | 标签类型 | 评价指标 |
| :---: | :--- | :---: | :---: | ---: | :---: | :--- |
| LitKU | [ACLUE](https://huggingface.co/datasets/isShire/ACLUE) | 古汉语 | 句子 | 2,000 | CLS | ACC、加权 F1、宏 F1、MCC |
| LitKU | [CHED](https://huggingface.co/datasets/isShire/CHED) | 古汉语 | 句子 | 2,000 | CLS | ACC、加权 F1、宏 F1、MCC |
| LitRC | [ReadCom](https://huggingface.co/datasets/isShire/ReadCom) | 现代汉语 | 段落 | 2,000 | REA | EM |
| LitRC | [PDRC](https://huggingface.co/datasets/isShire/PDRC) | 现代汉语 | 段落 | 3,034 | REA | EM |
| LitRC | [NCR](https://huggingface.co/datasets/isShire/NCR) | 现代汉语 | 句子 | 2,596 | CLS | ACC、加权 F1、宏 F1、MCC |
| LitLC | [AdvExt](https://huggingface.co/datasets/isShire/AdvExt) | 现代汉语 | 句子 | 2,000 | REA | EM |
| LitLC | [CLNER](https://huggingface.co/datasets/isShire/CLNER) | 现代汉语 | 句子 | 2,750 | NER | Entity-F1 |
| LitLC | [TouTiao](https://huggingface.co/datasets/isShire/TouTiao) | 现代汉语 | 句子 | 2,000 | CLS | ACC、加权 F1、宏 F1、MCC |
| LitLC | [CINLID](https://huggingface.co/datasets/isShire/CINLID) | 现代汉语 | 句子 | 2,000 | REA | EM |
| LitSP | [AuthIDE](https://huggingface.co/datasets/isShire/AuthIDE) | 现代汉语 | 句子 | 6,064 | CLS | ACC、加权 F1、宏 F1、MCC |
| LitSP | [PoePred](https://huggingface.co/datasets/isShire/PoePred) | 古汉语 | 句子 | 1,723 | REA | EM |
| LitSP | [SSWJCls](https://huggingface.co/datasets/isShire/SSWJCls) | 古汉语 | 句子 | 1,472 | REA | EM |
| LitSP | [PoeGen](https://huggingface.co/datasets/isShire/PoeGen) | 古汉语 | 句子 | 610 | REA | EM |
| LitSP | [TPoePred](https://huggingface.co/datasets/isShire/TPoePred) | 古汉语 | 句子 | 352 | REA | EM |
| LitSP | [AnalectGen](https://huggingface.co/datasets/isShire/AnalectGen) | 古汉语 | 句子 | 1,024 | REA | EM |
| LitST | [ClaTrans](https://huggingface.co/datasets/isShire/ClaTrans) | 古汉语 | 句子 | 2,000 | GEN | BARTScore、BERTScore F1 |
| LitST | [CIPred](https://huggingface.co/datasets/isShire/CIPred) | 现代汉语 | 句子 | 2,000 | REA | EM |
| LitCT | [CritSent](https://huggingface.co/datasets/isShire/Critbias) | 现代汉语 | 篇章 | 141 | CLS | ACC、加权 F1、宏 F1、MCC |
| LitCM | [CritNext](https://huggingface.co/datasets/isShire/CritPred) | 现代汉语 | 篇章 | 829 | REA | EM |

> [!TIP]
> 在 HuggingFace 上，**CritSent** 与 **CritNext** 分别以 [`isShire/Critbias`](https://huggingface.co/datasets/isShire/Critbias) 和 [`isShire/CritPred`](https://huggingface.co/datasets/isShire/CritPred) 发布。各数据集的原始语料沿用其来源许可（MIT、CC BY-SA 4.0 或公有领域），详见对应数据集卡片。

### 评测指标

每个数据集都被组织为结构化 JSON 样本（含 `id`、`query`、`text`、`answer` 及任务专属标签字段），并按以下四种标签范式之一进行评测：

| 范式 | 标签类型 | 典型输出 | 指标 |
| :---: | :--- | :--- | :--- |
| **(a) CLS** | 分类 | 选项或类别标签 | ACC、加权 F1、宏 F1、MCC |
| **(b) REA** | 精确匹配推理 / 预测 | 归一化后的简短字符串或标签 | EM 准确率 |
| **(c) GEN** | 自由生成 | 句子 / 段落 | BARTScore、BERTScore F1 |
| **(d) NER** | 结构化实体抽取 | 实体片段及其类型 | Entity-F1 |

**指标说明**

- **ACC**——全部样本上的准确率。
- **加权 F1 / 宏 F1**——分别按类别加权与按类别等权平均的 F1；宏 F1 能暴露模型在少数类上的短板。
- **MCC**——马修斯相关系数；对类别不平衡稳健，`0` 表示仅相当于随机猜测。
- **EM**——对模型回答与标准答案做标准化处理后计算精确匹配准确率。
- **Entity-F1**——命名实体识别中的片段级 F1。
- **BARTScore**——利用 BART 模型打分的生成质量指标（可能为负值，越高越好）。
- **BERTScore F1**——基于 `bert-base-multilingual-cased` 计算的语义相似度 F1。

除 BARTScore 外，所有指标均落在 `[0, 1]` 区间，且均为越高越好。

### Prompt 构建与质量控制

- 每个数据集由文学与语言学领域专家编写 **20 条候选 Prompt**，融合任务特定提示（TSP）与领域特定提示（DSP）。
- 另由 10 位专家组成独立评审组，从**准确性（AC）**、**自然度（NA）**、**信息量（IN）**三个维度按 4 分制打分，仅保留平均分 **> 2** 的 Prompt。
- 经过五轮迭代，标注一致性稳步提升：Fleiss' **κ** 从 **0.38–0.56** 升至 **0.81–0.91**，Krippendorff's **α** 从 **0.43–0.61** 升至 **0.86–0.97**。
- 对较大规模数据集，每条样本随机配一条保留 Prompt；对较小规模数据集，每条样本配对全部保留 Prompt，以充分覆盖不同提示表述。

**参考评测协议（与论文一致）**：零样本、不引入外部信息，temperature 与 top-p 均设为 `1.0`，问答类数据集最大生成长度 300 tokens、其余数据集 1,024 tokens；闭源模型通过 API 访问，开源模型在单张 A100 80GB GPU 上运行；每题重复 5 次取平均。

---

## 🏆 榜单与结果

持续更新的 **[ZhengMing 开放榜单](https://huggingface.co/spaces/hzkkk/ZhengMing)** 提供：

- 🥇 **整体评测排名**——统一协议下的总榜与任务级得分；
- 🔍 **交互式评测**——跨文学任务并排对比不同模型的输出；
- 🧭 **文学 AI 应用成熟度**——将基准成绩与文学服务、文学创作、学术研究、教育等实际场景相衔接。

### 总体结果

下表为论文中 17 个代表性大模型在零样本设置下的总平均分（ALL.Avg），越高越好；**加粗**为该类别中的最佳成绩。

| 排名 | 模型 | 类别 | 规模 | 总平均分 |
| :---: | :--- | :--- | :---: | ---: |
| 1 | **Grok-3** | 专有模型（API） | — | 0.599 |
| 2 | GPT-4o | 专有模型（API） | — | 0.549 |
| 3 | GPT-3.5 | 专有模型（API） | — | 0.408 |
| 4 | InternLM2-7B | 开源模型 | 7B | 0.310 |
| 5 | Qwen2-7B | 开源模型 | 7B | 0.236 |
| 6 | Qwen1.5-7B | 开源模型 | 7B | 0.217 |
| 7 | Xunzi-7B | 文学专用模型 | 7B | 0.197 |
| 8 | Qwen2.5-7B | 开源模型 | 7B | 0.173 |
| 9 | Firefly-7B | 文学专用模型 | 7B | 0.159 |
| 10 | Qwen-7B | 开源模型 | 7B | 0.141 |
| 10 | Yi-6B | 开源模型 | 6B | 0.141 |
| 12 | Baichuan2-7B | 开源模型 | 7B | 0.127 |
| 13 | Llama3-8B | 开源模型 | 8B | 0.125 |
| 14 | Llama2-7B | 开源模型 | 7B | 0.115 |
| 15 | DeepSeekLLM-7B | 开源模型 | 7B | 0.108 |
| 15 | Bloomz-7B | 开源模型 | 7B | 0.108 |
| 17 | Baichuan-7B | 开源模型 | 7B | 0.105 |

<sub>Xunzi-7B 与 Firefly-7B 分别基于 Qwen2-7B 与 Baichuan-7B 进行文学领域微调；同分模型并列排名。</sub>

### 主要发现

- ⚖️ **文学能力“强而不均”。** 不同模型与任务之间差距显著：零样本设置下最强的 Grok-3 仅得 **0.599**，7B 开源模型中表现最好的 InternLM2-7B 为 **0.310**。
- 🎯 **文学水平高度依赖任务类型。** 模型在生成与语境理解类任务上表现相对较好，但在需要深层语义整合与细粒度语言分析的任务上明显吃力——关系推理类（REA）任务的模型差距最大（0.028–0.551），命名实体识别（NER）对多数模型而言依然困难。
- 🏛️ **古今语域带来系统性差异。** 能力更强的模型往往在现代文学上优势更大，而较小模型在古汉语文学上相对更具竞争力，呈现随模型规模变化的语域差距。
- 📈 **规模扩展与对齐带来的收益因模型而异。** 增大参数规模、SFT/RLHF 对齐总体上有效，但收益并非单调，且在不同模型家族间差异明显。值得注意的是，文学专用微调并不总能超过通用模型（如 Xunzi-7B 0.197 低于 Qwen1.5-7B 0.217；Firefly-7B 0.159 低于 InternLM2-7B 0.310），说明它更多是在重新分配能力，而非全面提升。

---

## ⚔️ CCL 2025 评测竞赛

在 **CCL 2025-Eval Workshop**（第二十四届中国计算语言学大会，济南）上，ZhengMing 承办了**中文文学语言理解评测**竞赛。竞赛吸引 **2,000 余名参与者**、**89 支队伍**报名（来自高校与产业界），最终 **5 支队伍**提交有效结果。竞赛以 GPT-3.5-Turbo 为基线，参赛模型参数量限制在 7B 以内。

| 排名 | 队伍 | 单位 | 成绩 | 方案要点 |
| :---: | :--- | :--- | :---: | :--- |
| 🥇 1 | 麦麦 | 华东师范大学 | **0.65** | 两阶段方案：古汉语领域语料继续预训练（CPT）+ 监督微调（SFT） |
| 🥈 2 | V | 云南大学 | **0.60** | 基于 InternLM2-7B 的 LoRA 微调，结合 Prompt 优化、单样本示例与分步推理 |
| 🥉 3 | 黑咖啡品味UDK | 北京师范大学 | **0.54** | 少样本提示 + Qwen2.5-7B-Instruct 的 LoRA 微调 |
| 4 | cs1 | 北京理工大学 | 0.50 | 无监督数据 + 双指令训练，结合 LoRA 与 Adapter 稀疏微调 |
| 5 | 河豚帝国 | 上海电力大学 | −0.20 | 在七类文学任务上对 Qwen2-7B 进行零样本评测 |

参赛方案覆盖了继续预训练、SFT、LoRA/Adapter 参数高效微调、提示学习、少样本学习、分步推理与零样本评测等多种技术路线，冠军方案的成绩超过了 GPT-3.5 基线。

**竞赛资源：**[CCL25-Eval-ZhengMing 竞赛仓库](https://github.com/isShayulajiao/CCL25-Eval-ZhengMing) · [天池竞赛页面](https://tianchi.aliyun.com/competition/entrance/532327) · [CCL 2025-Eval 任务列表](https://cips-cl.org/static/CCL2025/cclEval/taskEvaluation) · [CCL 2025-Eval 综述（ACL Anthology）](https://aclanthology.org/2025.ccl-2.34/)

---

## 🛠️ 安装

**环境要求：** Linux 系统、支持 CUDA 的 NVIDIA GPU，以及 [Conda](https://docs.conda.io/)。参考环境定义在 `environment.yml` 中（Python 3.10、PyTorch 2.1.2、Transformers 4.39.3、vLLM 0.4.0）。论文实验在单张 A100 80GB GPU 上完成，显存较小的 GPU 可能需要调整 `dtype` 或采用量化方案。

```bash
# 1. 克隆仓库
git clone https://github.com/isShayulajiao/ZhengMing.git
cd ZhengMing/ZhengMing          # 进入包含 src/、scripts/、environment.yml 的内层目录

# 2. 创建并激活 Conda 环境
conda env create -f environment.yml
conda activate zhengming_environment

# 3. 安装文学评测框架（基于 lm-eval-harness 定制）
cd src/literature-evaluation
pip install -e ".[multilingual]"
cd ../..
```

**下载 BART 权重（BARTScore 必需）：** 下载 [bart_score.pth](https://drive.google.com/u/0/uc?id=1_7JfF7KOInb7ZrxKHIigTMR4ChVET01m&export=download)，放置到：

```text
src/metrics/BARTScore/bart_score.pth
```

> [!TIP]
> 中国大陆用户可通过镜像加速 HuggingFace 下载：
> ```bash
> export HF_ENDPOINT=https://hf-mirror.com
> ```

---

## 🚀 评测

> 以下命令均假设当前工作目录为**内层 `ZhengMing/` 目录**（即包含 `src/` 与 `scripts/` 的目录，`<repo>/ZhengMing`）。

### 评测 HuggingFace 模型

```bash
python src/eval.py \
    --model hf-causal-vllm \
    --tasks ZM_critsent \
    --model_args use_accelerate=True,pretrained=baichuan-inc/Baichuan2-7B-Base,tokenizer=baichuan-inc/Baichuan2-7B-Base,max_gen_toks=1024,use_fast=False,dtype=float16,trust_remote_code=True
```

### 评测本地模型

若模型保存在本地，将 `pretrained` 与 `tokenizer` 同时指向本地模型目录即可：

```bash
python src/eval.py \
    --model hf-causal-vllm \
    --tasks ZM_aclue \
    --model_args use_accelerate=True,pretrained=/path/to/your/model,tokenizer=/path/to/your/model,max_gen_toks=1024,dtype=float16,trust_remote_code=True
```

### 评测 API 模型

```bash
export OPENAI_API_SECRET_KEY=YOUR_KEY_HERE

python src/eval.py \
    --model gpt-3.5-turbo \
    --tasks ZM_aclue,ZM_authide,ZM_critpred
```

### 支持的模型与常用参数

任务标识统一使用 `ZM_` 前缀——例如 `ZM_aclue`、`ZM_authide`、`ZM_critsent`、`ZM_critpred`——多任务可用逗号分隔。常见模型后端如下：

| 模型 | 后端（`--model`） | 模型 | 后端（`--model`） | 模型 | 后端（`--model`） |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Grok-3 / GPT-3.5 / GPT-4o | API | Llama2 | `llama` | Llama3 | `vllm` |
| BLOOM | `vllm` | Qwen / Qwen1.5 / Qwen2 / Qwen2.5 | `vllm` | DeepSeek | `vllm` |
| Baichuan / Baichuan2 | `llama` | InternLM2 | `llama` | Yi | `vllm` |
| Xunzi | `vllm` | Firefly | `llama` | — | — |

| 参数 | 说明 |
| :--- | :--- |
| `--model` | 上表所示模型后端（`hf-causal-vllm` 通常支持大多数开源权重模型）。 |
| `--model_args` | 传给后端的逗号分隔 `key=value` 参数（`pretrained`、`tokenizer`、`dtype`、`max_gen_toks`、`trust_remote_code` 等）。 |
| `--tasks` | 一个或多个任务 ID，逗号分隔。 |
| `--batch_size` | 评测批大小，例如 `--batch_size 5`。 |
| `--num_fewshot` | 少样本示例数量，默认为 `0`（零样本）。 |
| `--limit` | 仅评测部分样本——仅供调试使用。 |
| `--write_out` | 导出每条样本的 Prompt、预测结果与标准答案。 |
| `--output_path` | 将 JSON 结果写入文件，例如 `--output_path results/baichuan2.json`。 |
| `--no_cache` | 关闭响应缓存。 |

评测脚本会打印 Markdown 格式的结果表；指定 `--output_path` 时还会保存完整 JSON 报告。参考启动配置见 [`scripts/run_evaluation.sh`](ZhengMing/scripts/run_evaluation.sh)。

> [!NOTE]
> 若在 Conda 环境之外运行遇到 `lm_eval`、`tasks` 或 `metrics` 导入错误，请将源码目录加入 `PYTHONPATH`（与 `scripts/run_evaluation.sh` 一致）：
> ```bash
> export PYTHONPATH="$PWD/src:$PWD/src/literature-evaluation:$PWD/src/metrics/BARTScore:$PYTHONPATH"
> ```

---

## 🗂️ 仓库结构

```text
ZhengMing/
├── README.md                     # 英文说明文档
├── README_zh.md                  # 中文说明文档（本文件）
├── overall.png                   # 生态系统总览图
├── overview.png                  # 基准总览图
└── ZhengMing/                    # 代码、环境与评测框架
    ├── environment.yml           # 完整 Conda 环境（Python 3.10）
    ├── requirements.txt          # 精简 pip 依赖
    ├── LICENSE                   # MIT 许可证
    ├── scripts/
    │   ├── run_evaluation.sh     # 评测启动参考脚本
    │   └── run_interface.sh      # 交互界面启动参考脚本
    └── src/
        ├── eval.py               # 评测主入口
        ├── evaluator.py          # 评测循环、缓存与指标汇总
        ├── chatlm.py             # 面向 API 模型的对话封装
        ├── interface.py          # Gradio 交互界面
        ├── literature-evaluation/ # 定制的 lm-eval-harness 与 ZM_* 任务
        ├── metrics/              # 指标实现（BARTScore 等）
        └── factscore_package/    # FactScore 相关工具
```

---

## 🤝 参与贡献

欢迎自然语言处理、数字人文与文学研究领域的同仁参与共建：

- 🐛 **反馈问题**——数据错误、复现困难或文档改进建议；
- 📚 **新增任务或数据集**——拓展新的文体、时代与低资源文学场景；
- 🏆 **提交模型结果**——在 ZhengMing 上完成评测并分享结果，以收录至开放榜单（通过 [HuggingFace Space](https://huggingface.co/spaces/hzkkk/ZhengMing) 或 GitHub Issue）。

提交 Issue 或 Pull Request 时，请注明所用任务 ID、模型及其版本，以及评测配置。

---

## 📄 许可证

- **ZhengMing 代码库**基于 [MIT 许可证](ZhengMing/LICENSE)发布。
- **各数据集**仅限学术与教育用途，并沿用其原始来源的许可与条款（MIT、CC BY-SA 4.0 或公有领域）。使用前请查阅 [HuggingFace](https://huggingface.co/isShire) 上对应的数据集卡片。

---

## ⚠️ 免责声明

ZhengMing 及其内容**仅用于学术与教育研究**。基准、数据集与榜单旨在研究大语言模型的文学能力，不得用于有害、误导或违法的用途。作者与贡献者不对数据的准确性或完整性作任何保证，亦不对使用本资源所产生的任何后果承担责任。使用者应自行遵守原始语料的许可与使用条款。模型排名仅反映特定零样本协议下在基准上的表现，不应被视为对模型综合能力的全面评价。

---

<div align="center">

**⭐ 如果 ZhengMing 对你有帮助，欢迎为仓库点亮 Star！**

[![GitHub stars](https://img.shields.io/github/stars/isShayulajiao/ZhengMing?style=social)](https://github.com/isShayulajiao/ZhengMing/stargazers)
[![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97-Follow%20on%20HuggingFace-FFD21E?style=flat-square)](https://huggingface.co/isShire)

</div>
