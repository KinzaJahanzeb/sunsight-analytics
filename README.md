# ☀️ Sunsight Analytics - Solar Power Forecaster: ETL + EDA Pipeline

A Python tool that collects, cleans, validates, and visualizes five years of hourly weather and solar data for 10 major Pakistani cities.

> **Note:** This project focuses purely on the ETL (Extract, Transform, Load) and EDA (Exploratory Data Analysis) phases. No predictive modeling is included.

## 📊 Project Overview

- **Data Source:** NASA POWER Hourly API (Renewable Energy community)
- **Scope:** 2020-01-01 to 2024-12-31 (5 full years)
- **Cities:** Karachi, Lahore, Islamabad, Faisalabad, Multan, Peshawar, Quetta, Rawalpindi, Hyderabad, Gwadar
- **Volume:** ~438,480 hourly records (43,848 per city) × 9 columns

## ⚙️ ETL Architecture

1. **Extract:** `extract.py` iterates through the 10 cities, fetching data year by year to bypass NASA's JSON size limits. Raw JSON is cached locally to prevent redundant API calls.
2. **Transform:** `transform.py` uses `pandas` to replace NASA sentinel values (`-999`), drop duplicates, and convert timestamps to Pakistan Standard Time. Every row is then validated using Pydantic (e.g., `irradiance >= 0`, `humidity` between 0 and 100).
3. **Load:** `load.py` writes the validated dataset into a queryable SQLite database (`solar_forecaster.db`) and a CSV backup.

## 📈 Interactive Dashboard

The EDA phase is a custom-styled Streamlit dashboard with dark-mode glassmorphism, Plotly charts, a city filter, and 7 analytical views:

1. **Data Quality:** Record counts per city and % valid data per variable.
2. **Daily Cycle:** Mean hourly irradiance by city to visualize the solar noon peak.
3. **Seasonal Pattern:** Monthly mean irradiance by city to show the seasonal trend.
4. **City Comparison:** Annual mean irradiance ranking and each city's share of total sunlight.
5. **Cloud Effect:** All-sky / clear-sky transmission ratio and the share of energy lost to clouds.
6. **Correlations:** Correlation of each weather variable with all-sky irradiance.
7. **Yearly & Date Compare:** Annual average irradiance per city, plus hourly irradiance for any chosen date.

## 🚀 How to Run Locally

1. Clone this repository.
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Run the ETL pipeline (downloads data and builds the database):
   ```
   python pipeline.py
   ```
4. Launch the dashboard:
   ```
   streamlit run app.py
   ```
