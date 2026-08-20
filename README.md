# NYC Taxi Trip Duration - Data Science Project

An end-to-end data science project analyzing NYC Yellow Taxi trip data from early 2016, covering data cleaning, exploratory data analysis (EDA), machine learning model training, and model explainability.

---

## Project Structure

```
DATASCIENCE/
├── DATA_CLEANING.ipynb       # Data ingestion and cleaning pipeline
├── EDA.ipynb                 # Exploratory Data Analysis & visualizations
├── MLtraining.ipynb          # ML model training, Optuna tuning, and LIME/SHAP explainability
└── README.md
```

> Note: Raw CSV data files (~10 GB total) are excluded from version control via `.gitignore`. Download the dataset from [Kaggle - NYC Taxi Trip Duration](https://www.kaggle.com/competitions/nyc-taxi-trip-duration/data).

---

## Dataset

- Source: NYC TLC (Taxi & Limousine Commission)
- Period: January - March 2016
- Size: ~3 months of yellow cab trip records (~33 million rows)
- Key Features: pickup/dropoff datetime, coordinates, passenger count, trip distance, payment type

---

## Workflow

### 1. Data Cleaning (`DATA_CLEANING.ipynb`)
- Handled missing values and duplicate records
- Removed outliers (trip distance, duration, fare)
- Feature engineering (datetime components, haversine distance)
- Exported clean dataset for further analysis

### 2. Exploratory Data Analysis (`EDA.ipynb`)
- Distribution analysis of key numerical features
- Temporal trends (hourly, daily, monthly patterns)
- Geospatial pickup/dropoff heatmaps
- Correlation analysis between features

### 3. Machine Learning (`MLtraining.ipynb`)
- Target variable: Total fare amount
- Model: XGBoost Regressor
- Pipeline: `StandardScaler` for numerical features + `OneHotEncoder` for categorical features
- Optimization: Bayesian hyperparameter search via Optuna (20 trials on 1% data sample)
- Evaluation metrics: RMSE, MAE, R-squared, Accuracy, Precision, ROC AUC
- Explainability: Model predictions interpreted using LIME (local, instance-level explanations) and SHAP (global and local feature attribution)


#### 📊 Evaluation Metrics:
- RMSE  
- MAE  
- R² Score  
---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Pandas / NumPy | Data manipulation |
| Matplotlib / Seaborn | Visualization |
| Scikit-learn | Pipelines, preprocessing & evaluation |
| XGBoost | Gradient boosted trees |
| Optuna | Bayesian hyperparameter tuning |
| LIME / SHAP | Model explainability |
| Jupyter Notebook | Interactive development |

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/vansh-agarwal/DATASCIENCE.git
cd DATASCIENCE

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost optuna lime shap jupyter

# Launch Jupyter
jupyter notebook
```

Then open notebooks in order: `DATA_CLEANING.ipynb` -> `EDA.ipynb` -> `MLtraining.ipynb`

---

## Optuna Hyperparameter Tuning

The XGBoost model was tuned using Optuna (Bayesian optimization) running 20 trials on a 1% sample (~265,808 rows) of the training data. The best configuration was then used for final training on the full dataset (~2.9 crore rows).

| Parameter | Search Range | Best Value Found |
|-----------|-------------|-----------------|
| `n_estimators` | 100 - 1000 | 975 |
| `learning_rate` | 0.01 - 0.20 | ~0.0714 |
| `max_depth` | 4 - 12 | 11 |

> Best cross-validated RMSE (log-scale): ~0.0616 - found at Trial 19.

---

<<<<<<< HEAD
## Results
=======
## 🔍 Model Explainability (SHAP & LIME)

To make the model interpretable and transparent, explainability techniques were added:

### 🔹 SHAP (SHapley Additive Explanations)
- Used for **global + local interpretability**
- Measures contribution of each feature to prediction
- Generates:
  - Summary plots
  - Feature importance plots
  - Waterfall plots for individual predictions  

**Summary of SHAP:**
- Explains model predictions using game theory  
- Shows impact of each feature  
- Works well with tree-based models like XGBoost  

---

### 🔹 LIME (Local Interpretable Model-Agnostic Explanations)
- Used for **local interpretability**
- Explains predictions for individual data points  
- Works with tabular data  

**Implementation Details:**
- Selected sample instances for explanation  
- Handled categorical + numerical features  
- Generated interpretable local explanations  

**Summary of LIME:**
- Explains single prediction locally  
- Model-agnostic (works with any ML model)  
- Easy to interpret feature contributions  

---

## 📈 Results
>>>>>>> 9da91bb884a3ba34c2de62dd8965e533398689c5

The final XGBoost model was evaluated on a held-out test set:

### Regression Metrics

| Metric | Value |
|--------|-------|
| Mean Absolute Error (MAE) | $0.66 |
| Root Mean Squared Error (RMSE) | $1.46 |
| R-squared Score | 0.9851 |

### Binary Classification (threshold = $30)

| Metric | Value |
|--------|-------|
| Accuracy | 99.30% |
| Precision | 96.34% |
| ROC AUC | 0.9991 |

> Top predictive feature: `trip_distance`

### Predicted fare vs Actual fare (Lime&Shap)

| Predicted Log Fare | Predicted actual Fare |
|--------------------|-----------------------|
| **2.3565** | **$9.55** |

The trained model was saved using Joblib, enabling fast loading and deployment without retraining.

---

## License

This project is open-source under the [MIT License](LICENSE).
