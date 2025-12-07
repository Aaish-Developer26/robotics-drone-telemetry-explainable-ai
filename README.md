# Robotics Drone Telemetry – Explainable AI

This repository contains a complete machine learning & explainable AI pipeline
for classifying drone/robot telemetry into three classes:

- **Normal** flight
- **DoS_Attack** (Denial-of-Service attack conditions)
- **Malfunction** (hardware/software malfunction conditions)

The project focuses not only on building accurate models, but also on
**explaining** their decisions using modern XAI techniques (SHAP, LIME, feature
importance, PDP, etc.).

---

## 1. Project Structure

```bash
robotics-drone-telemetry-explainable-ai/
├─ data/
│  ├─ Normal1.csv
│  ├─ Dos1.csv
│  └─ Malfunction1.csv
├─ models/                 # saved trained models (ignored by git if desired)
├─ reports/                # final PDF report, figures, etc.
├─ project.ipynb           # main Jupyter notebook
├─ requirements.txt        # Python dependencies
├─ README.md               # this file
└─ .gitignore

---

 2. Environment & Setup

Tested with:

Python: 3.10.10

IDE: VS Code

OS: Windows (should also work on Linux/macOS)

python -m venv .venv

# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# CMD
.\.venv\Scripts\activate.bat

# Linux/macOS
source .venv/bin/activate


3. Data Description

Each sample is a telemetry snapshot collected from a ROS-based drone/robot
system, including:

GPS & Position

Global latitude, longitude, altitude

Local position (x, y, z) and velocities

IMU

Orientation quaternions (x, y, z, w)

Angular velocities

Battery

Voltage, current, temperature, percentage

RC Outputs

Motor / actuator control signals (channels 0–4)

Flight HUD

Airspeed, groundspeed, heading, throttle, altitude, climb rate

State Flags

Connected, armed, guided, manual_input, system_status

RSSI

Signal quality and strength

System Resources

CPU percent

Used RAM in MB

Three classes:

Normal

DoS_Attack

Malfunction

4. Notebook Workflow (project.ipynb)

The main notebook is structured as:

Data Loading & Exploration

Load Normal1.csv, Dos1.csv, Malfunction1.csv

Merge and label the classes

Basic stats, class distribution, data types

Preprocessing & Feature Engineering

Missing value analysis & visualization (missingno)

Forward-fill & median imputation

Outlier clipping (quantile-based)

Engineered features:

Velocity magnitude

Altitude error (commanded vs actual)

Battery power, battery stress

Scaling with StandardScaler

Train / validation / test split (stratified)

Exploratory Data Analysis (EDA)

Histograms, KDE plots for key numeric features

Boxplots by class

Correlation matrix & heatmap

Pairwise relations for important variables

Models Trained

SVM (SVC) with GridSearchCV

XGBoost (XGBClassifier) with RandomizedSearchCV

Feedforward Neural Network (FNN) via Keras + scikeras

LSTM (sequence-based model using sliding windows)

1D-CNN (Conv1D over temporal sequences)

VAE + XGBoost:

Variational Autoencoder for latent representation

XGBoost classifier on latent codes

Model Evaluation

Accuracy, Precision, Recall, F1-score (macro)

Confusion matrices

ROC-AUC (multi-class OVR where applicable)

Model comparison table & bar charts

Learning curves for deep models

Explainable AI (XAI)

Feature Importance

XGBoost feature importance (gain)

Permutation importance for FNN

SHAP

TreeExplainer for XGBoost

KernelExplainer for FNN

SHAP summary plots, dependence plots, local force/waterfall plots

LIME

Local explanations for individual predictions

Partial Dependence Plots (PDP)

Discussion of:

Most influential features

Non-linear relationships

Feature interactions

Alignment with robotics domain knowledge

Model Saving

Pipelines and models saved under models/:

svm_best.joblib

xgb_best.joblib

fnn_pipeline.joblib / fnn_best.h5

lstm_best.h5

cnn1d_best.h5

vae_encoder.h5, vae_decoder.h5, xgb_latent.joblib

5. How to Run

Ensure data files are present in data/:

Normal1.csv

Dos1.csv

Malfunction1.csv

Activate your virtual environment and install requirements.

Open project.ipynb in VS Code (or Jupyter Lab) and run the cells in order.

Trained models will be saved in the models/ directory.

6. Reproducibility

Random seeds are set for:

NumPy

TensorFlow/Keras

Python random

Model hyperparameter spaces and selected best parameters are documented in the notebook.

7. License

(Add your chosen license here, e.g., MIT, or leave TBD if academic-only.)
