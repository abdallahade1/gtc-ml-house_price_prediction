# California Housing Price Prediction

This project predicts **median house values** in California districts using the **California Housing dataset**.  
Two models were trained and evaluated: **Linear Regression** and **Random Forest Regressor**.

---

## ⚙️ Workflow

### 1. Data Loading
- Dataset loaded into a Pandas DataFrame.
- Inspected for missing values, duplicates, and data types.

### 2. Data Cleaning
- Removed rows with missing values in `total_bedrooms` (207 rows).
- No duplicate records found.

### 3. Exploratory Data Analysis (EDA)
- Plotted distributions of numerical features.
- Examined skewness of features.
- Visualized relationships between `median_house_value` and:
  - Numerical features (scatter plots, boxplots)
  - Categorical feature `ocean_proximity` (barplot)

### 4. Feature Engineering
- Encoded `ocean_proximity` using **one-hot encoding** (`pd.get_dummies`).
- Normalized numerical features using **StandardScaler**.
- Handled skewness with **log-transform** where necessary.

### 5. Train/Test Split
- Data split into **train (80%)** and **test (20%)** sets.

### 6. Modeling
- **Linear Regression** – baseline model.
- **Random Forest Regressor** – ensemble model with `n_estimators=100`.

### 7. Evaluation
Metrics used:
- **RMSE** (Root Mean Squared Error) – measures average prediction error.
- **R² Score** – proportion of variance explained by the model.

Results:
- Linear Regression → RMSE ≈ **70,487**, R² ≈ **0.64**
- Random Forest → RMSE ≈ **48,758**, R² ≈ **0.83**

### 8. Visualization
- Side-by-side bar plots comparing **RMSE** and **R²** for both models.
- Random Forest clearly outperformed Linear Regression.

---

## 📊 Results Summary
- **Random Forest** performed significantly better than Linear Regression.
- Shows the benefit of ensemble methods for non-linear relationships.

---

## 🛠️ Tech Stack
- **Python**
- **Pandas**, **NumPy** – data manipulation
- **Matplotlib**, **Seaborn** – visualization
- **Scikit-learn** – preprocessing, modeling, evaluation
