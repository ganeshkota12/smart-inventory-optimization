# 📦 Smart Inventory Optimization System

## 🚀 Overview
This project is an end-to-end Machine Learning system designed to predict product demand and optimize inventory decisions.

Unlike basic ML projects that only provide predictions, this system focuses on **decision-making**, helping businesses determine how much stock to maintain.

---

## 🎯 Problem Statement
Businesses often struggle with:
- Stock-outs → losing sales  
- Overstock → unnecessary holding costs  

This system addresses both by combining:
👉 Demand Forecasting + Inventory Optimization

---

## 🔍 Features
- 📈 Demand Forecasting (7 / 30 days)
- ⚠️ Stock-out Risk Detection
- 📦 Overstock Detection
- ✅ Recommended Stock Calculation (with safety buffer)
- 📊 Demand Trend Visualization
- 📅 Weekly Demand Pattern Analysis
- 🧠 Insight Generation

---

## ⚙️ Tech Stack
- Python
- Pandas
- Scikit-learn
- Streamlit
- Matplotlib

---

## 🧠 ML Approach
- Time-based features (Day, Month, DayOfWeek)
- Lag features (lag_1, lag_7)
- Rolling statistics (mean, std)
- Iterative forecasting approach

---

## 📊 Dashboard
An interactive dashboard built using Streamlit where users can:
- Select product
- Enter current stock
- Choose forecast duration
- Get predictions + recommendations instantly

---

## 📸 Demo
## 📸 Demo

![Dashboard Preview](dashboard.png)

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
streamlit run app.py
