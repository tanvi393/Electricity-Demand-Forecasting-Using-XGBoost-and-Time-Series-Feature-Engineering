# ⚡️ Electricity Demand Forecasting with XGBoost

This project demonstrates time series forecasting of hourly electricity consumption using machine learning techniques, specifically the XGBoost regressor. The dataset used is `AEP_hourly.csv`, which contains historical energy usage in megawatts (MW).

## 📌 Project Overview

- **Goal**: Predict future electricity demand using time-based features derived from timestamps.
- **Model**: XGBoost Regressor
- **Techniques Used**:
  - Time series feature engineering (hour, day, month, etc.)
  - Train-test split based on time
  - Model training with early stopping
  - Feature importance analysis
  - Visualization of forecast vs. actual usage

---

## 📊 Dataset

- **File used**: `AEP_hourly.csv`
- **Target Variable**: `AEP_MW` — electricity consumption in megawatts
- **Features Created**:
  - Hour, Day of Week, Day of Year
  - Month, Quarter, Year
  - Week of Year, Day of Month

---

## 🧠 Model Used

- **Algorithm**: [XGBoost Regressor](https://xgboost.readthedocs.io/)
- **Hyperparameters**:
  - `n_estimators=1000`
  - `learning_rate=0.01`
  - `max_depth=3`
  - `early_stopping_rounds=50`

---

## 📈 Results

- **Evaluation Metric**: Root Mean Squared Error (RMSE)
- **Performance**:  
  - RMSE on test set ≈ _X.XX_ (will be printed during execution)

- **Visualizations**:
  - Time series plots of actual vs. predicted values
  - Boxplots showing electricity usage by hour and month
  - Feature importance bar chart

---

## 📁 Project Structure

