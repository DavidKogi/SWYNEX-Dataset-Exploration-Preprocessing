# SWYNEX-Dataset-Exploration-Preprocessing
# USA Housing Dataset — Exploratory Data Analysis & ML Preprocessing

An end-to-end exploratory data analysis (EDA) and machine learning preprocessing pipeline built in Python to transform raw residential real estate records into a clean, leak-free feature matrix ready for regression modeling.

---

## Project Overview

In applied machine learning workflows, raw tabular datasets rarely arrive ready for training—even when explicit `NaN` counts appear clean. This project audits the **USA Housing Dataset** (`4,140` records across `18` features), uncovers hidden invalid values and right-skewed price distributions, engineers domain-relevant temporal and property-age features, and encapsulates imputation, scaling, and encoding inside a reproducible `scikit-learn` pipeline.

* **Objective:** Build a clean, structured, model-ready feature pipeline from raw housing data while preventing data leakage.
* **Repository Contents:**
  * `dataset_exploration_preprocessing.ipynb` — Full exploratory analysis, data quality audit, visual checks, feature engineering, and `scikit-learn` preprocessing pipeline.
  * `housing_eda_charts.png` — Visual summary of house price distribution and living area vs. price relationship.
  * `USA Housing Dataset.xls` — Source dataset used for the analysis.

---

## Key Exploratory Findings

* **Hidden Anomalies vs. Explicit Missing Values:** While the dataset shows **0 `NaN` values** and **0 duplicate rows**, auditing value ranges revealed **49 records with `price == 0`**, which would severely distort regression targets if left unfiltered.
* **Right-Skewed Price Distribution:** Across valid listings (`price > 0`, `4,091` rows), sale prices exhibit strong right-skew, with a **median of `$464,600`** and a **mean of `$559,687`**, driven upward by luxury outliers reaching up to `$26,590,000`.
* **Cardinality & Signal Filtering:** Geographic features span `43` cities and `77` state/ZIP codes (`statezip`), whereas `street` (`4,079` unique values) and `country` (constant `USA` across all rows) introduce high-cardinality noise or zero variance for baseline modeling.

---

## Preprocessing & Feature Engineering Architecture

To eliminate **data leakage**, invalid records are filtered and the dataset is split into training and test sets (`train_test_split`) **before** fitting any transformers:

1. **Data Cleaning:** Filtered out invalid `$0` price entries and removed non-predictive or zero-variance columns (`date`, `street`, `country`).
2. **Feature Engineering:** Parsed transaction timestamps into `sale_year` and `sale_month`, and derived `was_renovated` and `effective_yr` from `yr_built` and `yr_renovated` to better represent structural age.
3. **Modular `ColumnTransformer` Pipeline:**
   * **Numerical features:** Imputed via `SimpleImputer(strategy="median")` and standardized via `StandardScaler()`.
   * **Categorical features (`city`, `statezip`):** Imputed via `SimpleImputer(strategy="most_frequent")` and encoded via `OneHotEncoder(handle_unknown="ignore")`.

---

## Visual Snapshot

![House Price Distribution and Living Area vs. Price](housing_eda_charts.png)

---

## Tech Stack

* **Language:** Python 3
* **Data Analysis:** `pandas`, `numpy`, `xlrd` / `openpyxl`
* **Visualization:** `matplotlib`, `seaborn`
* **Machine Learning Preprocessing:** `scikit-learn` (`ColumnTransformer`, `Pipeline`, `SimpleImputer`, `StandardScaler`, `OneHotEncoder`, `train_test_split`)

---

## How to Run Locally

1. Clone this repository and ensure `USA Housing Dataset.xls` is in the project root directory alongside the notebook:
   ```bash
   git clone [https://github.com/DavidKogi/SWYNEX-Dataset-Exploration-Preprocessing.git](https://github.com/DavidKogi/SWYNEX-Dataset-Exploration-Preprocessing.git)
   cd SWYNEX-Dataset-Exploration-Preprocessing
