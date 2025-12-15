# AI-Driven Thermal Prediction Model

## 🤖 Overview
Traditional thermal simulations (FEA/CFD) are computationally expensive and time-consuming. This project introduces a **Machine Learning approach** to predict the **Peak Junction Temperature** of Electronic/IC components based on design parameters.

The goal is to create an API-ready model that accelerates the thermal design iteration loop by providing instant temperature estimations.

## 🎯 Objectives
* To replace slow physics-based simulations with a fast inference ML model for initial design phases.
* To identify correlations between Power Density, Chip Geometry, and Heatsink Material properties.

## 📊 Methodology
1.  **Data Generation:** Synthetic dataset generation based on theoretical heat dissipation laws.
2.  **Preprocessing:** Feature scaling and normalization using Pandas.
3.  **Model Training:** * Algorithm: **Random Forest Regressor** (chosen for handling non-linear relationships).
    * Training/Test Split: 80/20.
4.  **Evaluation:** Metrics used include Mean Squared Error (MSE) and R-Squared score.

## 🧠 Model Architecture
* **Input Features:**
    * Power Input (Watts)
    * Surface Area (mm²)
    * Thermal Conductivity (W/m·K)
    * Ambient Temperature (°C)
* **Target Variable:** Max Temperature (°C)

## 🛠️ Tech Stack
* **Language:** Python
* **ML Libraries:** Scikit-Learn
* **Data Processing:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn

## 📈 Results (Preliminary)
* Achieved **~90% prediction accuracy** on the validation set compared to theoretical baselines.
* Reduced inference time from minutes (simulation) to milliseconds (model prediction).

## 📂 Project Structure
```bash
AI-Thermal-Predictor/
├── data/
│   ├── raw_thermal_data.csv
├── notebooks/
│   ├── 01_EDA.ipynb        # Exploratory Data Analysis
│   ├── 02_Model_Train.ipynb # Random Forest Implementation
├── src/
│   ├── predict.py          # Inference script
└── README.md
