# 📊 Personal Productivity & Burnout Forecasting using Time Series

## 📌 Overview

This project analyzes **daily personal productivity patterns** and predicts **burnout risk** using time-series analysis. Instead of traditional datasets like stock prices or weather, the project focuses on **human-centric behavioral data**, making it highly relevant to real-world productivity and mental well-being.

The goal is to forecast productivity trends and detect sustained low-performance periods that may indicate burnout.

---

## 🎯 Objectives

* Analyze daily productivity behavior over time
* Forecast productivity scores for future days
* Detect burnout based on continuous productivity decline
* Identify weekly and seasonal productivity patterns

---

## 📁 Dataset

* **Duration:** 5 years (2021-2025)
* **Granularity:** 1 row = 1 day
* **Type:** Self-generated, reproducible dataset

### Features

| Column                | Description                           |
| --------------------- | ------------------------------------- |
| date                  | Date of record                        |
| hours_worked          | Total hours worked in a day           |
| sleep_hours           | Hours of sleep                        |
| screen_time_hours     | Daily screen exposure                 |
| breaks_count          | Number of breaks taken                |
| mood_rating           | Self-rated mood (1–5)                 |
| physical_activity_min | Physical activity in minutes          |
| productivity_score    | Calculated daily productivity (0–100) |
| burnout_flag          | Burnout indicator (0 = No, 1 = Yes)   |

### Productivity Logic

The productivity score is computed using an **explainable formula** combining work hours, sleep, mood, breaks, physical activity, and screen time.

Burnout is detected when productivity remains low for **multiple consecutive days**, reflecting real-world burnout behavior.

---

## 🧠 Methodology

* Exploratory Data Analysis (EDA)
* Rolling averages & trend analysis
* Time-series forecasting using:
  * Moving Average
  * ARIMA / Prophet

* Burnout detection using rule-based logic

---

## 📈 Key Analyses

* Daily and weekly productivity trends
* Monthly productivity patterns
* Burnout phase identification
* Productivity forecasting for future days

---

## 🛠️ Tools & Technologies

* Python
* Pandas, NumPy
* Matplotlib / Seaborn
* Statsmodels / Prophet (for forecasting)

---

## 🚀 Use Cases

* Academic time-series projects
* Behavioral data analysis
* Productivity and wellness research
* Burnout risk monitoring systems

---

## 📌 Key Highlights

* Human-centric dataset (non-traditional ML domain)
* Explainable and interpretable logic
* Time-series forecasting + classification
* Fully reproducible and academic-friendly

## Created By 
- Sahil Sarawgi
- 230153
- B.Tech CSAI
