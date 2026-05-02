# PyClimaExplorer---Interactive-Climate-Data-Dashboard-built-using-Streamlit
Interactive climate data dashboard with NetCDF support, real-time visualization, anomaly detection, and ML-based forecasting using Streamlit, Plotly, and scientific datasets like ERA5 &amp; ERSST.
# 🌍 PyClimaExplorer

> Interactive Climate Data Dashboard built using Streamlit  
> TECHNEX '26 | Hack It Out Hackathon | IIT (BHU) Varanasi

---

## 🚀 Overview

PyClimaExplorer is a powerful climate analytics dashboard that enables users to explore, analyze, and visualize global climate patterns using real-world datasets such as ERA5, CMIP6, and ERSST.

It supports **NetCDF (.nc) file uploads**, real-time visualization, climate index analysis, and ML-based forecasting.

---

## 🎯 Features

### 📊 Dashboard
- Multi-index time series (AMO, ENSO, PDO, NAO, SOI)
- Regression trends & decadal averages
- Climate anomaly insights

### 🌐 Spatial Analysis
- Global SST anomaly maps
- AMO & PDO spatial patterns
- Region-based filtering

### 📈 Advanced Analysis
- Correlation matrix
- Z-score normalization
- Rolling averages
- Statistical trend detection

### 🌍 3D Globe Visualization
- Interactive Earth projection
- Real-time anomaly mapping
- City-level anomaly insights

### 📖 Story Mode
- Historical climate events:
  - Dust Bowl (1930s)
  - 1998 Super El Niño
  - 2010 Russia–Pakistan extremes

### 🤖 ML Forecasting
- Polynomial Ridge Regression
- Climate index prediction
- Confidence interval visualization

### 📂 Data Support
- Upload `.nc` (NetCDF) datasets
- Works with:
  - ERA5
  - CMIP6
  - NOAA ERSST

---

## 🧠 Tech Stack

| Category | Tools |
|--------|------|
| Frontend | Streamlit |
| Data Processing | NumPy, Pandas |
| Visualization | Plotly |
| Scientific Computing | SciPy |
| ML Model | Ridge Regression |
| Data Format | NetCDF (xarray) |

---

## ⚙️ Installation

```bash
git clone https://github.com/YOUR_USERNAME/PyClimaExplorer.git
cd PyClimaExplorer

pip install -r requirements.txt
