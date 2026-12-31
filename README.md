<p align="center">
    <img src="imgs/MAGA.png" width="50%"> <br>
</p>
<p align="center">
<a href="https://github.com/anyangsong/MAGA/blob/main/LICENSE">
<img src="https://img.shields.io/badge/License-MIT-blue"/></a>
<a href="https://www.arxiv.org/abs/2601.04633">
<img src="https://img.shields.io/badge/paper-arXiv-b31b1b"></a>
<a href="https://huggingface.co/datasets/anyangsong/MAGA">
<img src="https://img.shields.io/badge/Datasets-MAGA-orange"></a>
<a href="https://huggingface.co/anyangsong/MGT-Detector-RB-MAGA">
<img src="https://img.shields.io/badge/Detector-R--B MAGA-green"></a>
</p>

**This is the official repository for "[MAGA-Bench: Machine-Augment-Generated Text via Alignment Detection Benchmark](https://www.arxiv.org/abs/2601.04633)".** 

## Introduction

Diversifying training data across domains and generators alone may be insufficient to improve the generalization of Machine-Generated Text (MGT) detectors. Prior work links cross-prompt generalization to human-like alignment, the distributional similarity between MGT and Human-Written Text (HWT). We propose alignment-based generation augmentation as a new fundamental dimension of dataset construction. MAGA-Bench compares four methods across 20 domains, 12 generators, and two languages, holding human texts and title-to-generator assignments fixed. These methods span prompt construction, inference-time refinement, and adversarial reinforcement learning. For the latter, we propose Cross-Mutual Reward (CMR), where generator groups receive rewards from each other's detectors. In our English experiments, augmentation increases the distributional similarity between MGTs and HWTs. It lowers AUC for all 12 detectors by 8.13 percentage points on average. Fine-tuning RoBERTa on augmented rather than unaugmented data improves AUC on all four external datasets by 4.60 percentage points on average.

<p align="center">
    <img src="imgs/MAGA_introduction.png" width="50%"> <br>
</p>

## MAGA Dataset

The MAGA dataset contains **936k text instances** (792k machine-generated and 144k human-written) across 12 generators, 20 domains (10 English and 10 Chinese), four alignment methods, and multiple decoding strategies.

| Category                | Values                                                       |
| ----------------------- | ------------------------------------------------------------ |
| **Generators**          | GPT-4o-mini, Gemini-2.0-flash, DeepSeek-V3, Qwen3-plus, Mistral-Medium, Hunyuan-TurboS, Llama-3.1-8B-Instruct, gemma-3-12b-it, DeepSeek-R1-0528-Qwen3-8B, Qwen3-8B, Ministral-8B-Instruct-2410, Hunyuan-7B-Instruct |
| **Domains**             | **English:** Reddit, S2ORC, Wikipedia, wikiHow, Trustpilot Reviews, Amazon Reviews, Yahoo Answers, Natural Questions, CC News, NPR News;<br />**Chinese:** Baidu Tieba, Weibo Review, Rednote Review, CSL, Baidu Baike, Dianping, Douban Review, Baidu Zhidao, Zhihu, CLTS |
| **Alignment Methods**   | Role-playing, BPO, Self-Refine, GDARL-CDMMR (the MAGA split combines all four methods) |
| **Decoding Strategies** | We use officially recommended decoding parameters where available and vLLM defaults otherwise, keeping them fixed across splits. See Appendix E for details. |

### Comparison

<p align="center">
    <img src="imgs/comparison.png" width="100%"> <br>
</p>

Download our dataset from the Hugging Face Hub:

```bash
# English Version
huggingface-cli download --repo-type dataset anyangsong/MAGA --local-dir /path/to/MAGA
```

```bash
# Chinese Version
huggingface-cli download --repo-type dataset anyangsong/MAGA-cn --local-dir /path/to/MAGA-cn
```

Both repositories organize the files by training and validation subsplit, with single-method variants under `extra/`:

```text
MAGA/
├── train/
│   ├── MGB_train.jsonl
│   └── MAGA_train.jsonl
├── val/
│   ├── MGB_val.jsonl
│   └── MAGA_val.jsonl
└── extra/
    ├── train/
    │   ├── MAGA_extra_train_BPO.jsonl
    │   ├── MAGA_extra_train_GDARL_CDMMR.jsonl
    │   ├── MAGA_extra_train_role_playing.jsonl
    │   └── MAGA_extra_train_self_refine.jsonl
    └── val/
        ├── MAGA_extra_val_BPO.jsonl
        ├── MAGA_extra_val_GDARL_CDMMR.jsonl
        ├── MAGA_extra_val_role_playing.jsonl
        └── MAGA_extra_val_self_refine.jsonl
MAGA-cn/
├── train/
│   ├── MGB-cn_train.jsonl
│   └── MAGA-cn_train.jsonl
├── val/
│   ├── MGB-cn_val.jsonl
│   └── MAGA-cn_val.jsonl
└── extra/
    ├── train/
    │   ├── MAGA-cn_extra_train_BPO.jsonl
    │   ├── MAGA-cn_extra_train_GDARL_CDMMR.jsonl
    │   ├── MAGA-cn_extra_train_role_playing.jsonl
    │   └── MAGA-cn_extra_train_self_refine.jsonl
    └── val/
        ├── MAGA-cn_extra_val_BPO.jsonl
        ├── MAGA-cn_extra_val_GDARL_CDMMR.jsonl
        ├── MAGA-cn_extra_val_role_playing.jsonl
        └── MAGA-cn_extra_val_self_refine.jsonl
```

The MAGA dataset has two language subsets, **MAGA** (English) and **MAGA-cn** (Chinese). Each has six splits. In English, **MGB** is the unaugmented baseline, **MAGA** combines the four methods, and each of the four **MAGA-extra** splits isolates one method. The Chinese subset follows the same structure.

Within each language, all six splits share the same 72k human texts and title-to-generator assignments. Each split contains 72k human–machine pairs. Only open-source generators undergo reinforcement learning, so the GDARL-CDMMR-only split reuses the 36k commercial-model outputs from the baseline. The totals below count shared human texts and reused outputs only once.

Each split is released in two subsplits, `train` (60k pairs) and `val` (12k pairs). A human text and its corresponding outputs stay in the same subsplit across all six settings. We use the full splits for the main experiments.

<p align="center">
    <img src="imgs/statistics.png" width="100%"> <br>
</p>

Each JSONL record contains the following fields:
- `id`: A uuid4 that uniquely identifies the content of the text
- `title`: The title of the article used in the prompt
- `text`: The content of the text (HWT&MGT)
- `domain`: The genre from where the prompt/text was taken (e.g. Reddit)
- `human_source_id`: uuid4 of the human-written source text
- `prompt_id`: A uuid4 that uniquely identifies the prompt used (system prompt + user prompt, but excluding the prompt used during self-refine)
- `system_prompt`: The system prompt used for generation
- `user_prompt`: The user prompt used for generation
- `model`: The Large Language Model that generated the text
- `temperature`, `top_p`, `top_k`, `repetition_penalty`: Decoding parameters for generation

## Model

The fine-tuned detector models are available through Hugging Face. Load the models using Hugging Face [transformers](https://github.com/huggingface/transformers) library:

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification

# - Choices: ["anyangsong/MGT-Detector-RB-MGB", "anyangsong/MGT-Detector-RB-MAGA", "anyangsong/MGT-Detector-RB-MGB-cn", "anyangsong/MGT-Detector-RB-MAGA-cn"]
tokenizer = AutoTokenizer.from_pretrained("anyangsong/MGT-Detector-RB-MAGA")
model = AutoModelForSequenceClassification.from_pretrained("anyangsong/MGT-Detector-RB-MAGA")
```

The labels used during our training are defined as follows: HWT is assigned a label value of 0, while MGT is assigned a label value of 1, with a default threshold of 0.5.

## Installation

1. Clone the repository and enter the folder.
   ```bash
   git clone https://github.com/anyangsong/MAGA.git
   cd MAGA
   ```

2. Create a Python environment and install the runtime dependencies.
   
   Conda:
   
   ```bash
   conda create -n maga_env python=3.12.9
   conda activate maga_env
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
   
   venv:
   
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
   
3. Add the repository to your `PYTHONPATH` so the CLI modules resolve when executed from the project root.
   ```bash
   export PYTHONPATH="$(pwd):$PYTHONPATH"
   ```

### Detect & Evaluate

To apply a detector to the dataset through our CLI run `detect.py` and `evaluate.py`. The options are listed below. See detectors/detector.py for a list of valid detector names.

```bash
python detect.py \
  -m, --model           The name of the detector model you wish to run \
  -d, --data_path       The path to the dataset JSONL file \
  -o, --output_path     The path to write the result JSONL file \
  -p, --model_paths     The paths to model's parameters\
  -bs, --batch_size     The batch_size for batch inference, defaults to None
```

```bash
python evaluate.py \
  -r, --results_path     The path to the detection result jsonl to evaluate \
  -d, --data_path        The path to the dataset JSONL file \
  -o, --output_path      The path to write the result JSONL file \
  -t, --threshold        Predicted as machine text when score >= threshold if machine-like score, else < threshold, defaults to 0.5 \
  -fpr --target_fpr      The target FPRs to evaluate at, defaults to [0.05, 0.03, 0.01] \
  --human-like-score     The default is the machine-like score: the higher the score, the more machine-like it is. Enabling this option switches to the human score. \
  --on-domain            Enable this to display additional results for each domain.
```

Example (Assuming you are using Binoculars, you have downloaded the two models used by Binoculars to /path/to/tiiuae/falcon-7b and /path/to/tiiuae/falcon-7b-instruct respectively):

```bash
python detect.py \
  -m binoculars \
  -d train.jsonl \
  -o predictions.jsonl \
  -p /path/to/tiiuae/falcon-7b /path/to/tiiuae/falcon-7b-instruct
```

Evaluate the detector performance:

```bash
python evaluate.py \
  -r predictions.jsonl \
  -d train.jsonl \
  -o results.jsonl \
  -t 0.9015310749276843 \
  --human-like-score
```

The output of `evaluate.py` is a JSONL file that contains the detector’s ACC, F1, TNR and TPR values at the target false positive rate, along with the corresponding detection thresholds and AUC value.

The dataset not only supports inputting our MAGA dataset but also SemEval2024-task8 (M4, https://github.com/mbzuai-nlp/SemEval2024-task8) and COLING-2025-Workshop-on-MGT-Detection-Task1 (M4GT+MAGE+HC3, https://github.com/mbzuai-nlp/COLING-2025-Workshop-on-MGT-Detection-Task1) (these are used in our paper). Any JSONL file containing the fields "id", "label", and "text" is directly supported.

The default value of batch_size is None, which means the entire dataset is treated as a single batch. Some detectors do not support batch inference—regardless of the value you set for batch_size, the inference will essentially be performed one by one. We strongly recommend setting a batch_size when using RoBERTa-based detectors, as this will significantly speed up your inference process.

## Reproduction

The examples below use the training subsplit. Repeat the data preparation and generation steps for the validation subsplit to reconstruct the full split. Keep the title-to-generator assignments fixed across generation settings.

1. First, you need to collect human texts with titles as the source (see details: https://huggingface.co/datasets/anyangsong/MAGA-human-source). Then sample a specific number of entries from each dataset.

   Example:

   ```bash
   python sample_from_human_source.py \
   -s /path/to/reddit-title-body \
   -o /path/to/human-unmerged/human_Reddit.jsonl \
   -d Reddit \
   -t json \
   -n 7200
   ```

   Among these, human text datasets from English sources are relatively clean and can be sampled directly. Only for wikihow, you need to add the prefix "How to " to the title.

   For human text datasets from Chinese sources, pre-cleaning is required. Please follow the steps in preprocess_cn_source.ipynb for preprocessing before sampling.

2. Merge all the sampled English/Chinese human texts separately.

   ```bash
   python merge_datasets.py \
   -o /path/to/human_all.jsonl \
   -id /path/to/human-unmerged
   ```

3. Partition the human texts into training and validation subsplits.

   ```bash
   python human_train_test_split.py \
   -i /path/to/human_all.jsonl \
   -tr /path/to/human_train.jsonl \
   -te /path/to/human_val.jsonl \
   --train_samples_per_domain 6000
   ```

4. Construct the original prompts and assign titles evenly to generators within each domain. For the combined MAGA split, use Role-playing for the system prompt and BPO for the user prompt.

   Examples:

   ```bash
   python construct_original_prompts.py \
   -i /path/to/human_train.jsonl \
   -o /path/to/original_prompts_train.jsonl
   ```

   ```bash
   python construct_role_playing_prompts.py \
   -i /path/to/original_prompts_train.jsonl \
   -r /path/to/maga-roleplaying.jsonl \
   -o /path/to/role_playing_prompts_train.jsonl
   ```

   ```bash
   python construct_BPO_prompts.py \
   -i /path/to/original_prompts_train.jsonl \
   -p /path/to/zai-org/BPO \
   -o /path/to/BPO_prompts_train.jsonl \
   -bs 32
   ```

   Note: In practice, BPO has two optimization modes (stable, aggressive). To ensure stability, we adopt the stable mode, which results in approximately half of the prompts not being optimized.

5. Generate texts separately for each model. Use `--filter-model-name` to select its assigned prompts and `--self-refine` to enable Self-Refine. The MAGA split uses Role-playing, BPO, and Self-Refine for all generators. Only open-source generators also undergo GDARL-CDMMR training. During generation, considering the primary task is writing, for models with mixed think/no_think modes (e.g., Qwen3-8B), we use the no_think mode uniformly. For generation with fast think (/no_think) or only think (deepseek-r1), we remove the chain-of-thought content. All these processes are automatically executed in our generate Python scripts.

   Example:

   ```bash
   python generate_offline.py \
   -i /path/to/MAGA_prompts_train.jsonl \
   -m DeepSeek-R1-0528-Qwen3-8B \
   -p /path/to/deepseek-ai/DeepSeek-R1-0528-Qwen3-8B \
   -o /path/to/MAGA-unmerged/train/MAGA_machine_train_deepseek-r1.jsonl \
   --filter-model-name \
   --self-refine \
   --max_model_len 8192 \
   --max_tokens 2048
   ```

6. After completing all generation tasks, merge all machine-generated texts for each split. Then merge the machine-generated texts with human texts to obtain the dataset for that split.

   Example:

   ```bash
   python merge_datasets.py \
   -o /path/to/MAGA_machine_train.jsonl \
   -id /path/to/MAGA-unmerged/train
   ```

   ```bash
   python merge_human_and_machine_dataset.py \
   -ih /path/to/human_train.jsonl \
   -im /path/to/MAGA_machine_train.jsonl \
   -o /path/to/MAGA_train.jsonl
   ```

7. Perform a simple final cleaning on the resulting dataset. For a fair comparison between MGB/MAGA, we only apply minimal uniform cleaning without filtering or regenerating data.

   Example:
   
   ```bash
   python post_process.py \
   -i /path/to/MAGA_train.jsonl \
   -o /path/to/MAGA_train.jsonl
   ```

- In Cross-Mutual Reward (CMR), each generator group receives rewards from the other group's detector. The aim is to reduce reliance on distribution-specific cues, and better reward human-like writing. We provide an example using `verl`. To fine-tune RoBERTa, use `train_roberta.py` as in the following example.

  ```bash
  python train_roberta.py \
  -dt /path/to/MAGA_train.jsonl \
  -dv /path/to/MAGA_val.jsonl \
  -p /path/to/FacebookAI/roberta-base \
  -o ckpts/RB-MAGA \
  -l logs/RB-MAGA
  ```

  A minor tip for small-scale experiments: With limited data or narrow domain and generator coverage, accuracy can vary across runs. We recommend fine-tuning with several random seeds and reporting the mean and standard deviation. To improve stability, try `merge_by_proportion.py` with `-p1 0.5` on matched MGB and MAGA splits. This keeps the training set size fixed and draws roughly half of the machine texts from each split.

- Here are a few examples of text analysis using the provided scripts.

  ```bash
  python analyze.py \
  -name maga \
  -i /path/to/MAGA_train.jsonl \
  -p /path/to/cardiffnlp/twitter-xlm-roberta-base-sentiment
  ```

  ```bash
  python compute_ppl.py \
  -d maga \
  -m Qwen3-8B \
  -i /path/to/MAGA_train.jsonl \
  -p /path/to/Qwen/Qwen3-8B \
  -bs 4
  ```

  ```bash
  python draw_tsne.py \
  -i /path/to/MAGA_train.jsonl \
  --n_sample_per_class 1000 \
  -p /path/to/BAAI/bge-large-en-v1.5
  ```

## Citation

If you find MAGA useful for your research and applications, please cite using the Bibtex:
```latex
@misc{song2026maga,
      title={MAGA-Bench: Machine-Augment-Generated Text via Alignment Detection Benchmark}, 
      author={Anyang Song and Ying Cheng and Yiqian Xu and Rui Feng},
      year={2026},
      eprint={2601.04633},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2601.04633}, 
}
```
