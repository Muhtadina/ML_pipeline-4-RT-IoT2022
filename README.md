# RT-IoT2022 | Machine Learning for IoT Network Traffic Classification

![Python](https://img.shields.io/badge/Python-ML-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-Classification-orange) ![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/REPOSITORY/blob/main/RT_IOT2022.ipynb)

**CSE 445.8 — Group 5 | Academic machine learning project**

## Overview

This project investigates supervised multi-class classification of Internet of Things (IoT) network traffic using the RT-IoT2022 dataset. Five machine learning algorithms are compared to identify traffic categories and cyberattack types from tabular network-flow features.

For me, this group project represents the beginning of my machine learning journey. It provided practical experience with the complete workflow, from understanding raw data and handling class imbalance to training models, interpreting evaluation metrics and recognizing the limitations of experimental results.

The final notebook selects **Random Forest**, with a recorded test accuracy of **99.84%** and macro F1-score of **99.42%**. These are within-dataset results, not evidence of validated live intrusion detection.

## Contents

- [Objectives](#objectives)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Models](#models)
- [Evaluation](#evaluation)
- [Results](#results)
- [Reproduction](#reproduction)
- [Limitations and future work](#limitations-and-future-work)
- [Learning outcomes](#learning-outcomes)

## Objectives

- Understand network-flow data and identify useful predictors.
- Preserve rare traffic classes while addressing severe imbalance.
- Compare linear, tree-based, ensemble and neural-network classifiers.
- Evaluate class-wise performance rather than relying solely on accuracy.
- Identify the strongest model and document its limitations.

## Dataset

RT-IoT2022 contains network-flow observations described by protocol, service, ports, packet counts, payload statistics, inter-arrival times, TCP flags and related numerical features. The target is `Attack_type`.

| Property | Value |
|---|---:|
| Raw observations | 123,117 |
| Raw columns (including exported index and target) | 85 |
| Exact labeled duplicates removed | 5,195 |
| Cleaned observations | 117,922 |
| Cleaned predictors | 83 |
| Target classes | 12 |
| Final model input features | 68 |

The original dataset labels are preserved:

| ID | Traffic class |
|---:|---|
| 0 | `ARP_poisioning` |
| 1 | `DDOS_Slowloris` |
| 2 | `DOS_SYN_Hping` |
| 3 | `MQTT_Publish` |
| 4 | `Metasploit_Brute_Force_SSH` |
| 5 | `NMAP_FIN_SCAN` |
| 6 | `NMAP_OS_DETECTION` |
| 7 | `NMAP_TCP_scan` |
| 8 | `NMAP_UDP_SCAN` |
| 9 | `NMAP_XMAS_TREE_SCAN` |
| 10 | `Thing_Speak` |
| 11 | `Wipro_bulb` |

The dominant `DOS_SYN_Hping` class represents approximately 76% of the cleaned data. The notebook's raw-data EDA reports 76.885% and a largest-to-smallest class ratio of 3,381:1. The cleaned-data narrative reports approximately 3,217:1. The distinction matters when interpreting class distributions.

## Methodology

```mermaid
flowchart TD
    A[Raw RT-IoT2022 data] --> B[Data audit and cleaning]
    A --> C[Exploratory data analysis]
    B --> D[Cleaned dataset]
    D --> E[Constant feature removal and target encoding]
    E --> F[Stratified 70 / 15 / 15 split]
    F --> G[Training data]
    F --> H[Validation and test data]
    G --> I[Fit encoding, feature selection and scaling]
    I --> J[Transform training data]
    I --> K[Transform validation and test data]
    H --> K
    J --> L[SMOTE on training only]
    L --> M[Train five classifiers]
    M --> N[Validation and test evaluation]
    K --> N
    N --> O[Compare metrics and select model]
```

### Data cleaning

The initial audit found no missing values, malformed records, non-finite numerical values or numerical conversion failures. The exported index was removed, along with exact duplicate labeled records. Six predictor patterns associated with conflicting labels were retained rather than arbitrarily relabeled. The `-` service category and unusual numerical observations were preserved.

### Exploratory data analysis

The notebook examines class distributions, categorical frequencies, numerical distributions, outliers and feature correlations. It identifies substantial imbalance, right-skewed numerical features, a constant `bwd_URG_flag_count` column and strong correlations among network-flow measurements.

The EDA code reloads the raw file, whereas its narrative sometimes describes cleaned-data counts. The modeling preprocessing explicitly reloads the cleaned CSV; its recorded split sizes are used below.

### Preprocessing and feature engineering

1. Load `RT_IOT2022_cleaned.csv` and remove the constant feature.
2. Encode the target with `LabelEncoder`.
3. Create stratified training, validation and test partitions using random seed 42.
4. Fit one-hot encoding for `proto` and `service` on training data, ignoring unknown categories during transformation.
5. Remove 24 redundant numerical features using absolute Pearson correlation greater than 0.95, calculated on training data only.
6. Fit `RobustScaler` on training data and apply it to the other partitions.
7. Apply SMOTE (`k_neighbors=5`) only to the training partition.

| Partition | Before SMOTE | After SMOTE |
|---|---:|---:|
| Training | 82,544 | 756,732 |
| Validation | 17,689 | 17,689 |
| Test | 17,689 | 17,689 |

After oversampling, each of the 12 training classes contains 63,061 observations. Validation and test sets retain their original class distributions. The MLP section additionally fits median imputation and standard scaling on training data.

## Models

| Algorithm | Role / configuration |
|---|---|
| Random Forest | Ensemble of 100 decision trees |
| Decision Tree | Interpretable nonlinear classifier |
| Multilayer Perceptron | Hidden layers (128, 64), ReLU, Adam, 40 epochs |
| Multinomial Logistic Regression | Linear baseline; validation-selected C = 1.0, maximum 400 iterations |
| XGBoost | Histogram-based gradient boosting; validation-selected 50 estimators, maximum depth 6 |

The Logistic Regression and XGBoost sections tune candidates using stratified subsets of the training data before fitting their final models on the full resampled training set.

## Evaluation

The notebook reports accuracy, macro precision, macro recall, macro F1, weighted precision, weighted recall and weighted F1, alongside classification reports and confusion matrices. Macro F1 gives each class equal weight and is particularly important for this imbalanced dataset. Weighted metrics reflect class frequencies.


## Folder Structure
```
RT-IoT2022-Machine-Learning-Attack-Classification/
├── README.md           ✓ Prepared
├── RT_IOT2022.ipynb    ✓ Existing
├── requirements.txt   ✓ Prepared
├── .gitignore          Pending
└── LICENSE             Pending
```

## Results

### Final test-set comparison

The following scores are transcribed from the notebook's saved final comparison table (scale 0–1).

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | Weighted precision | Weighted recall | Weighted F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Random Forest** | **0.9984** | **0.9946** | **0.9939** | **0.9942** | **0.9984** | **0.9984** | **0.9984** |
| XGBoost | 0.9979 | 0.9939 | 0.9933 | 0.9936 | 0.9979 | 0.9979 | 0.9979 |
| Decision Tree | 0.9978 | 0.9513 | 0.9907 | 0.9680 | 0.9978 | 0.9978 | 0.9978 |
| Multilayer Perceptron | 0.9969 | 0.9466 | 0.9867 | 0.9632 | 0.9970 | 0.9969 | 0.9970 |
| Logistic Regression | 0.1218 | 0.2060 | 0.4735 | 0.2149 | 0.1076 | 0.1218 | 0.0988 |

### Interpretation

Random Forest achieves the highest recorded scores across all seven metrics, with XGBoost close behind. The Decision Tree and MLP also achieve high accuracy, but their lower macro F1 scores illustrate the importance of minority-class evaluation. Logistic Regression performs poorly under the tested configuration; its final fit reaches the 400-iteration limit, so the result should not be interpreted as proof that all linear classifiers necessarily fail on this task.

The notebook selects Random Forest using the final test comparison. Consequently, an additional independent evaluation would be needed to estimate the selected model's performance without selection bias. The small difference between Random Forest and XGBoost is not a demonstrated statistically significant advantage.

## Reproduction

### Repository contents

The central implementation is [`RT_IOT2022.ipynb`](RT_IOT2022.ipynb), containing the complete workflow and saved experimental outputs. Additional files described below are generated during execution and need not be committed to GitHub.

### Dependencies

Install the libraries imported by the notebook:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost joblib jupyter
```

Exact package versions for the original run have not been established. The notebook uses Google Colab-style paths; adjust them for local execution.

### Running the notebook

1. Obtain RT-IoT2022 from its authorized dataset distributor and review the applicable usage terms.
2. Open `RT_IOT2022.ipynb` in Google Colab or Jupyter.
3. Place the raw CSV-formatted file at the expected path (`/content/RT_IOT2022` in Colab), or update all relevant input paths. The initial loading cell expects `RT_IOT2022` in the working directory.
4. Run cleaning, EDA and preprocessing before the model sections.
5. Run all five model sections and the final comparison.

The notebook generates `RT_IOT2022_cleaned.csv`, `X_train_preprocessed.csv`, `X_val_preprocessed.csv`, `X_test_preprocessed.csv`, corresponding `y_*_preprocessed.csv` files, `attack_type_label_mapping.csv`, `rtiot2022_onehot_encoder.pkl` and `rtiot2022_scaler.pkl`. The oversampled training data may require substantial memory and processing time. The notebook has not been rerun as part of this documentation preparation.

## Limitations and future work

- **Class imbalance:** very rare classes have limited independent test observations, making their scores sensitive to individual errors.
- **Synthetic samples:** ordinary SMOTE can create unrealistic interpolations, including fractional values in one-hot encoded categorical features. Compare class weighting or categorical-aware resampling in future work.
- **Random row-level splitting:** related flows or conflicting predictor patterns may cross partitions. Use grouped or temporal splits to assess generalization more rigorously.
- **External validity:** results are from a single dataset; performance on new devices, networks and unseen attacks is unverified.
- **Model selection:** selecting the winner from test results calls for a fresh independent evaluation.
- **Interpretability:** feature importance reflects predictive associations, not causal evidence.
- **Deployment:** this is an offline classification experiment, not a validated real-time intrusion detection system. Future work could measure operational false alarms, latency and robustness on independent traffic.

## Learning outcomes

This project marks a foundational stage in my machine learning development, covering practical skills in data auditing, exploratory visualization, categorical encoding, feature selection, scaling, imbalance-aware training, supervised learning, hyperparameter selection and multi-class evaluation. Comparing different model families also provided experience interpreting unexpected results rather than reporting accuracy alone.

## Acknowledgments and responsible use

Developed as a group academic project for CSE 445.8, Group 5. Credit belongs to the project contributors and the RT-IoT2022 dataset creators. The project is intended for educational and defensive cybersecurity research. Dataset redistribution and reuse must comply with the original dataset terms.
