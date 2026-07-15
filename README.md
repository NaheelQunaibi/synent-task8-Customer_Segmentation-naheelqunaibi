# synent-task8-Customer_Segmentation-naheelqunaibi
# House Price Prediction with Machine Learning

This project builds and compares **Linear Regression** and **Random Forest** models to predict median house values using the **California Housing dataset**. The goal is to create an accurate, interpretable model that can estimate house prices based on location, income, and housing characteristics.

---

## Table of Contents
- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Results & Evaluation](#-results--evaluation)
- [Feature Importance](#-feature-importance)
- [Installation & Usage](#-installation--usage)
- [Dependencies](#-dependencies)
- [License](#-license)

---

## Project Overview

**Goal:** Predict median house values using regression models.

**Key Steps:**
- Data preprocessing and handling missing values
- Feature engineering to capture density and space relationships
- Train/test split and feature scaling
- Model training (Linear Regression vs Random Forest)
- Model evaluation using RMSE and R² Score
- Feature importance analysis for interpretability

---

## Dataset

**Source:** [California Housing Dataset (Kaggle)](https://www.kaggle.com/datasets/hosammhmdali/house-price-dataset)

- **Rows:** 20,640
- **Columns:** 10 (including target)
- **Target:** `median_house_value` – median house value per district

### Features:
- **Location:** `longitude`, `latitude`
- **Housing:** `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`
- **Economic:** `median_income`
- **Categorical:** `ocean_proximity` (5 categories: `<1H OCEAN`, `INLAND`, `NEAR OCEAN`, `NEAR BAY`, `ISLAND`)

### Missing Values:
- Only `total_bedrooms` had 207 missing values → filled with median

---

## Methodology

### 1. Data Preprocessing
- Filled missing `total_bedrooms` with median value
- No duplicate rows found

### 2. Feature Engineering
Created three new features to capture density and space relationships:
- `rooms_per_household` = `total_rooms / households`
- `bedrooms_per_room` = `total_bedrooms / total_rooms`
- `population_per_household` = `population / households`

### 3. Train/Test Split
- **80% training**, **20% testing** (`random_state=42`)

### 4. Categorical Encoding
- One‑hot encoded `ocean_proximity` (dropped first category to avoid multicollinearity)

### 5. Feature Scaling
- Applied `StandardScaler` to all numerical features
- Fitted on training set only to prevent data leakage

### 6. Models Trained
- **Linear Regression** – baseline model
- **Random Forest Regressor** – ensemble model with 100 trees

### 7. Evaluation Metrics
- **RMSE** (Root Mean Squared Error) – lower is better
- **R² Score** – proportion of variance explained (1.0 = perfect)

---

## Results & Evaluation

| Model | RMSE | R² Score |
|-------|------|----------|
| **Linear Regression** | 72,668.54 | 0.5970 |
| **Random Forest** | **50,330.95** | **0.8067** |

**Winner:** Random Forest performed **22,337.59** better in RMSE

**Interpretation:**
- Random Forest explains **80.7%** of the variance in house prices
- Linear Regression explains only **59.7%** – a significant gap
- Random Forest is the recommended model for production use

---

## Feature Importance (Random Forest)

The top 5 most influential features for predicting house prices:

| Rank | Feature | Importance |
|------|---------|------------|
| 1 | `median_income` | **48.17%** |
| 2 | `ocean_proximity_INLAND` | 13.75% |
| 3 | `population_per_household` | 12.16% |
| 4 | `longitude` | 5.79% |
| 5 | `latitude` | 5.65% |

**Key Insight:**  
`median_income` is by far the strongest predictor, responsible for nearly half the model's predictive power. Location and population density also play significant roles.

---

## Installation & Usage

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab
```bash
git clone https://github.com/yourusername/house-price-prediction.git
cd house-price-prediction
