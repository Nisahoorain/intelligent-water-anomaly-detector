# 💧 Intelligent Anomaly Detection System for Water Infrastructure

An end-to-end Machine Learning project focused on detecting anomalies in **hydropower and water management systems** using **time-series sensor data**.  
The project demonstrates how AI can enhance monitoring, safety, and reliability in large-scale infrastructures such as dams or water reservoirs.

---

## 🧠 Overview

This project builds a **Supervised Machine Learning model (SVM)** to identify abnormal patterns in water flow data — such as potential **sensor failures, valve manipulation, or unusual level fluctuations** — that could indicate a system malfunction or cyber attack.

The dataset used is derived from **publicly available hydro-monitoring data (inspired by the Three Gorges Dam)** and extended with **synthetic anomalies** to simulate real-world fault scenarios.

---

## 🚀 Key Features

- ✅ **Data Cleaning & Preprocessing**  
  - Removed duplicates, negative flow rates, and missing values  
  - Handled small NaN sequences with interpolation  
  - Clipped outliers and ensured consistent time-series continuity  

- 🧩 **Feature Engineering**  
  - Time-based features: `day_of_year`, `month`  
  - Lag and delta features for flow and level dynamics  
  - Derived hydraulic metrics: `level_diff`, `net_flow`  
  - Rolling averages (3-day & 7-day) for trend capture  

- ⚠️ **Synthetic Attack Simulation**  
  Created realistic attack scenarios representing:  
  1. Sensor spoofing  
  2. Valve manipulation  
  3. Sudden level jumps  

  Attack rate adjusted to ~12% to maintain class balance.

- 🤖 **Model Training (SVM)**  
  - Used **Support Vector Machine (RBF kernel)** with `class_weight='balanced'`  
  - Pipeline: Imputer → Scaler → SVM  
  - Train-test split (70/30) based on time order  

---

## 📊 Model Performance

| Metric | Value |
|:-------|:------:|
| **Accuracy** | 0.820 |
| **Precision (Attack)** | 0.447 |
| **Recall (Attack)** | 0.789 |
| **F1-Score (Attack)** | 0.571 |
| **ROC-AUC** | 0.872 |

**Confusion Matrix:**
