## Project 1: Air Quality Index (AQI) Analysis & Forecasting

### Objective
Analyze historical air quality data across major Indian 
cities and build a forecasting model to predict future 
pollution levels.

### Dataset
- Source: Kaggle (rohanrao/air-quality-data-in-india)
- Cities: Delhi, Mumbai, Kolkata, Bengaluru
- Period: 2015 to 2020
- Records: 6,841 rows | 15 columns

### Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, 
Statsmodels (ARIMA), Prophet, Jupyter Notebook

### Key Steps
- Data cleaning and missing value handling
- Exploratory Data Analysis (5 visualizations)
- Time series forecasting using ARIMA and Prophet
- Model comparison and evaluation

### Key Findings
- Delhi is the most polluted city (Avg AQI: 259)
- Mumbai is the cleanest city (Avg AQI: 71.9)
- Winter months (Nov-Jan) show highest pollution
- PM2.5 and NO2 are strongly correlated (0.99)
- Prophet outperformed ARIMA (MAE: 73.49 vs 210.98)

### Results
| Model   | MAE    | RMSE   |
|---------|--------|--------|
| Prophet | 73.49  | 85.98  |
| ARIMA   | 210.98 | 227.23 |

---
