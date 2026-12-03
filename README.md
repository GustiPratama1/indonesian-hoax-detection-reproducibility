# Indonesian Hoax Detection Reproducibility Package

## Research Overview

This repository contains supplementary materials for the research paper:

**Comparative Analysis of mBERT, XLM-RoBERTa, and IndoBERT for Indonesian Hoax Detection.**

This study compares three Transformer-based language models for Indonesian-language news classification:

- Multilingual BERT (mBERT)
- IndoBERT
- XLM-RoBERTa

The repository provides experimental configurations, dataset split information, model predictions, evaluation metrics, and scripts to reproduce the reported evaluation results without retraining the models.

## Dataset Information

The study uses the **Indonesia False News Dataset**, compiled by Muhammad Ghazi Muharam and distributed through Kaggle.

**Original dataset source:**

https://www.kaggle.com/datasets/muhammadghazimuharam/indonesiafalsenews

**Dataset download date:** 21 June 2026

**Dataset version:** The exact Kaggle version identifier was not recorded in the experimental files.

Dataset statistics:

| Description | Records |
|---|---:|
| Initial dataset | 4,231 |
| After preprocessing and duplicate removal | 4,228 |
| Training set | 2,959 |
| Validation set | 634 |
| Test set | 635 |

## Class Label Mapping

The original numeric label coding is retained throughout the experiment without remapping.

| Numeric Label | Class | Classification Role |
|---|---|---|
| 0 | Factual | Negative class / Minority class |
| 1 | Hoax | Positive class / Majority class |

Hoax (label 1) is designated as the positive class for precision, recall, and F1-score calculations.

ROC-AUC is calculated using the predicted probability of Hoax (label 1), stored in the `prob_hoax` column.

## Dataset Splitting

The cleaned dataset was divided using stratified sampling with a 70:15:15 training-validation-testing ratio and random seed 42.

| Dataset Subset | Factual (0) | Hoax (1) | Total |
|---|---:|---:|---:|
| Training | 535 | 2,424 | 2,959 |
| Validation | 115 | 519 | 634 |
| Test | 115 | 520 | 635 |

## Class Imbalance Handling

Random Oversampling was applied exclusively to the training set.

| Class | Before | After |
|---|---:|---:|
| Factual (0) | 535 | 2,424 |
| Hoax (1) | 2,424 | 2,424 |
| Total | 2,959 | 4,848 |

Weighted cross-entropy loss was also applied with the following class weights:

- Factual (label 0): 4.5
- Hoax (label 1): 1.0

Validation and test sets retained their original class distributions.

## Models and Experimental Configuration

The following pretrained Transformer models were evaluated:

| Model | Pretrained Model |
|---|---|
| mBERT | bert-base-multilingual-cased |
| IndoBERT | indobenchmark/indobert-base-p1 |
| XLM-RoBERTa | xlm-roberta-base |

Main experimental configuration:

- Optimizer: AdamW
- Learning rate: 2e-5
- Training batch size: 32
- Validation batch size: 32
- Number of epochs: 5
- Maximum sequence length: 256 tokens
- Weight decay: 0.01
- Learning rate scheduler: Cosine
- Early stopping patience: 2
- Random seed: 42
- Best checkpoint selection: Highest validation F1-score for Hoax (label 1)

## Repository Contents

The supplementary materials are provided in the following ZIP archive:

`hoax_detection_data_availability.zip`

The archive contains:

### 1. Dataset and Split Information

- `dataset_split_manifest.csv`
- `dataset_split_summary.csv`
- `oversampling_summary.csv`

### 2. Model Predictions

- `test_predictions_mbert.csv`
- `test_predictions_indobert.csv`
- `test_predictions_xlm_roberta.csv`

Each prediction file contains predictions and class probabilities for the same 635 test samples.

### 3. Evaluation Results

- `model_performance_summary.csv`
- `confusion_matrix_summary.csv`
- `classification_report_all_models.csv`
- `roc_curve_coordinates.csv`

### 4. Experimental Configuration and Evaluation Script

- `experiment_config.json`
- `recalculate_metrics.py`
- `README_data_availability.md`

### 5. Visualization Results

- `confusion_matrices.png`
- `roc_curve_comparison.png`
- `loss_mBERT.png`
- `loss_IndoBERT.png`
- `loss_XLM-RoBERTa.png`

## Reproducing the Evaluation Results

The evaluation results can be recalculated without retraining the Transformer models.

After downloading and extracting the ZIP archive, navigate to the extracted directory and install the required Python libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

Run the evaluation script:

```bash
python recalculate_metrics.py
```

The script checks the consistency of test-item identifiers and actual labels across all three prediction files before recalculating the evaluation metrics.

The script generates:

- `recalculated_metrics.csv`
- `recalculated_confusion_matrix_summary.csv`
- `recalculated_classification_report.csv`
- `recalculated_roc_curve_coordinates.csv`
- `recalculated_confusion_matrices.png`
- `recalculated_roc_curves.png`

This process recalculates evaluation results from the saved predictions and does not retrain the models.

## Data Availability and Limitations

The supplementary package is publicly available at:

https://github.com/GustiPratama1/indonesian-hoax-detection-reproducibility

The package provides the dataset split manifest, label mapping, model configurations, item-level predictions, class probabilities, evaluation summaries, confusion matrix values, ROC coordinates, and a standalone evaluation script.

The original news text and fine-tuned model checkpoint weights are not redistributed in this repository. The original dataset can be obtained from its Kaggle source, subject to the applicable access and licensing conditions.

The experiment uses a single stratified hold-out split with random seed 42. Therefore, the reported model rankings should be interpreted within the scope of this experimental setting.

## Citation

If you use this supplementary package, please cite the associated research article:

**Comparative Analysis of mBERT, XLM-RoBERTa, and IndoBERT for Indonesian Hoax Detection.**

Publication details and DOI will be added when available.
