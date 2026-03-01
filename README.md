# 🌾 Smart Farming & Yield Forecasting using IoT Sensor Data

A comprehensive data mining and analytics project designed to optimize agricultural decision-making using IoT sensor data. This project leverages predictive analytics, association rules, and anomaly detection to forecast crop yields and recommend sustainable farming practices.

---

## 🎯 Project Objectives

* **🌱 Yield Forecasting**: Predict short-term crop yields using time-series analysis.
* **💡 Practice Recommendation**: Provide context-aware, actionable farming suggestions based on environmental conditions.
* **⚠️ Anomaly Detection**: Identify unusual multivariate patterns (e.g., sensor errors, disease risks) to ensure data quality and early intervention.
* **🔗 Association Mining**: Discover hidden relationships between soil conditions, weather, and crop management strategies.

---

## 📊 Dataset Used And Overview

* **Source**: Smart Farming Sensor Data (Kaggle).
* **Size**: ~500 records with 22 attributes.
* **Features**:
  * **Environmental**: Soil (pH, moisture), Weather (temperature, rainfall, humidity, sunlight).
  * **Operational**: Management (irrigation, fertilizer, pesticide).
  * **Outcomes**: Crop health (NDVI, disease status), Yield.

---

## 🧠 Methodology & Algorithms

A unified data mining pipeline was developed, starting with an extensive **ETL Process** (cleaning, normalization, feature engineering, and categorical encoding).

1. **Market Basket Analysis (MBA)**: Utilized the **FP-Growth** algorithm to uncover association rules.
2. **Recommender System (RS)**: Combined **K-Means clustering** with context-aware filtering to create practice templates.
3. **Anomaly Detection (AD)**: Deployed **Isolation Forest** and **One-Class SVM** to identify outliers in the sensor data.
4. **Time Series Forecasting (TS)**: Evaluated multiple models including **Naïve, Seasonal-Naïve, SARIMA, Prophet, and XGBoost** to predict yield trends.

---

## 💡 Key Findings & Results

* **Market Basket Analysis**: Generated 1,088 frequent itemsets and 1,831 rules. Key insight: Neutral soil pH and moderate temperatures are strongly linked to high yields.
* **Recommender System**: Successfully clustered 500 farms into 11 optimal practice templates, achieving an RMSE of ~1,211.
* **Anomaly Detection**: The Isolation Forest model flagged 439 anomalies, while One-Class SVM detected 44 distinct outliers, proving essential for early risk detection.
* **Time Series**: **SARIMA** proved to be the most robust model for this dataset size, achieving the best performance with an sMAPE of 81.77%.

---

## 👥 Group Members

This project was developed for the **CCS2313: Data Mining & Analytics** course by:

* 👤 **Abdulrahman Omar Al Amodi** 
* 👤 **Abdulkareem Salem Ba wazir** 
* 👤 **Faisal Rafat Faisal Khrisan** 
* 👤 **Amro Khalid Shiek Alsharfi** 
