# predictive-analytics-project
# Predictive Analytics Engine
**Live demo:**at https://bonnie20923.github.io/predictive-analytics-project/

A complete, entirely client-side machine learning pipeline and interactive dashboard for time-series forecasting. Built without any external ML libraries (like TensorFlow or Scikit-Learn), this engine implements 6 predictive models from scratch in pure JavaScript and visualizes the results using Chart.js.

## 🚀 Features

- **6 Custom-Built Models:**
  - **Machine Learning:** Linear Regression (OLS), Ridge Regression (L2), Random Forest (Ensemble), Gradient Boosting (Sequential Trees).
  - **Time-Series:** ARIMA(1,1,1), Exponential Smoothing (Holt's Double).
- **Automated Data Preprocessing:**
  - Z-score normalization.
  - 9 automatically engineered features: Lags (1,2,3,5), Rolling Means (3,5), Rolling Std Dev (3), and Quadratic Trend components.
  - Strict 80/20 chronological Train/Test splitting to prevent data leakage.
- **Model Evaluation & Metrics:**
  - Automatically computes R², RMSE, MAE, and MAPE.
  - Generates a dynamic model leaderboard.
- **Advanced Visualizations (13 Sections):**
  - Historical data plots and multi-model forecasts with ±1σ confidence intervals.
  - Actual vs. Predicted scatter plots and test-set residual analysis.
  - Error distribution histograms.
  - Random Forest permutation feature importance.
  - Time-series decomposition (Trend, Seasonal, Residual) and Autocorrelation Function (ACF) plots.
- **Bring Your Own Data (BYOD):**
  - Upload custom `.csv` files (date, value format) to run the full predictive pipeline instantly on your own data.

## 📂 Project Structure

- `index.html`: The core application. Contains all the UI styling, mathematical logic, machine learning algorithms, and chart rendering logic in a single, robust file.
- `sample_real_data_csv/`: Contains sample `.csv` files with real-world historical data (e.g., India GDP, Sensex closing, etc.) that can be used to test the CSV upload feature.

## 🛠️ Built With

- **HTML5 & CSS3:** For a responsive, dark-mode-first modern user interface.
- **Vanilla JavaScript:** Custom implementations of matrix math (Gaussian elimination), decision trees, ensemble learning, and ARIMA logic.
- **Chart.js (v4.4.1):** For rendering high-performance data visualizations.

## 💻 How to Run

Because this project runs 100% locally in the browser with no backend server or database:
1. Simply double-click `index.html` to open it in any modern web browser (Chrome, Firefox, Safari, Edge).
2. Use the dataset selector at the top to explore built-in real-world datasets (World GDP, US Inflation, S&P 500, etc.).
3. Click **"Upload CSV"** to drop in your own time-series data and watch the pipeline automatically train 6 models and generate forecasts in milliseconds.

## 📖 Educational Focus

This project was built to learn and demonstrate core predictive modeling and data-driven forecasting concepts. It includes:
- **Glossary & Metric Reference:** Explanations for R², RMSE, MAPE, etc.
- **Methodology Breakdown:** Documentation on how each algorithm works and processes data under the hood.

## ⚖️ Data Sources
The built-in datasets are verified real historical data sourced from:
- World Bank Open Data
- FRED / U.S. Bureau of Labor Statistics
- Macrotrends
- Global Carbon Project
- U.S. Energy Information Administration (EIA)
