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

## Pipeline

`01_data_processing.ipynb` | Builds raw counts and TPM matrices from the GDC TSV files, merges cancer and control samples | `src/data_process.py` |
`02_data_qc.ipynb`         | Performs quality control on the merged count matrix and metadata, filters low-expression genes, applies variance 
                            stabilizing transformation (VST), and assesses sample-level expression patterns and correlations |  `src/data_validation.py` 
                            `src/visualization.py`|



## Getting Started

### 1. Clone this repository.

>git clone https://github.com/llebronm/bioinformatics-ml-project.git
>cd bioinformatics-ml-project

### 2. Create and activate a Python virtual environment.

>python -m venv .venv

Activate it:
*Windows:*
>.venv\Scripts\activate
*Linux/macOS:*
>source .venv/bin/activate

### 3. Install the dependencies from `requirements.txt`.

>pip install -r requirements.txt

### 4. Prepare the data

Download the required RNA-seq quantification files and associated metadata from the GDC TCGA-BRCA project.

Place the downloaded data in the appropriate input directories, following the data processing notebook and project documentation.

### 5. Run the notebooks

Open the notebooks in Jupyter Notebook or VS Code and execute them in the following order:
01_data_processing.ipynb
02_data_qc.ipynb
03_cross-validation.ipynb

## Data

Raw data is downloaded from the [GDC portal](https://portal.gdc.cancer.gov/projects/TCGA-BRCA) and is not included in the repo. Expected folders: `DATOS_CANCER` and `DATOS_CONTROL`, each with its TSV files and metadata JSON.


## Methodology

The analysis will include data inspection, exploratory analysis,
preprocessing, baseline modeling, and model evaluation.

## Important Considerations

This project is an academic research and machine learning investigation. Its purpose is to explore the predictive potential of RNA-seq gene expression data for breast cancer classification.

The resulting models are experimental and are not intended for clinical diagnosis or medical decision-making.

A high recall in this dataset does not, by itself, establish clinical validity or guarantee performance on independent patient populations.
