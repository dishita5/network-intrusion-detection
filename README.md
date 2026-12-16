# Network Intrusion Detection with Machine Learning

A two-stage network intrusion detection experiment using the UNSW-NB15 benchmark dataset. The project compares machine learning classifiers for identifying malicious network traffic and examines whether an additional classifier can distinguish different attack categories.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dishita5/network-intrusion-detection/blob/main/network_intrusion_project.ipynb)

## Project objectives

- Classify network traffic as normal or malicious.
- Compare Logistic Regression, Decision Tree and Random Forest classifiers.
- Investigate multiclass attack classification using Random Forest and SMOTE.
- Evaluate models with accuracy, precision, recall, F1-score, ROC-AUC and confusion matrices.
- Examine class imbalance and feature importance.

## Dataset

The [UNSW-NB15 dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset), developed at UNSW Canberra, contains labelled normal and attack network traffic.

The saved notebook loaded the following files:

| Split used in notebook | Records | Raw columns |
| --- | ---: | ---: |
| Training | 82,332 | 45 |
| Testing | 175,341 | 45 |
| Total | 257,673 | 45 |

**Reproducibility note:** These are the actual shapes printed in the notebook. The official dataset page describes the opposite split sizes (175,341 training and 82,332 testing). The original CSV files have not been independently verified, so the results below should be understood as the saved notebook's experimental results, not a standard-split benchmark.

The raw dataset is not redistributed in this repository. Obtain it from the official dataset source and observe its usage and attribution requirements.

## Methodology

```mermaid
flowchart TD
    A[UNSW-NB15 labelled records] --> B[Cleaning and feature encoding]
    B --> C[Binary traffic classification]
    C --> D[Logistic Regression]
    C --> E[Decision Tree]
    C --> F[Random Forest]
    D --> G[Binary model evaluation]
    E --> G
    F --> G
    B --> H[Ground-truth attack records]
    H --> I[SMOTE on training subset]
    I --> J[Multiclass Random Forest]
    J --> K[Attack category evaluation]
```

### Data preparation

- Remove the record ID column.
- Impute missing numeric values using column means.
- One-hot encode protocol, service and connection state.
- Align test feature columns with the training columns.
- Create an indicator for the dataset's unassigned service value.
- Separate the binary label and attack category from model inputs.
- Standardise features for the binary classification experiment.

### Stage 1 — Binary intrusion detection

Three supervised classifiers were trained with class weighting to distinguish normal traffic from attacks. The Random Forest uses 300 trees and a maximum depth of 25.

### Stage 2 — Attack category classification

The notebook selects records already labelled as attacks, balances the training subset with SMOTE and trains a separate Random Forest classifier (200 trees, maximum depth 20). It evaluates nine attack categories. This is a separate conditional experiment, not an end-to-end evaluation of a deployed two-stage pipeline.

## Results

### Binary classification

| Model | Accuracy | ROC-AUC | Weighted F1 |
| --- | ---: | ---: | ---: |
| Logistic Regression | 86.49% | 0.978 | 0.87 |
| Decision Tree | 89.55% | 0.935 | 0.90 |
| **Random Forest** | **90.31%** | **0.986** | **0.91** |

Random Forest achieved the highest accuracy and ROC-AUC among the three models in the saved experiment.

![ROC curve comparison](results/roc-comparison.png)

![Random Forest confusion matrix](results/random-forest-confusion.png)

### Multiclass attack classification

| Metric | Saved value |
| --- | ---: |
| Accuracy | 0.75 |
| Macro F1 | 0.51 |
| Weighted F1 | 0.77 |
| Evaluated attack records | 119,341 |

The difference between macro and weighted F1 highlights the challenge of identifying rare attack categories. Performance varies considerably across classes, so aggregate accuracy alone does not adequately describe model quality.

![Normalised attack category confusion matrix](results/attack-confusion-normalized.png)

Additional original notebook visualisations: [model accuracy](results/model-accuracy.png), [feature importance](results/feature-importance.png), [attack distribution](results/attack-distribution.png), [predicted attack counts](results/attack-predicted-counts.png) and [rare-class confusion matrix subset](results/rare-attack-confusion.png).

## Tech stack

- Python
- pandas and NumPy
- scikit-learn
- imbalanced-learn (SMOTE)
- Matplotlib and Seaborn
- Google Colab / Jupyter Notebook

## Running the notebook

1. Open the notebook using the Colab button above.
2. Obtain the two UNSW-NB15 CSV files from the dataset source. Confirm their filenames and split sizes before training.
3. Run the cells in order and upload the CSV files when prompted in the notebook:
   - `UNSW_NB15_training-set.csv`
   - `UNSW_NB15_testing-set.csv`
4. If a dependency is missing, install the libraries listed in `requirements.txt`.
5. Run all preprocessing, training and evaluation cells. Random Forest training can take time on a CPU.

The notebook contains saved outputs, so the existing results can be reviewed without retraining.

## Repository structure

```text
network-intrusion-detection/
├── network_intrusion_project.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── results/
    └── *.png
```

## Limitations and next steps

- Verify the original CSV split identities and reproduce the experiment on the official partition.
- Fit numeric imputation statistics only on the training set and apply them unchanged to the test set.
- Investigate class-aware alternatives to SMOTE for features derived from categorical variables.
- Evaluate a fully connected two-stage workflow on the complete test set.
- Compare macro F1 and per-class recall alongside aggregate accuracy.

This repository documents an offline educational ML experiment on labelled benchmark data, not a production or real-time security system. The metrics and figures are taken from saved notebook outputs, not independently retrained results.

## Dataset attribution

Source: [UNSW-NB15 dataset and required references](https://research.unsw.edu.au/projects/unsw-nb15-dataset).

The dataset authors request citation of the following research:

1. N. Moustafa and J. Slay, UNSW-NB15 network dataset paper, MilCIS, 2015.
2. N. Moustafa and J. Slay, comparative evaluation of UNSW-NB15 and KDD99, *Information Security Journal*, 2016.
3. N. Moustafa et al., geometric area analysis for intrusion detection, *IEEE Transactions on Big Data*, 2017.
4. N. Moustafa et al., decision-making with finite Dirichlet mixtures for intrusion detection, *Data Analytics and Decision Support for Cybersecurity*, 2017.
5. M. Sarhan et al., NetFlow datasets for ML-based intrusion detection, BDTA 2020 Proceedings, 2021.

Full bibliographic details are available on the dataset's official page.
