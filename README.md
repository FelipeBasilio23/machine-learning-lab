# Machine Learning Lab

A hands-on machine learning study repository by Felipe Basilio da Silva Santos, statistician from IMECC/Unicamp.

This space is for building machine learning from the ground up: writing the code, inspecting the data, questioning the assumptions, and connecting each practical step back to statistics, uncertainty, and decision-making.

## Current project

### Chapter 2 — End-to-end machine learning project

The first project follows the California housing problem from Aurélien Géron's *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*.

Current progress:

- Download and extract the housing dataset
- Load the data with pandas
- Inspect the first rows, summary statistics, and data types
- Plot histograms for the numerical variables
- Create a reproducible random train/test split with NumPy

Code: [`chapter-02-housing/housing_data.py`](chapter-02-housing/housing_data.py)

## Repository structure

```text
machine-learning-lab/
├── chapter-02-housing/
│   └── housing_data.py
├── .gitignore
├── README.md
└── requirements.txt
```

Downloaded datasets are kept out of version control. The script downloads the housing data when it runs.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python chapter-02-housing/housing_data.py
```

On Windows PowerShell, activate the virtual environment with:

```powershell
.venv\Scripts\Activate.ps1
```

## Study approach

Each project should make three things explicit:

1. **The decision problem** — what prediction is for and what error costs.
2. **The statistical structure** — sampling, leakage, uncertainty, distribution shift, and validation design.
3. **The implementation** — code written and understood step by step, not copied as a black box.

## Roadmap

- Finish the end-to-end housing project: stratified sampling, preprocessing pipelines, model comparison, cross-validation, and error analysis
- Classification metrics and decision thresholds
- Linear models as statistical models, not only prediction tools
- Tree-based models and ensembles
- Unsupervised learning and dimensionality reduction
- Neural networks and modern deep learning foundations
