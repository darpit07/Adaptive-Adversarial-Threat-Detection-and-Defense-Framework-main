# Adaptive Adversarial Threat Detection and Defense Framework

An experimental study of adversarial robustness in a
machine-learning-based Network Intrusion Detection System (IDS). The
project evaluates how feature-space evasion affects a Random Forest
classifier trained on the NSL-KDD dataset, then investigates two defense
approaches: adversarial training and an adaptive attacker--defender
loop.

> **Research prototype:** All experiments are offline and use the
> historical NSL-KDD benchmark. This repository is not a production IDS
> and has not been validated on live network traffic.

## Overview

Machine-learning-based IDS models can perform well on standard test data
yet become less reliable when an attacker deliberately manipulates input
features. This project studies that problem in two phases:

-   **Phase 1 --- Adversarial ML:** Simulate feature-space evasion with
    Gaussian noise, measure the impact on detection recall, and evaluate
    adversarial training.
-   **Phase 2 --- Agentic attacker--defender experiment:** Use a
    black-box coordinate-descent RedAgent to search for evading inputs
    and an adaptive BlueAgent to monitor recall and trigger
    attack-matched retraining.

## Research workflow

``` mermaid
flowchart TD
    A[NSL-KDD dataset] --> B[Preprocessing]
    B --> C[Random Forest baseline IDS]
    C --> D[Evaluate clean baseline]
    C --> E[Phase 1: Gaussian feature perturbation]
    E --> F[Evaluate under attack]
    F --> G[Adversarial training]
    G --> H[Evaluate defended model]
    C --> I[Phase 2: RedAgent]
    I --> J[Black-box coordinate-descent evasion]
    J --> K[BlueAgent monitors recall]
    K --> L{Recall below 0.80?}
    L -- Yes --> M[Generate matched adversarial training examples]
    M --> N[Retrain IDS]
    N --> I
    L -- No --> O[Continue evaluation]
```

## Dataset

The experiments use **NSL-KDD**, with the predefined train/test split:

  File                Approximate records
  ----------------- ---------------------
  `KDDTrain+.txt`                 125,973
  `KDDTest+.txt`                   22,544

The files are included under `code/`. The data contains 41 traffic
features, a label, and a difficulty field. Preprocessing drops the
difficulty field, encodes categorical features, maps labels to binary
classes (`normal = 0`, `attack = 1`), and scales features using a scaler
fitted on the training data.

NSL-KDD is based on older network traffic and does not represent current
enterprise traffic. Results should be interpreted within this benchmark
setting.

## Methodology

### Phase 1 --- Gaussian feature-space attack and adversarial training

1.  Train a `RandomForestClassifier` with 100 trees (`random_state=42`).
2.  Identify the five most important features: `src_bytes`, `dst_bytes`,
    `same_srv_rate`, `dst_host_same_srv_rate`, and `flag`.
3.  Apply Gaussian noise to those features in attack-class test samples.
    The main comparison uses a noise standard deviation of `0.3`.
4.  Compare clean baseline, attacked, and defended conditions.
5.  Build the defense by adding perturbed attack-class training samples
    to the original training data, preserving their attack labels, and
    retraining the Random Forest with the same configuration.

### Phase 2 --- Agentic attacker--defender loop

-   **RedAgent:** A black-box coordinate-descent attack agent. It uses
    `predict_proba()` queries rather than gradients or model internals,
    tests positive and negative changes to the selected top-five
    features, and seeks to reduce the model's attack probability. Each
    round targets 500 attack-class test samples.
-   **BlueAgent:** An adaptive defense agent that monitors detection
    recall after each attack round. If recall falls below `0.80`, it
    generates coordinate-descent adversarial training examples and
    retrains the model. The documented implementation adds 10,000
    adversarial training examples per retraining event.
-   **Game loop:** Four rounds are run. In later rounds, RedAgent
    attacks the current model after any BlueAgent update.

## Experimental results

### Phase 1 --- Three-condition comparison

Noise standard deviation: `0.3`.

  ------------------------------------------------------------------------------
  Condition         Accuracy    Precision       Recall     F1-score      AUC-ROC
  ------------- ------------ ------------ ------------ ------------ ------------
  C1 --- Clean        0.7707       0.9662       0.6188       0.7544       0.9620
  baseline                                                          

  C2 --- Under        0.6815          ---       0.4621       0.6229       0.9680
  Gaussian                                                          
  attack                                                            

  C3 --- After        0.9868       0.9779       0.9995       0.9886       0.9872
  adversarial                                                       
  training                                                          
  ------------------------------------------------------------------------------

The attack reduced recall by `0.1567` (15.67 percentage points). After
adversarial training, recall increased to `0.9995`. The report notes
that the augmented training set also contains substantially more
attack-class examples; therefore, the improvement may reflect both
robustness to the evaluated perturbation and improved generalization
from augmentation.

### Phase 2 --- Agentic evasion and adaptive response

  Experimental condition                         Evasion rate
  -------------------------------------------- --------------
  Random Gaussian noise                                53.79%
  RedAgent against undefended baseline                 96.20%
  After the first BlueAgent retraining event           42.40%

RedAgent achieved a higher evasion rate than random Gaussian
perturbation in the reported baseline comparison. After the first
matched-strategy retraining event, the reported evasion rate decreased
to `42.40%`. The report also notes that detection recall plateaued
around `0.65` in subsequent rounds, so the adaptive defense reduced the
attack's effectiveness but did not eliminate the vulnerability.

**Interpretation:** These are results from the specific offline
experiments documented in this repository. They should not be read as
guarantees of robustness against other attacks, datasets, models, or
live network conditions.

## Repository structure

``` text
.
├── CASE_STUDY_REPORT.md
├── CASE_STUDY_REPORT.docx
├── CASE_STUDY_REPORT.pdf
├── code/
│   ├── adversarial-ids-complete.ipynb
│   ├── adversarial-ids-final.ipynb
│   ├── adversarial_ids_complete.ipynb
│   ├── adversarial_ids_final2.ipynb
│   ├── agentic-adversarial-ids.ipynb
│   ├── KDDTrain+.txt
│   └── KDDTest+.txt
├── docs/
│   ├── Basic.md
│   ├── plan.md
│   └── week-1/ ... week-8/
├── figures/
├── figures_new/
├── week-1/ ... week-8/
└── README.md
```

The `week-*` directories contain research notes, methodology, experiment
outputs, and report drafts. The `figures/` and `figures_new/`
directories contain generated result plots.

## Getting started

### Option 1 --- Google Colab

The research report documents Google Colab (CPU runtime) as the
experimental environment.

1.  Open the notebook you want to run from `code/` in Google Colab.
2.  Upload `KDDTrain+.txt` and `KDDTest+.txt` when the notebook requests
    the dataset files.
3.  Install any missing Python packages in a Colab cell:

``` bash
pip install numpy pandas scikit-learn matplotlib seaborn
```

4.  Run the notebook cells in order.

### Option 2 --- Run locally

Use Python 3 with Jupyter Notebook or JupyterLab.

``` bash
python -m venv .venv
```

Activate the environment:

``` bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install the main libraries:

``` bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

Start Jupyter:

``` bash
jupyter notebook
```

Open a notebook from `code/`. If a notebook expects the dataset in the
current working directory, place `KDDTrain+.txt` and `KDDTest+.txt`
there or update the dataset paths in the notebook.

> The repository contains several notebook variants. Review the notebook
> cells and dataset paths before execution; this README does not claim
> that every notebook variant has been independently tested in a fresh
> environment.

## Evaluation metrics

The experiments report:

-   **Accuracy:** Overall fraction of correct predictions.
-   **Precision:** Fraction of predicted attacks that are actual
    attacks.
-   **Recall:** Fraction of actual attacks detected by the model.
-   **F1-score:** Harmonic mean of precision and recall.
-   **AUC-ROC:** Area under the receiver operating characteristic curve.
-   **Evasion rate (Phase 2):** Fraction of attacked samples classified
    as normal.
-   **Queries and L2 perturbation (Phase 2):** Additional
    attack-efficiency measurements described in the case-study
    methodology.

Recall is especially important in intrusion detection because false
negatives represent attacks that the model fails to detect.

## Limitations and future work

-   NSL-KDD is a historical benchmark; validate on more recent datasets
    such as CICIDS2017 or UNSW-NB15.
-   Gaussian feature perturbation is a heuristic simulation, not a
    complete model of physically realizable network-level attacks.
-   Adversarial training results may be influenced by the increased
    number of attack-class training samples. An ablation study
    separating augmentation-volume effects from perturbation-specific
    robustness would strengthen the conclusion.
-   The adaptive defense reduced evasion in the reported experiment but
    did not eliminate it; later-round recall limitations remain.
-   Further evaluation is needed against additional attack strategies
    and in controlled network testbeds before drawing operational
    conclusions.

## Tools and technologies

Python 3 · Jupyter Notebook · Google Colab · NumPy · pandas ·
scikit-learn · Matplotlib · Seaborn

## Citation

If you use or discuss this work, please cite the project repository:

**Darpit Vyas.** *Adaptive Adversarial Threat Detection and Defense
Framework for Robust AI-Based Cybersecurity Systems.* M.Tech case-study
research, SRM Institute of Science and Technology.

Repository:
https://github.com/darpit07/Adaptive-Adversarial-Threat-Detection-and-Defense-Framework-main

## Disclaimer

This repository is intended for academic research and educational use.
Experiments are performed offline on a public benchmark dataset. Do not
interpret the reported metrics as production performance or use the code
to test systems without explicit authorization.
