# 🚕 NYC Taxi Trip Duration — Data Science Project

An end-to-end data science project analyzing NYC Yellow Taxi trip data from **early 2016**, covering data cleaning, exploratory data analysis (EDA), and machine learning model training to predict trip durations.

---

## 📁 Project Structure

```
DATASCIENCE/
├── DATA_CLEANING.ipynb       # Data ingestion and cleaning pipeline
├── EDA.ipynb                 # Exploratory Data Analysis & visualizations
├── MLtraining.ipynb          # Baseline ML model training
├── MLtraining_2.ipynb        # Advanced ML model experiments
└── README.md
```

> **Note:** Raw CSV data files (~10 GB total) are excluded from version control via `.gitignore`. Download the dataset from [Kaggle – NYC Taxi Trip Duration](https://www.kaggle.com/competitions/nyc-taxi-trip-duration/data).

---

## 📊 Dataset

- **Source:** NYC TLC (Taxi & Limousine Commission)
- **Period:** January – March 2016
- **Size:** ~3 months of yellow cab trip records
- **Key Features:** pickup/dropoff datetime, coordinates, passenger count, trip distance

---

## 🔬 Workflow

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

### 3. Machine Learning (`MLtraining.ipynb` & `MLtraining_2.ipynb`)
- **Target variable:** Trip duration (seconds)
- **Models:** Linear Regression, Random Forest, XGBoost, Gradient Boosting
- **Evaluation metrics:** RMSE, MAE, R²
- Hyperparameter tuning and cross-validation

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Pandas / NumPy | Data manipulation |
| Matplotlib / Seaborn | Visualization |
| Scikit-learn | ML models & evaluation |
| XGBoost | Gradient boosting |
| Jupyter Notebook | Interactive development |

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/DATASCIENCE.git
cd DATASCIENCE

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter

# Launch Jupyter
jupyter notebook
```

Then open notebooks in order: `DATA_CLEANING.ipynb` → `EDA.ipynb` → `MLtraining.ipynb`

---

## 📈 Results

Models were evaluated on held-out test sets. XGBoost and Gradient Boosting achieved the best performance with the lowest RMSE on trip duration prediction.

---

## 📝 License

This project is open-source under the [MIT License](LICENSE).
