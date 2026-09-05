M# 🪐 Kepler Exoplanet Habitability Analysis

## 📌 Overview
This project leverages Machine Learning (Random Forest) to analyze data from the **NASA Kepler Space Telescope**. The primary goal is to distinguish real planetary candidates from astrophysical false positives (such as eclipsing binaries) and identify potentially habitable Earth-sized worlds.

## 🚀 Key Features
* **Habitability Filtering:** Identified Earth-like candidates in the "Goldilocks Zone" based on Equilibrium Temperature ($180K < T_{eq} < 320K$) and Planetary Radius ($R_p < 2.5 R_\oplus$).
* **Robustness Testing:** Simulated instrumental noise to stress-test the model. The classifier maintained **>80% accuracy** even with 20% added noise, demonstrating stability against sensor errors.
* **Confusion Matrix Analysis:** Achieved high recall for planetary candidates (743 correctly identified), minimizing the risk of missing potential Earth 2.0 candidates.

## 🛠️ Tech Stack
* **Python 3.10+**
* **Pandas:** Data cleaning and feature engineering.
* **Scikit-Learn:** Random Forest Classifier implementation.
* **Matplotlib:** Visualization of population distribution and model metrics.

## 📊 Results
The Random Forest model achieved an accuracy of **~83%** on the test set. 
- **True Positives:** 743 Candidates correctly identified.
- **Robustness:** High stability against sensor noise (accuracy drop <4% at 20% noise level).

## 📂 Files in Repository
* `Kepler_Analysis.ipynb`: The main Jupyter Notebook containing code, data preprocessing, and ML analysis.
* `cumulative.csv`: Dataset from NASA Exoplanet Archive (subset).
