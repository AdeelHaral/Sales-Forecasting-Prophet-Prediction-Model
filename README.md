# 📈 Sales Forecasting Using Facebook Prophet

> A time-series forecasting project that predicts retail sales using Facebook Prophet, capturing trends, seasonality, and holiday effects.

---

## 🔍 Project Overview

Accurate sales forecasting is essential for inventory planning, workforce management, and promotional strategy in the retail sector.  
This project leverages **Facebook Prophet**, a powerful time-series forecasting model, to analyze historical sales data and generate reliable future predictions.

The project is designed as a **portfolio-ready data science case study**, showcasing end-to-end forecasting workflow and professional data visualization.

---

## 🧠 Skills & Tools Used

- Time Series Analysis
- Facebook Prophet
- Data Cleaning & Feature Engineering
- Exploratory Data Analysis (EDA)
- Holiday-aware Forecasting
- Data Visualization
- Python (Pandas, NumPy, Matplotlib, Seaborn)

---

## 🗂 Dataset Description

The dataset contains historical daily sales data for multiple retail stores, including:

- Sales and number of customers
- Store open/closed indicators
- Promotional information
- Competition distance
- School and state holidays

---

## 📊 Exploratory Data Analysis (EDA)

### 📌 Sales Distribution
Understanding the distribution and skewness of sales values.

![Sales Distribution](Graphs/Sales_distribution.png)

**Insight:**  
Sales are right-skewed, with most days having moderate sales and fewer high-revenue peaks.

---

### 📌 Store Availability
Distribution of open versus closed stores.

![Stores Open](Graphs/sotres_open.png)

**Insight:**  
Closed stores were excluded to maintain consistent time-series patterns.

---

### 📌 Average Monthly Sales Trend
Seasonality analysis of sales over months.

![Average Monthly Sales](Graphs/avg_sale_month.png)

**Insight:**  
Strong monthly seasonality supports the use of Prophet’s built-in seasonal modeling.

---

### 📌 Customer Behavior Analysis
Weekly and monthly customer trends.

![Average Customers Monthly](Graphs/avg_cus_month.png)  
![Average Customers Weekly](Graphs/avg_cus_week.png)

**Insight:**  
Customer traffic closely aligns with sales performance.

---

### 📌 Feature Correlation
Correlation between numerical variables.

![Correlation Matrix](Graphs/Correlations.png)

**Insight:**  
Sales show a strong positive correlation with customer count and promotional activity.

---

## 🔮 Sales Forecasting Using Prophet

### 📈 Base Sales Forecast
Forecast generated using Facebook Prophet for an individual store.

![Base Forecast](Graphs/Pred_1.png)

**Model Components:**
- Trend
- Weekly seasonality
- Yearly seasonality

---

### 📈 Extended Forecast Horizon
Sales predictions over longer future periods.

![Extended Forecast](Graphs/Pred_!.png)

---

### 🎉 Holiday-Aware Forecasting
Incorporation of school and state holidays to improve forecast accuracy.

![Holiday Forecast](Graphs/Pred_2_holidays.png)

![Holiday Components](Graphs/pred_2_holidays_graphs.png)

**Why this matters:**  
Retail sales are heavily influenced by holidays. Prophet natively models holiday effects, resulting in more realistic and reliable forecasts.

---

## 🏗️ Project Workflow

1. Data loading and preprocessing
2. Exploratory Data Analysis (EDA)
3. Store-level data filtering
4. Prophet model training
5. Holiday integration
6. Sales forecasting
7. Visualization of results

---

## 🚀 Future Improvements

- Add train-test split with MAE and RMSE evaluation
- Include additional regressors such as promotions and customer count
- Automate forecasting for all stores
- Deploy forecasts using a dashboard (Streamlit / Power BI)

---

## 📌 Conclusion

This project demonstrates a complete time-series forecasting pipeline using Facebook Prophet, from raw data exploration to advanced holiday-aware predictions.  
It highlights practical forecasting skills applicable to real-world retail and business analytics problems.

---

## 👤 Author

**Adeel Rehman** 
🔗 LinkedIn: https://www.linkedin.com/in/adeelrehman017/
