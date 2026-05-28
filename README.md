# 968-352 Introduction to Machine Learning — Code Companion

Code repository accompanying the teaching document for course **968-352 Introduction to Machine Learning**, College of Computing, Prince of Songkla University, Phuket Campus.

> **Instructor:** Asst. Prof. Dr. Thitinan Kliangsuwan
> **Email:** thitinan.kl@phuket.psu.ac.th

This repository contains runnable Python notebooks and scripts that reproduce the worked examples, figures, and laboratory tutorials of the textbook. Code is organised by chapter so a student can open the chapter they are studying and find the corresponding examples next to their explanations in the PDF.

---

## Repository Structure

```
.
├── ch01_intro/          # Chapter 1: Introduction and Foundational Concepts
├── ch02_supervised/     # Chapter 2: Statistical Supervised Learning and Evaluation
├── ch03_trees/          # Chapter 3: Decision Tree and Rule-Based Learning
├── ch04_svm/            # Chapter 4: Support Vector Machines
├── ch05_nn/             # Chapter 5: Fundamentals of Neural Networks
├── ch06_dl/             # Chapter 6: Deep Learning (CNN, RNN, LSTM, GRU, Transformers, ViT)
├── ch07_unsupervised/   # Chapter 7: Clustering and Dimensionality Reduction (K-Means, PCA, LDA)
├── ch08_ensembles/      # Chapter 8: Bagging, Random Forest, AdaBoost, GBM, Stacking
├── ch09_theory/         # Chapter 9: Learning Theory, VC Dimension, Evolutionary Search
├── ch10_pipeline/       # Chapter 10: ML Pipeline, MLOps, Ethics, XAI
├── labs/                # Weekly lab notebooks (Lab 01 – Lab 15)
├── datasets/            # Small example datasets (or download scripts for larger ones)
├── requirements.txt     # Python package dependencies
└── README.md            # This file
```

Each chapter folder contains:

- `worked_examples/` — Jupyter notebooks reproducing the step-by-step worked examples from the textbook.
- `figures/` — Scripts that regenerate the figures in the chapter.
- `exercises/` — Solution sketches for end-of-chapter exercises (kept separately for instructor use).

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/thitinan-kl/968-352-intro-ml.git
cd 968-352-intro-ml
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
source .venv/bin/activate          # Linux / macOS
.venv\Scripts\activate             # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter lab
```

Then open the chapter folder you want and run the notebooks.

---

## Software Requirements

The code targets **Python 3.10+** and relies on the following core libraries:

| Purpose | Libraries |
|---|---|
| Numerical computing | `numpy`, `scipy` |
| Data handling | `pandas` |
| Classical ML | `scikit-learn`, `xgboost`, `lightgbm` |
| Visualisation | `matplotlib`, `seaborn` |
| Deep learning | `tensorflow` *or* `pytorch`, `torchvision` |
| NLP / Transformers | `transformers`, `tokenizers` |
| Notebooks | `jupyterlab`, `ipykernel` |

The exact versions are pinned in `requirements.txt` to ensure reproducibility.

---

## Mapping Code to Textbook

Each notebook header lists the section of the PDF it accompanies. Example:

```
# ch02_supervised/worked_examples/02_06_knn_classification.ipynb
# Accompanies:
#   Section 2.4 (Instance-Based Learning: k-Nearest Neighbors)
#   Worked Example in §2.4.6 (k-NN on the Wine dataset)
```

A complete cross-reference table is maintained in `INDEX.md`.

---

## Citing the Teaching Document and Code

If you use any part of this material in your own course or research, please cite:

> Kliangsuwan, T. (2026). *Introduction to Machine Learning — Teaching Document for Course 968-352* (Promotion-application edition). College of Computing, Prince of Songkla University, Phuket Campus.

For the published research papers from which the case studies are drawn, see the relevant chapter callouts in the PDF (Chapter 6 for CNN/ViT case studies and Chapter 8 for the stock-prediction case study).

---

## Licence

The pedagogical code in this repository is released under the **MIT Licence**.
The accompanying PDF teaching document is © Thitinan Kliangsuwan, all rights reserved, and is shared with students enrolled in 968-352 for educational use.

---

## Contact

Questions, bug reports, and pull requests are welcome.
**Email:** thitinan.kl@phuket.psu.ac.th
