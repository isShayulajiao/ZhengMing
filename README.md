# <p align="center"> ZhengMing (争鸣）: A Comprehensive Ecosystem for Benchmarking Large Language Models in Chinese Literature</p>
<div align="center">
<img src='https://iili.io/2Gn6ZhB.png' alt='ZhengMing Logo' height='150px'>
</div>


---

![](https://img.shields.io/badge/ZhengMing-v0.2-gold)
![](https://black.readthedocs.io/en/stable/_static/license.svg)

### Disclaimer

This database and its contents are for **academic and educational purposes** only. The authors and contributors are not responsible for any errors, omissions, or consequences arising from the use of the information on this website. Users should exercise their own judgment and consult professionals before making any financial, legal, or investment decisions. The use of the software and information contained in this database is entirely at the user's own risk.

**By using or accessing the information in this resource, you agree to indemnify, defend, and hold harmless the authors, contributors, and any affiliated organizations or individuals from any and all claims or damages.**


**Dataset** (For more details, see the ZhengMing section):

| Dataset | Link | Dataset | Link |
|---|---|---|---|
| ZhengMing-ACLUE | [HuggingFace](https://huggingface.co/datasets/isShire/ACLUE) | ZhengMing-PoePred | [HuggingFace](https://huggingface.co/datasets/isShire/PoePred) |
| ZhengMing-CHED | [HuggingFace](https://huggingface.co/datasets/isShire/CHED) | ZhengMing-SSWJCls | [HuggingFace](https://huggingface.co/datasets/isShire/SSWJCls) |
| ZhengMing-ReadCom| [HuggingFace](https://huggingface.co/datasets/isShire/ReadCom) |ZhengMing-PoeGen | [HuggingFace](https://huggingface.co/datasets/isShire/PoeGen) |
| ZhengMing-PDRC | [HuggingFace](https://huggingface.co/datasets/isShire/PDRC) | ZhengMing-TPoePred | [HuggingFace](https://huggingface.co/datasets/isShire/TPoePred) |
| ZhengMing-NCR | [HuggingFace](https://huggingface.co/datasets/isShire/NCR) | ZhengMing-AnalectGen | [HuggingFace](https://huggingface.co/datasets/isShire/AnalectGen) |
| ZhengMing-AdvExt| [HuggingFace](https://huggingface.co/datasets/isShire/AdvExt) | ZhengMing-ClaTrans | [HuggingFace](https://huggingface.co/datasets/isShire/ClaTrans) |
| ZhengMing-CLNER | [HuggingFace](https://huggingface.co/datasets/isShire/CLNER) | ZhengMing-CIPred | [HuggingFace](https://huggingface.co/datasets/isShire/CIPred) |
| ZhengMing-TouTiao| [HuggingFace](https://huggingface.co/datasets/isShire/TouTiao) | ZhengMing-critpred | [HuggingFace](https://huggingface.co/datasets/isShire/CritPred) |
| ZhengMing-CINLID | [HuggingFace](https://huggingface.co/datasets/isShire/CINLID) | ZhengMing-critbias | [HuggingFace](https://huggingface.co/datasets/isShire/Critbias) |
| ZhengMing-AuthIDE | [HuggingFace](https://huggingface.co/datasets/isShire/AuthIDE) | | |

### Introduction

**ZhengMing (争鸣) is an open-source evaluation ecosystem for assessing and advancing LLMs in Chinese literature, integrating dataset, benchmark, competition, and an open leaderboard.**

<div align="center">
  <img src="https://github.com/isShayulajiao/ZhengMing/blob/main/overall.png" 
       alt="ZhengMing overall" 
       width="100%">
</div>

#### Key Features

- **Large-Scale Benchmark**: 19 datasets covering 7 specialized Chinese literary tasks with 34.7K samples.
- **Broad Literary Coverage**: Covers classical and modern Chinese literature across diverse genres and text formats.
- **Expert-Annotated Data**: Combines reconstructed public datasets with domain-expert-built datasets and expert-annotated prompts.
- **Comprehensive Evaluation**: Evaluates 17 representative LLMs across generation, comprehension, classification, and literary analysis tasks.
- **Open Evaluation Ecosystem**: Integrates benchmark, competition, and an open leaderboard for reproducible and continuously updated evaluation.

#### Benchmark
ZhengMing is a diverse, multi-task benchmark for Chinese literary natural language processing (NLP), designed to evaluate the capabilities of large language models (LLMs) across a wide range of real-world literary tasks. It integrates open-source resources with expert-annotated data, striking a balance among task diversity, genre coverage, and scalability, and comprises 6 literary tasks and 19 literary datasets. Unlike other benchmarks that rely entirely on LLM-generated data, ZhengMing combines ancient and modern Chinese corpora, reducing synthetic data bias while maintaining high cost efficiency.

<div align="center">
  <img src="https://github.com/isShayulajiao/ZhengMing/blob/main/overview.png" 
       alt="ZhengMing overall" 
       width="100%">
</div>

---

## ZhengMing (争鸣）：An LLM Benchmark Ecosystem for Chinese Literature 

In this section, we provide a detailed introduction to the ZhengMing benchmark.

| Task Type | Dataset | Data Type | Instruction | Length Type | License | Source |
|:---:|---|:---:|:--:|:---:|---|:---:|
| LitKU | ACLUE | Classical | 49,660 | Sentence | MIT License | [1] |
| LitKU | CHED | Classical | 119,780 | Sentence | Public | [2] |
| LitRC | ReadCom | Modern | 29,013 | Paragraph | CC BY-SA 4.0 | [3] |
| LitRC | PDRC | Modern | 876,744 | Paragraph | CC BY-SA 4.0 | [3] |
| LitRC | NCR | Modern | 20,349 | Sentence | CC BY-SA 4.0 | [4] |
| LitLC | AdvExt | Modern | 16,819 | Sentence | Public | [5] |
| LitLC | CLNER | Modern | 27,864 | Sentence | Public | [6] |
| LitLC | TouTiao | Modern | 382,688 | Sentence | Public | [7] |
| LitLC | CINLID | Modern | 106,832 | Sentence | Public | [8] |
| LitSP | AuthIDE | Modern | 30,324 | Sentence | Public | [9] |
| LitSP | PoePred | Classical | 8,613 | Sentence | Public | [10] |
| LitSP | SSWJCls | Classical | 7,360 | Sentence | Public | [10] |
| LitSP | PoeGen | Classical | 3,050 | Sentence | Public | [10] |
| LitSP | TPoePred | Classical | 1,760 | Sentence | Public | [10] |
| LitSP | AnalectGen | Classical | 5,120 | Sentence | Public | [10] |
| LitST | ClaTrans | Classical | 972,467 | Sentence | MIT License | [11] |
| LitST | CIPred | Modern | 23,148 | Sentence | Public | [12] |
| LitCT | CritSent | Modern | 141 | Passage | MIT License | [13] |
| LitCM | CritNext | Modern | 829 | Passage | MIT License | [13] |


1. Zhang, Y., & Li, H. (2023). Can large language model comprehend ancient chinese? a preliminary test on aclue. arXiv preprint arXiv:2310.09550.
2. 25. https://github.com/NLPInBLCU/CHED2024
3. Cui, Y., Liu, T., Chen, Z., Wang, S., & Hu, G. (2016). Consensus attention-based neural networks for Chinese reading comprehension. arXiv preprint arXiv:1607.02250.
4. Xu, S., Liu, Y., Yi, X., Zhou, S., Li, H., & Wu, Y. (2021). Native Chinese reader: a dataset towards native-level Chinese machine reading comprehension. arXiv preprint arXiv:2112.06494.
5. Lee, J. S., Zhan, F., Xie, W., Han, X., Chow, C. Y., & Lam, K. Y. (2023, May). Standard and Non-standard Adverbial Markers: A Diachronic Analysis in Modern Chinese Literature. In Proceedings of the 7th Joint SIGHUM Workshop on Computational Linguistics for Cultural Heritage, Social Sciences, Humanities and Literature (pp. 1-9).
6. Xu, J., Wen, J., Sun, X., & Su, Q. A discourse-level named entity recognition and relation extraction dataset for chinese literature text. arXiv 2017. arXiv preprint arXiv:1711.07010.
7. https://github.com/aceimnorstuvwxz/toutiao-text-classfication-dataset
8. Jing L., Yumei J., & Yujie X, Text classification model based on graph attention networks and adver-sarial training, Applied Sciences, 2024, 14(11):4906, DOI:10.3390/app14114906.
9. https://gitee.com/zhang-chen-peng/Chinese-Authorship-Identification-Dataset
10. https://github.com/chinese-poetry/chinese-poetry
11. https://github.com/NiuTrans/Classical-Modern,Jun. 2025
12. https://github.com/crownpku/Small-Chinese-Corpus
13. Chen, Siguang (2021). Chronicle of Modern Chinese Novels (1922–1949), Wuhan Publishing House.
---

## Evaluation criteria

**The evaluation indicators used for each task are shown in the table below:**

![Metrics](https://img.shields.io/badge/Metrics-ZhengMing-blue.svg "ZhengMing Metrics")


| Task | Data | Test | Metrics |
|:---:|:---:|:---:|:---:|
| Ancient Literature Knowledge Understanding (LitKU) | ACLUE | 2,000 | ACC, Weighted F1, Macro F1, MCC |
| Ancient Literature Knowledge Understanding (LitKU) | CHED | 2,000 | ACC, Weighted F1, Macro F1, MCC |
| Literary Reading Comprehension (LitRC) | ReadCom | 2,000 | EM Accuracy |
|Literary Reading Comprehension (LitRC)   | PDRC | 3,034 | EM Accuracy |
| Literary Reading Comprehension (LitRC)  | NCR | 2,596 | ACC, Weighted F1, Macro F1, MCC |
| Literary Language Understanding (LitLC) | AdvExt | 2,000 | EM Accuracy |
| Literary Language Understanding (LitLC)  | CLNER | 2,750 | Entity F1 |
| Literary Language Understanding (LitLC)  | TouTiao | 2,000 | ACC, Weighted F1, Macro F1, MCC |
| Literary Language Understanding (LitLC)  | CINLID | 2,000 | EM Accuracy |
| Literary Work Style Prediction (LitSP) | AuthIDE | 6,064 | ACC, Weighted F1, Macro F1, MCC |
|  Literary Work Style Prediction (LitSP)| PoePred | 1,723 | EM Accuracy |
|  Literary Work Style Prediction (LitSP)| SSWJCls | 1,472 | EM Accuracy |
| Literary Work Style Prediction (LitSP) | PoeGen | 610 | EM Accuracy |
| Literary Work Style Prediction (LitSP) | TPoePred | 352 | EM Accuracy |
|  Literary Work Style Prediction (LitSP)| AnalectGen | 1,024 | EM Accuracy |
| Literary Style Transfer (LitST) | ClaTrans | 2,000 | BARTScore, BERTScore F1 |
| Literary Style Transfer (LitST) | CIPred | 2,000 | EM Accuracy |
| Modern Literary Criticism Tendency (LitCT) | CritSent | 141 | ACC, Weighted F1, Macro F1, MCC |
| Modern Literary Criticism Mining (LitCM) | CritNext | 829 | EM Accuracy |


---


## Evaluation

#### Locally install
```bash
git clone https://github.com/isShayulajiao/ZhengMing.git
cd ZhengMing
conda env create -f environment.yml
conda env activate zhengming_environment
cd src/literature-evaluation
pip install -e .[multilingual]
```


#### Automated Task Assessment

Before evaluation, please download the [BART](https://drive.google.com/u/0/uc?id=1_7JfF7KOInb7ZrxKHIigTMR4ChVET01m&export=download) to 'src/metrics/BARTScore/bart_score.pth'.

For automated evaluation, please follow the operation tips below:

* Import the model from HuggingFace (it is recommended to use the mirror site in China: https://hf-mirror.com/)
To evaluate a model hosted on the HuggingFace Hub (e.g., Baichuan2-7B-Base), use the following command:

```bash
python src/eval.py \
    --model hf-causal-vllm \
    --tasks ZM_critsent \
    --model_args use_accelerate=True,pretrained=baichuan-inc/Baichuan2-7B-Base,tokenizer=baichuan-inc/Baichuan2-7B-Base,max_gen_toks=1024,use_fast=False,dtype=float16,trust_remote_code=True 
```

* If your model is stored locally, the `` pretrained `` and `` tokenizer `` should point to the local path where the model is stored.


Commonly used model parameters for `` models `` are shown in the table below (usually, hf-causal-vllm supports most of these):

| Model|Parameter | Model |Parameter | Model|Parameter |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Grok-3/GPT-3.5/GPT-4o | API | Llama2 | llama | Llama3 | vllm |
| BLOOM | vllm | Qwen | vllm | Qwen1.5 | vllm |
| Qwen2 | vllm | Qwen2.5 | vllm | DeepSeek | vllm |
| Baichuan | llama | Baichuan2 |llama | InternLM2 | llama |
| Yi | vllm | Xunzi | vllm | Firefly | llama |


2. API

```bash
export OPENAI_API_SECRET_KEY=YOUR_KEY_HERE
python eval.py \
    --model gpt-3.5-turbo \
    --tasks ZM_aclue,ZM_authide,ZM_critpred
```

---


## License

ZhengMing is licensed under the [MIT] License. For more details, please refer to the [MIT](LICENSE) file.









