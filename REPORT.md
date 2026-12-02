# Global Weather Trend Forecasting & Advanced Analysis Report
**Author:** Anish Rajnarayan Agrahari  

## About PM Accelerator (Company Mission)
> **PM Accelerator Mission:** To empower aspiring and current Product Managers across every stage of their careers—from entry-level students to senior leaders—by providing hands-on mentorship, real-world AI/tech product experience, and a supportive global community to accelerate their career growth and leadership impact.

---

## 1. Data Cleaning & Preprocessing
- **Dataset:** Kaggle *Global Weather Repository* (`170,928` records across `211` countries).
- **Timestamp Parsing:** Converted `last_updated` to timezone-normalized datetime objects and sorted chronologically.
- **Missing Values & Outliers:** Imputed numerical missing values using column medians and winsorized extreme sensor anomalies at the 1st and 99th percentiles prior to `StandardScaler` normalization.

## 2. Exploratory Data Analysis & Anomaly Detection
- Generated daily global temperature and precipitation trajectories (`outputs/1_eda_temp_precip.png`).
- Applied **Isolation Forest** (`contamination=0.02`), identifying **3,419 anomalous weather events** characterized by extreme wind speeds and rapid pressure/temperature deviations (`outputs/2_anomaly_detection.png`).

## 3. Unique Domain & Spatial Analyses
1. **Climate Analysis:** Tracked monthly seasonal shifts in global mean temperature (`outputs/3_climate_patterns.png`).
2. **Environmental Impact (Air Quality):** Evaluated Pearson correlations between PM2.5, PM10, CO, and meteorological variables (`outputs/4_air_quality_correlation.png`).
3. **Feature Importance:** Ranked predictors of temperature using both Random Forest Gini importance and Permutation Importance, identifying latitude, humidity, and UV index as primary drivers (`outputs/5_feature_importance.png`).
4. **Spatial & Geographical Patterns:** Built an interactive choropleth map (`outputs/6_spatial_geographical_map.html`) and country-level rankings (`outputs/7_geographical_top_countries.png`).

## 4. Multi-Model & Ensemble Time-Series Forecasting
Using chronological train/test splitting (80/20) on `last_updated` with lagged temperature features (`lag_1`, `lag_2`, `lag_3`, `lag_7`) and rolling averages:

| Model                       |    MAE |   RMSE |      R2 |
|:----------------------------|-------:|-------:|--------:|
| Holt-Winters (Time-Series)  | 2.7734 | 4.0201 | -9.8799 |
| Ridge Regression            | 0.3177 | 0.5894 |  0.7661 |
| Random Forest               | 0.3591 | 0.677  |  0.6914 |
| Gradient Boosting           | 0.3234 | 0.6184 |  0.7425 |
| Ensemble (Voting Regressor) | 0.3213 | 0.6126 |  0.7474 |

The **Voting Ensemble** combines linear (Ridge) and non-linear tree-based learners (Random Forest + Gradient Boosting) to stabilize variance and deliver reliable multi-day forecasts (`outputs/8_ensemble_forecast.png`).
