# Global Weather Trend Forecasting & Advanced Analysis

**Author:** Anish Rajnarayan Agrahari  
**Assessment Track:** Data Science / Analyst Technical Assessment (Advanced Tier)

---

## About PM Accelerator (Company Mission)
> **PM Accelerator Mission:** To empower aspiring and current Product Managers across every stage of their careers—from entry-level students to senior leaders—by providing hands-on mentorship, real-world AI/tech product experience, and a supportive global community to accelerate their career growth and leadership impact.

---

## Project Overview
This project analyzes the **Global Weather Repository** dataset from Kaggle (`GlobalWeatherRepository.csv`) using **Google Colab** to uncover global meteorological trends, detect extreme weather anomalies, examine environmental air-quality relationships, and forecast future temperature trends using a multi-model machine learning ensemble.

### Dataset
* **Source:** [Kaggle — World Weather Repository (Daily Updating)](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)
* **Key Features Used:** `last_updated`, `country`, `location_name`, `latitude`, `longitude`, `temperature_celsius`, `precip_mm`, `humidity`, `wind_kph`, `pressure_mb`, `cloud`, `uv_index`, and air quality metrics (`air_quality_PM2.5`, `air_quality_PM10`, `air_quality_Carbon_Monoxide`, etc.).

---

## Methodology & Implemented Requirements

### 1. Basic Foundation
* **Data Cleaning & Preprocessing:** Parsed `last_updated` into chronological datetime objects, imputed missing numerical values using column medians, capped extreme sensor outliers at the 1st and 99th percentiles, and normalized continuous features using `StandardScaler`.
* **Exploratory Data Analysis (EDA):** Visualized global daily average temperature and precipitation trajectories (`outputs/1_eda_temp_precip.png`).
* **Baseline Time-Series Model:** Built a statistical Holt-Winters Exponential Smoothing baseline on `last_updated` to benchmark machine learning forecasting models.

### 2. Advanced Assessment Analyses
* **Anomaly Detection:** Applied **Isolation Forest** (`contamination=0.02`) across temperature, humidity, wind speed, precipitation, and atmospheric pressure to flag extreme weather events (`outputs/2_anomaly_detection.png`).
* **Climate Analysis:** Tracked monthly seasonal shifts in global mean temperature (`outputs/3_climate_patterns.png`).
* **Environmental Impact:** Computed correlation matrices between air-quality pollutants (PM2.5, PM10, CO) and meteorological parameters (`outputs/4_air_quality_correlation.png`).
* **Feature Importance:** Evaluated feature drivers of temperature using both Random Forest Gini impurity importance and Permutation Importance (`outputs/5_feature_importance.png`).
* **Spatial & Geographical Patterns:** Built an interactive global choropleth map (`outputs/6_spatial_geographical_map.html`) and ranked regional temperature distributions across countries (`outputs/7_geographical_top_countries.png`).
* **Multi-Model & Ensemble Forecasting:** Engineered lagged temperature features (`lag_1`, `lag_2`, `lag_3`, `lag_7`) and rolling averages using a strict chronological 80/20 train-test split, comparing **Holt-Winters**, **Ridge Regression**, **Random Forest**, **Gradient Boosting**, and a **Voting Ensemble** across MAE, RMSE, and $R^2$ (`outputs/8_ensemble_forecast.png`).

---

## Repository Structure
```text
weather-forecasting-ds/
├── weather_forecasting.ipynb         # End-to-end Google Colab Notebook (cleaning, EDA, analysis & ensemble)
├── REPORT.md                         # Generated executive findings report with PM Accelerator mission
├── requirements.txt                  # Python dependencies
├── README.md                         # Project documentation & setup guide
└── outputs/                          # Generated charts and interactive spatial HTML map
    ├── 1_eda_temp_precip.png
    ├── 2_anomaly_detection.png
    ├── 3_climate_patterns.png
    ├── 4_air_quality_correlation.png
    ├── 5_feature_importance.png
    ├── 6_spatial_geographical_map.html
    ├── 7_geographical_top_countries.png
    └── 8_ensemble_forecast.png
