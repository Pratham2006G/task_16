# 📊 Task 16: Time Series Forecasting – Sales Prediction

## 📌 Internship Task
**Domain:** Data Analytics  
**Task:** Forecasting — Time Series Trend & Prediction  
**Tools Used:** Python (Google Colab)

---

## 🎯 Objective

The objective of this task is to perform time-series forecasting on a sales dataset to analyze trends, detect seasonality, and predict future sales using statistical forecasting techniques.

---

## 🛠 Tools & Libraries Used

- Python (Google Colab)
- pandas
- matplotlib
- statsmodels

---

## 📂 Dataset Used

- Sales Forecasting Dataset  
- Store Item Demand Forecasting  
- Walmart Sales Forecasting  

---

## 🔎 Steps Performed

1. Loaded dataset using pandas.
2. Converted date column into datetime format.
3. Aggregated sales data monthly using groupby().
4. Plotted sales trend over time.
5. Checked seasonality using rolling mean.
6. Split data into train and test sets (time-based split).
7. Applied forecasting models:
   - Moving Average
   - Exponential Smoothing
8. Predicted next period sales.
9. Calculated error metrics (MAE, MAPE).
10. Exported forecast results to CSV.

---

## 📈 Models Used

### 1. Moving Average
Used to smooth short-term fluctuations and identify trend direction.

### 2. Exponential Smoothing
Gives more weight to recent observations for better forecasting accuracy.

---

## 📊 Evaluation Metrics

- **MAE (Mean Absolute Error)** – Measures average absolute prediction error.
- **MAPE (Mean Absolute Percentage Error)** – Measures percentage prediction error.

---

## 📁 Project Files

- task16_forecasting.ipynb  
- forecast_output.csv  
- forecast_report.txt  

---

## 📌 Key Learnings

- Understanding seasonality in time series.
- Importance of time-based train/test split.
- Difference between MAE and MAPE.
- When to use Moving Average.
- Factors affecting forecast reliability.

---

## 🚀 Final Outcome

Built a time-series forecasting model to predict future sales and understood how forecasting supports business decision-making.
