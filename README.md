# Indonesian Hoax Detection Reproducibility Package

## Research Overview

This repository provides supplementary materials for the research paper:

**"Comparative Analysis of mBERT, XLM-RoBERTa, and IndoBERT for Indonesian Hoax Detection."**

The study compares three Transformer-based language models for Indonesian-language hoax detection:

- Multilingual BERT (mBERT)
- IndoBERT
- XLM-RoBERTa

The purpose of this repository is to provide transparent and reproducible evaluation results, including dataset split identifiers, label mapping, model configurations, test predictions, evaluation metrics, and Python scripts.

## Dataset Information

The experiments use the **Indonesia False News Dataset**, compiled by Muhammad Ghazi Muharam and distributed through Kaggle.

Original dataset source:

https://www.kaggle.com/datasets/muhammadghazimuharam/indonesiafalsenews

Dataset statistics:

| Description | Number of Records |
|---|---:|
| Initial dataset | 4,231 |
| After preprocessing | 4,228 |
| Training set | 2,959 |
| Validation set | 634 |
| Test set | 635 |

The dataset release/version and original download date were not recorded in the supplied experiment notebook.

## Label Mapping

The original numeric label coding is retained throughout the experiment.

| Numeric Label | Class | Role |
|---|---|---|
| 0 | Factual | Negative class / Minority |
| 1 | Hoax | Positive class / Majority |

Hoax (label 1) is designated as the positive class for precision, recall, and F1-score calculations.

ROC-AUC is calculated using the predicted probability of Hoax, represented by `prob_hoax`.

## Data Preprocessing and Class Imbalance Handling

The dataset was divided using stratified sampling with a 70:15:15 training-validation-testing ratio and random seed 42.

Random Oversampling was applied exclusively to the training set to balance the minority Factual class.

| Class | Before Oversampling | After Oversampling |
|---|---:|---:|
| Factual (0) | 535 | 2,424 |
| Hoax (1) | 2,424 | 2,424 |

Weighted cross-entropy loss was also applied, with the following class weights:

- Factual (label 0): 4.5
- Hoax (label 1): 1.0

Validation and test sets retained their original class distributions.

## Models and Configuration

The following pretrained Transformer models were evaluated:

| Model | Pretrained Model |
|---|---|
| mBERT | bert-base-multilingual-cased |
| IndoBERT | indobenchmark/indobert-base-p1 |
| XLM-RoBERTa | xlm-roberta-base |

Main experimental configuration:

- Maximum sequence length: 256 tokens
- Training epochs: 5
- Learning rate: 2e-5
- Training batch size: 32
- Optimizer: AdamW
- Weight decay: 0.01
- Learning rate scheduler: Cosine
- Early stopping patience: 2
- Random seed: 42
- Best checkpoint selection: Highest Hoax-class validation F1-score

## Repository Contents

The supplementary package is provided in:

`hoax_detection_data_availability.zip`

The ZIP archive contains:

**1. Dataset and Split Information**
- dataset_split_manifest.csv
- dataset_split_summary.csv
- oversampling_summary.csv

**2. Model Predictions**
- test_predictions_mbert.csv
- test_predictions_indobert.csv
- test_predictions_xlm_roberta.csv

Each prediction file contains the actual labels, predicted labels, and class probabilities for 635 test samples.

**3. Evaluation Results**
- model_performance_summary.csv
- confusion_matrix_summary.csv
- classification_report_all_models.csv
- roc_curve_coordinates.csv

**4. Experimental Configuration and Evaluation Script**
- experiment_config.json
- recalculate_metrics.py
- README_data_availability.md

**5. Visualization Results**
- confusion_matrices.png
- roc_curve_comparison.png
- loss_mBERT.png
- loss_IndoBERT.png
- loss_XLM-RoBERTa.png

## Reproducing the Evaluation Results

The evaluation results can be recalculated without retraining the models.

After downloading and extracting the ZIP archive, navigate to the extracted directory:

```bash
cd hoax_detection_data_availability
```

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

Run the evaluation script:

```bash
python recalculate_metrics.py
```

The script verifies the consistency of test-item identifiers and actual labels across all three prediction files before recalculating the evaluation metrics.

The script generates:

- recalculated_metrics.csv
- recalculated_confusion_matrix_summary.csv
- recalculated_classification_report.csv
- recalculated_roc_curve_coordinates.csv
- recalculated_confusion_matrices.png
- recalculated_roc_curves.png

**Important:** This process recalculates evaluation results from saved predictions and does not retrain the Transformer models.

## Data Availability and Limitations

The supplementary package provides the information required to audit and reproduce the reported evaluation metrics.

The original news text and fine-tuned model checkpoint weights are not redistributed in this repository. The original dataset can be obtained from its Kaggle source, subject to the applicable dataset access and licensing conditions.

The experiment reports results from a single stratified hold-out split using random seed 42. Therefore, the reported model rankings should be interpreted within the scope of this experimental setting.

