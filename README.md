# EpiCrossGen: Attention-Guided Epitope Design

A deep learning model for predicting and designing improved MHC Class I and II epitope sequences using cross-attention transformers and ESM-2 embeddings.

**Input:** Epitope sequences  
**Output:** Optimized epitope variants with predicted binding affinities to HLA alleles

---

## Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Download Model Weights
Download the pre-trained model:
```bash
wget EpiCrossGen/model/stage2_esm_small_model_.pt 
```

### 3. Prepare Your Data

Create a CSV file with your HLA alleles and their sequences (`stratified_train.csv`):
```csv
HLA_allele,HLA_seq
HLA-A*02:01,GSHSMRYFFTSVSRPGRGEPRFIAVGYVDDTQFVRFDSDAASPREEPRAPWIEQEGPEYWDGETRKVKAHSQTDRANLGTLRGYYNQSEAGSHTVQRMYGCDLGPDGRLLRGHDQSAYDGKDYIALNEDLRSWTAADTAAAQITQRKWEAARVAEQLRAYAQTQWKQQFFVKQ
HLA-B*07:02,GSHSMRYFFTSVSRPGRGEPRFIAVGYVDDTQFVRFDSDAASPREEPRAPWIEQEGPEYWDGETRKVKALQDTDRANLGTLRGYYNQSEAGSHTVQRMYGCDLGPDGRLLRGHDQSAYDGKDYIALNEDLRSWTAADTAAAQITQRKWEAARVAEQLRQLRAYLEEYLRQQ
HLA-DRB1*04:01,AQYGFMVHVVLSVGSVLSCMEQTPQSMPSVWVWMGLCVAGPPGTVAEVTGGVVVVVVVVVVVVVVVVVVVVPSGTWGF
```

### 4. Run the Notebook
Open `epitope_design.ipynb` and follow the cells:
- Load model weights
- Load your data
- Generate optimized epitope sequences
- View results

---

## What You Get

Output CSV with designed epitopes:

| Column | Meaning |
|--------|---------|
| `Parent` | Original epitope |
| `Target_HLA` | HLA allele selected for design |
| `Initial_pIC50` | Predicted binding of original (pIC50 scale) |
| `Designed_Sequence` | Optimized epitope |
| `Designed_pIC50` | Predicted binding of variant |
| `Improvement` | Change in binding affinity |
| `Absolute_Mutation_Pos` | Which positions were modified |

Example:
```
Parent,Target_HLA,Initial_pIC50,Designed_Sequence,Designed_pIC50,Improvement
SIINFEKL,HLA-A*02:01,6.45,SVINFEKL,7.12,0.67
SIINFEKL,HLA-B*07:02,5.98,SIIQFEKL,6.51,0.53
```

---

## How It Works

1. **Scan** — The model automatically scans your peptides across 100+ HLA alleles (see HLA list in EpiCrossGen/model/HLA_SEQ):
- **Class I** (8–11 aa): HLA-A, B
- **Class II** (11–25 aa): HLA-DR, DP, DQ
For each peptide, it selects the top 3 HLA alleles and designs optimized sequences.
2. **Interpret** — Identify MHC-contact anchor residues using attention weights
3. **Design** — Suggest mutations at anchor positions using masked language model
4. **Filter** — Keep only variants that improve binding affinity

---
