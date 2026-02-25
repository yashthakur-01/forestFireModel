# 🌲 Algerian Forest Fires Project

This project focuses on predicting the **Fire Weather Index (FWI)** using meteorological data from two regions of Algeria: Bejaia and Sidi Bel-Abbes.

## 📊 Dataset Overview
The dataset includes several meteorological variables and indices from the FWI system:
- **Weather Variables:** Temperature, Relative Humidity (RH), Wind Speed (ws), Rain.
- **FWI Components:** FFMC, DMC, DC, ISI, BUI.
- **Target:** `fwi` (Fire Weather Index).

## 📓 Notebooks

1. **[Data Cleaning & EDA](datacleaning_and_eda.ipynb)**
   - Handling missing values and data inconsistencies.
   - Descriptive statistics and correlation analysis.
   - Visualization of feature distributions.

2. **[Regression Modeling](Untitled.ipynb)**
   - Implementation of Baseline **Linear Regression**.
   - Performance enhancement using **Polynomial Features** (Degree 2).
   - Evaluation of **Scaling** techniques (`StandardScaler`, `PowerTransformer`).
   - Cross-validation results analysis.

## 📈 Model Performance
| Model | Scaling | R² Score |
| :--- | :--- | :--- |
| Linear Regression | None | 0.949 |
| Polynomial Regression (Deg 2) | None | **0.988** |
| Polynomial Regression (Deg 2) | Standard + PowerTransform | 0.949 |

### 🔍 Key Insight: Scaling
During the modeling phase, it was observed that applying a `PowerTransformer` (Yeo-Johnson) slightly decreased the accuracy ($0.988 \rightarrow 0.949$). This is because the transformer's non-linear nature distorted the natural mathematical relationships between the features that the polynomial model was capturing. Scaling with `StandardScaler` only is recommended if scaling is required.

## 🛠️ Usage
To run the notebooks:
1. Ensure the `cleaned_algerian_forest_fire_dataset.csv` is present.
2. Install dependencies:
   ```bash
   pip install pandas scikit-learn seaborn matplotlib
   ```
3. Open the notebooks in Jupyter or VS Code.
