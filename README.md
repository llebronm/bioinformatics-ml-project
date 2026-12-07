# Breast Cancer Classification Using Bulk RNA-seq and Machine Learning

## Overview

This project investigates the use of machine learning to distinguish between healthy breast tissue and breast cancer samples using RNA sequencing (RNA-seq) gene expression data.

The project uses RNA-seq data from The Cancer Genome Atlas (TCGA), specifically the Breast Invasive Carcinoma (TCGA-BRCA) project, and combines bioinformatics techniques with supervised machine learning.

## Main Objective

The main goal is to compare different classification algorithms and identify the model that provides the most reliable predictions, placing particular emphasis on recall (sensitivity) for the cancer class. In a biomedical classification context, failing to identify a cancer sample (false negative) is a particularly undesirable outcome. Therefore, our model selection strategy prioritises detecting as many cancer samples as possible while also considering other performance metrics.


## Specific Objectives

- Process and explore RNA-seq gene expression data from healthy and breast cancer samples.
- Perform quality control and preprocessing to obtain reliable gene expression matrices.
- Apply Differential Expression Analysis (DEA) to identify genes that distinguish cancer from healthy samples.
- Investigate the impact of different numbers of selected differentially expressed genes on classification performance.
- Compare four different machine learning classification algorithms.
- Optimise model hyperparameters using Grid Search and Random Search.
- Evaluate model generalisation using nested cross-validation.
- Identify the model that achieves the best balance of predictive performance, giving particular importance to cancer recall.

## Dataset

The project uses gene expression data from the TCGA-BRCA cohort, obtained through the [Genomic Data Commons (GDC) Data Portal](https://portal.gdc.cancer.gov/projects/TCGA-BRCA).

Two sample groups are considered:
* Cancer: breast cancer tissue samples.
* Healthy: healthy breast tissue samples.

Downloaded expression files and metadata are saved locally in two folders based on sample groups (i.e. `DATOS_CANCER` for Cancer and `DATOS_CONTROL` for Healthy samples). Each folder contain TSV files and metadata JSON to construct a unified dataset.

The resulting dataset contains a gene expression matrix in which rows represent samples and columns represent genes. Each sample is assigned a condition label (Cancer or Healthy).

Raw data are not included in this repository and must be obtained separately from the GDC portal.

## Methodology

### 1. Data Processing
The processing workflow includes:
  * Reading expression quantification files and their associated metadata.
  * Mapping GDC files to their corresponding sample identifiers.
  * Extracting gene-level expression information.
  * Aggregating duplicated gene symbols where necessary.
  * Constructing raw count and TPM expression matrices.
  * Combining cancer and healthy samples into a unified dataset.
  * Creating the corresponding sample metadata and condition labels.

Associated files:
`01_data_processing.ipynb` | `src/data_process.py` 

### 2. Quality Control and Preprocessing
The QC workflow includes:
  * Validating sample identifiers and their correspondence with metadata.
  * Checking the integrity of the gene expression matrix.
  * Filtering genes with low expression.
  * Exploring sample-level expression distributions.
  * Applying variance stabilising transformation (VST) where appropriate for exploratory analysis.
  * Investigating sample similarities and expression patterns.

Associated files:
`02_data_qc.ipynb` | `src/data_validation.py` | `src/visualization.py`

### 3. Differential Expression Analysis (DEA) and Feature Selection
DEA is performed to identify genes whose expression differs between cancer and healthy samples.

DEA is primarily used as a feature selection method for the classification models.

The procedure will be integrated into the nested cross-validation pipeline.

The QC workflow includes:
  * Rank genes according to their adjusted p-values (padj) and differential expression statistics.
  * Generate feature sets containing different numbers of top-ranked genes (e.g. 50, 100, 200, etc.).
  * Construct the training and validation matrices using the selected genes.
  * Evaluate how the number of selected genes affects classification performance.
  * Fit DEA using only the training samples of each cross-validation split.

Associated files:
`03_cross-validation.ipynb` | `src/dea.py`

Important: DEA and feature selection must be repeated independently within each training fold. Validation samples must never be used to identify or rank genes. This prevents data leakage and provides a more reliable estimate of model generalisation.

### 4. Machine Learning Classification
ML is used to predict whether an RNA-seq sample corresponds to healthy breast tissue or breast cancer.

Four classification algorithms are comapred.

Each model will be evaluated using different feature set sizes obtained through DEA (top 50, 100, 200, etc.).

The procedure will be integrated into the nested cross-validation pipeline.

Classification task:
Class | Meaning
--- | ---
Cancer | Breast cancer sample
--- | ---
Healthy | Healthy breast tissue sample

Models to be evaluated:
Model | Description
--- | ---
Logistic Regression (Elastic Net) | Linear classification model combining L1 and L2 regularisation. Helps control model complexity and reduce the influence of less informative genes.
--- | ---
Support Vector Machine (SVM) | Finds decision boundaries that separate the two classes. Both linear and Radial Basis Function (RBF) kernels will be investigated.
--- | ---
Random Forest | Ensemble of decision trees that combines multiple predictions. Can capture non-linear relationships and interactions between genes.
--- | ---
XGBoost | Gradient-boosting algorithm that builds decision trees sequentially, correcting errors from previous trees. Can capture complex patterns in gene expression data.

### 5. Hyperparameter Optimisation
Each classification algorithm will undergo hyperparameter optimisation to identify the configurations that provide the best predictive performance using:
* Grid Search: systematically evaluates predefined combinations of hyperparameters.
or
* Random Search: evaluates a predefined number of randomly sampled hyperparameter combinations.
The optimisation process will explore model-specific parameters, such as:
  * Regularisation strength and L1/L2 balance for Logistic Regression.
  * Kernel type, regularisation strength (C) and kernel parameters (gamma) for SVM.
  * Number of trees, tree depth and feature sampling for Random Forest.
  * Number of boosting rounds, learning rate, tree depth and regularisation parameters for XGBoost.

### 6. Nested Cross-Validation
Nested cross-validation will be used to compare the models and obtain a robust estimate of their generalisation performance.
The procedure consists of two levels:
*A. Outer Cross-Validation – Model Evaluation*
  * Split the dataset into stratified training and validation folds.
  * Keep each outer validation fold completely independent from model development.
  * Use the outer training data for all feature selection and model optimisation.
  * Evaluate the final selected configuration on the outer validation fold.
  * Aggregate predictions across outer folds to estimate overall model performance.

*B. Inner Cross-Validation – Feature Selection and Hyperparameter Optimisation*
Within each outer training set:
  * Perform stratified inner cross-validation.
  * Fit DEA independently using the training portion of each inner split.
  * Rank differentially expressed genes and select different feature set sizes (top 50, 100, 200, etc.).
  * Train and optimise the four classification models using Grid Search and Random Search.
  * Compare configurations based primarily on Cancer recall.
  * Select the optimal model configuration and feature set size.

*C. Outer-Fold Evaluation*
  * Refit the selected modelling procedure using the complete outer training set.
  * Repeat DEA and feature selection using only these outer training samples.
  * Train the selected classifier with the chosen hyperparameters.
  * Evaluate predictions on the corresponding outer validation fold.

Final comparison: aggregate the outer-fold results to compare the four classification algorithms, feature set sizes and hyperparameter search strategies.

## Model Evaluation Metrics

Since the primary objective is to avoid missing cancer samples, **`recall (sensitivity)`** for the Cancer class will be the main model selection metric.

Metric | Purpose
--- | ---
Recall (Cancer) | Measures the proportion of actual cancer samples correctly identified. Primary optimisation metric.
--- | ---
Precision | Measures how many samples predicted as cancer are actually cancer.
--- | ---
F1-score | Balances precision and recall.
--- | ---
Specificity | Measures the proportion of healthy samples correctly identified.
--- | ---
Accuracy | Measures the overall proportion of correct predictions.
--- | ---
ROC-AUC | Measures the ability to distinguish between cancer and healthy samples across classification thresholds.
--- | ---
Confusion Matrix | Provides an overview of true positives, false positives, true negatives and false negatives.

The final objective is to identify the classification approach that maximises cancer detection while maintaining an acceptable balance between false positives and false negatives.

## Technologies and Libraries

- Python
- pyDESeq2
- scikit-learn
- XGBoost
- pytest
- pandas and NumPy
- SciPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebooks
- Visual Studio Code

## Project Structure

```
├── data/
|    └── processed/     # Generated expression matrices and metadata (not tracked in git)
├── docs/               # Project documentation
├── notebooks/          # Analysis pipeline, run in order
|    ├── 01_data_processing.ipynb
|    ├── 02_data_qc.ipynb
|    └── 03_cross-validation.ipynb
├── reports/            # Figures
├── src/                # Reusable Python functions (see src/README.md)
│   ├── data_process.py
│   ├── data_validation.py
│   ├── dea.py
│   └── visualization.py
├── requirements.txt
├── pyproject.toml
└── README.md
```

## Getting Started

### 1. Clone this repository

>git clone https://github.com/llebronm/bioinformatics-ml-project.git
>cd bioinformatics-ml-project

### 2. Create and activate a Python virtual environment

>python -m venv .venv

Activate it:
*Windows:*
>.venv\Scripts\activate
*Linux/macOS:*
>source .venv/bin/activate

### 3. Install dependencies

>pip install -r requirements.txt

### 4. Prepare the data

Download the required RNA-seq quantification files and associated metadata from the GDC TCGA-BRCA project.

Place the downloaded data in the appropriate input directories, following the data processing notebook and project documentation.

### 5. Run the notebooks

Open the notebooks in Jupyter Notebook or VS Code and execute them in the following order:
01_data_processing.ipynb
02_data_qc.ipynb
03_cross-validation.ipynb

## Important Considerations

This project is an academic research and machine learning investigation. Its purpose is to explore the predictive potential of RNA-seq gene expression data for breast cancer classification.

The resulting models are experimental and are not intended for clinical diagnosis or medical decision-making.

A high recall in this dataset does not, by itself, establish clinical validity or guarantee performance on independent patient populations.
