Keystroke Dynamics Authentication System

## Overview

A behavioral biometric authentication project that models keystroke timing patterns using 31 features from the DSL-StrongPassword dataset. The system standardizes the data and applies a One-Class Support Vector Machine to distinguish legitimate-user behavior from anomalous activity.

## Key Features

- Processed 20,400 keystroke records containing 31 timing features
- Excluded subject, session, and repetition identifiers from model inputs
- Split subject `s002` into 200 training and 200 legitimate-test samples
- Evaluated the model against 20,000 impostor samples
- Applied `StandardScaler` to normalize the feature space
- Trained an RBF-kernel One-Class SVM with `nu=0.01`
- Measured False Acceptance Rate (FAR) and False Rejection Rate (FRR)
- Visualized typing-rhythm patterns using Matplotlib

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Dataset

`DSL-StrongPasswordData.csv` contains 20,400 records and 34 columns. The implementation excludes:

- `subject`
- `sessionIndex`
- `rep`

The remaining 31 columns contain hold-time, key-down-to-key-down, and key-up-to-key-down timing measurements.

## Model and Evaluation

| Parameter | Configuration |
|---|---|
| Legitimate user | `s002` |
| Training samples | 200 |
| Legitimate-test samples | 200 |
| Impostor-test samples | 20,000 |
| Algorithm | One-Class SVM |
| Kernel | RBF |
| `nu` | 0.01 |
| `gamma` | `scale` |

| Metric | Result |
|---|---:|
| False Rejection Rate (FRR) | 59.5% |
| False Acceptance Rate (FAR) | 2.42% |

FRR measures the proportion of legitimate test samples rejected by the system. FAR measures the proportion of impostor samples incorrectly accepted. These results correspond to subject `s002` and the documented data split and hyperparameters.

## Privacy and Limitations

- The model is evaluated for one selected subject: `s002`.
- Impostor samples are drawn from subjects other than `s002`.
- Results are from the documented split and hyperparameters without cross-validation.
- The dataset contains subject identifiers and behavioral timing information.
- This project demonstrates a proof of concept rather than production-ready authentication.
- Verify the dataset's redistribution and usage terms before publishing.

## Project Visualization
<img width="855" height="393" alt="typing_rhythm" src="https://github.com/user-attachments/assets/bf18d788-74b4-47d1-bf1a-a323519302a2" />
