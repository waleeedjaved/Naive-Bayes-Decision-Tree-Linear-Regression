# Calorie Dataset Analysis

A machine learning project that applies **Naïve Bayes**, **Decision Tree**, and **Linear Regression** models to a food nutrition dataset — covering both classification (predicting calorie category) and regression (predicting exact calorie count).

---

## 📋 Table of Contents

- [Calorie Dataset Analysis](#calorie-dataset-analysis)
  - [📋 Table of Contents](#-table-of-contents)
  - [Project Overview](#project-overview)
  - [Dataset](#dataset)
    - [Features](#features)
  - [Project Structure](#project-structure)
  - [Installation](#installation)
  - [Usage](#usage)
  - [Methodology](#methodology)
    - [Preprocessing](#preprocessing)
    - [Models](#models)
    - [Evaluation Metrics](#evaluation-metrics)
  - [Results](#results)
  - [Key Findings](#key-findings)
  - [Technologies Used](#technologies-used)
  - [Author](#author)

---

## Project Overview

This notebook demonstrates a complete end-to-end ML pipeline applied to nutritional data. Each food item is described by its macronutrient breakdown, and the goal is to:

1. **Classify** food items into calorie categories: `low`, `medium`, or `high`
2. **Predict** the exact calorie count from macronutrient values

---

## Dataset

**File:** `calorie_dataset.csv`

| Property | Value |
|---|---|
| Rows | 5,000 |
| Input Features | 5 |
| Target Variables | 2 (classification + regression) |

### Features

| Column | Type | Description |
|---|---|---|
| `protein_g` | float | Protein content in grams |
| `carbs_g` | float | Carbohydrate content in grams |
| `fat_g` | float | Fat content in grams |
| `fiber_g` | float | Fiber content in grams |
| `sugar_g` | float | Sugar content in grams |
| `calories` | float | Total calorie count *(regression target)* |
| `calorie_class` | string | Category: `low` / `medium` / `high` *(classification target)* |

---

## Project Structure

```
calorie-analysis/
│
├── calorie_analysis.ipynb   # Main Jupyter notebook
├── calorie_dataset.csv      # Dataset
└── README.md                # Project documentation
```

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/calorie-analysis.git
   cd calorie-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook calorie_analysis.ipynb
   ```

---

## Usage

Run the notebook cells sequentially. Each section is self-contained:

1. **Section 1–2:** Dataset overview and library imports
2. **Section 3:** Data preprocessing (missing value check, encoding, scaling, train/test split)
3. **Section 4:** Exploratory data visualization
4. **Section 5:** Model training
5. **Section 6:** Model evaluation with metrics and plots
6. **Section 7:** Comparison and conclusions

---

## Methodology

### Preprocessing
- Checked for missing values (none found)
- Label-encoded the `calorie_class` column (`high=0`, `low=1`, `medium=2`)
- Applied `StandardScaler` to normalize all input features
- Used an 80/20 train/test split (stratified for classification)

### Models

| Model | Task | Key Parameters |
|---|---|---|
| Gaussian Naïve Bayes | Classification | Default |
| Decision Tree | Classification | `max_depth=6`, `random_state=42` |
| Linear Regression | Regression | Default (OLS) |

### Evaluation Metrics
- **Classification:** Accuracy, Precision, Recall, F1-score, Confusion Matrix
- **Regression:** RMSE, R² Score, Actual vs. Predicted plot, Residuals plot

---

## Results

| Model | Task | Accuracy / R² | RMSE |
|---|---|---|---|
| Naïve Bayes | Classification | 0.8860 | — |
| Decision Tree | Classification | 0.8700 | — |
| Linear Regression | Regression | R² = 0.9334 | 29.67 |

---

## Key Findings

- **Decision Tree outperforms Naïve Bayes** for classification. Macronutrients are naturally correlated with calorie count, which violates Naïve Bayes' feature independence assumption. The Decision Tree captures these interactions effectively.

- **Linear Regression achieves an excellent R² of 0.9334**, which is expected — calorie content is physically defined by a near-linear formula (`protein × 4 + carbs × 4 + fat × 9`), making this an ideal use case for linear models.

- **Best model by task:**
  - Classification → Decision Tree
  - Regression → Linear Regression

---

## Technologies Used

- **Python 3.x**
- **pandas** — data loading and manipulation
- **NumPy** — numerical operations
- **Matplotlib / Seaborn** — data visualization
- **Scikit-learn** — preprocessing, modeling, and evaluation

---

## Author

> Built as part of a data science learning portfolio focused on practical ML applications.
