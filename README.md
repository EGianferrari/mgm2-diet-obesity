# Diet and a gut microbiome foundation model for predicting obesity

Code for Phase 2 of the MSc thesis of Elisa Gianferrari (Information Technology Group, Wageningen University & Research). Supervisor: Dr. Yamine Bouzembrak.

The study asks whether a pretrained gut microbiome foundation model (MGM2) makes better use of the microbiome than classical models when predicting obesity, and whether adding individual diet improves either. It uses 9,669 adults from the American Gut Project (1,743 with obesity, 7,926 with normal weight).

## Data

No data are included in this repository. All inputs are public or obtained under their own terms:

- **American Gut Project** (Qiita study 10317; EBI ERP012803 / PRJEB11419), downloaded with redbiom 0.3.9 from the context `Deblur_2021.09-Illumina-16S-V4-150nt-ac8c0b`.
- **Bloom sequences**: `newbloom.all.fna` from Amir et al. (2017).
- **MGM2** (`microformer-mgm2` 2.1.1; weights from Hugging Face `LudensZhang/MGM2`, revision v2.1.1).
- **NTv3** sequence embeddings (`NTv3_650M_pre`). The model is gated on Hugging Face and its licence does not allow redistribution, so the embeddings are not shared here.
- **SILVA 138.1** in the format distributed for DADA2 (Zenodo record 4587955), for taxonomy with SINTAX (vsearch).

## Notebooks

| Notebook | Content |
|---|---|
| `01_agp_download` | Download of AGP stool samples and metadata, bloom removal |
| `02_agp_cohort` | BMI, inclusion criteria, one sample per participant, outcome and covariates, 5-fold split |
| `03_baselines` | Logistic regression, random forest and XGBoost with fixed hyperparameters |
| `04_tuned_baselines` | XGBoost with nested cross-validation, paired tests, US→UK external test, learning curves |
| `05_mgm2_pilot` | MGM2 installation and test on a small sample |
| `06_ntv3_mgm2_embeddings` | NTv3 encoding of all ASVs and MGM2 embeddings for all participants |
| `07_option_a_mgm2` | Option A: frozen MGM2 embeddings with a linear probe and XGBoost |
| `08_mgm2_controls_diagnostics` | Random-weight controls and diagnostics of what the embeddings retain |
| `09_option_a_final` | Final Option A comparisons, taxonomy (SINTAX) and SHAP |
| `10_option_b_finetuning` | Option B: fine-tuning MGM2 with covariates and diet (late fusion and FiLM) |

Notebooks 01–09 ran on Google Colab (Python 3.13; T4 GPU for notebook 06), with files kept in a Google Drive folder (`/content/drive/MyDrive/thesis_agp`). Notebook 10 ran on a local workstation with an NVIDIA RTX A4000 (Python 3.12, PyTorch 2.14.1 with CUDA 12.6). Run them in order: each notebook reads the files written by the previous ones.

## Setup

```bash
pip install -r requirements.txt
```

Notebooks 05, 06 and 10 need a Hugging Face account with access to NTv3. Log in with `huggingface_hub.login()` when prompted; never write your token in a notebook.

## Licence

Code: MIT. The data and model weights keep their own licences.
