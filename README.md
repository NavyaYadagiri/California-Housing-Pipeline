# 🏠 California Housing Market Analytics Pipeline

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Engineering-150458)
![Tableau](https://img.shields.io/badge/Tableau-Visualization-E97627)
![Status](https://img.shields.io/badge/Status-Active%20Development-green)

## 📌 Project Overview
**A robust end-to-end data engineering and analytics pipeline designed to track, clean, and visualize 10+ years of California real estate trends.**

This project ingests raw "wide-format" market data from public sources (Redfin), processes it through a Python-based ETL pipeline to normalize and clean the datasets, and feeds into an interactive Tableau dashboard for strategic investment analysis. The goal is to identify "High-ROI" counties by correlating median sale prices with market velocity metrics (Days on Market, Sales-to-List Ratio).

## 🚀 Key Features
* **Automated ETL Pipeline:** Custom Python scripts to ingest raw `.tsv` files, handle missing values, and reshape data from "Wide" (Time-series columns) to "Long" (Database-ready format).
* **Data Cleaning Engine:** Algorithms to parse non-standard currency strings (e.g., `$290K`), fix date formats, and filter specifically for 58 California counties.
* **Advanced Metrics:** Calculation of Year-over-Year (YoY) growth, Seasonally Adjusted pricing trends, and Market Heat indicators.
* **Geospatial Visualization:** Tableau dashboard (in progress) featuring county-level heatmaps and drill-down capabilities for City-level analysis.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Libraries:** `pandas`, `numpy`, `matplotlib` (for EDA), `seaborn`
* **Visualization:** Tableau Public / Desktop
* **Data Source:** Redfin Data Center (Public Research Data)

## 📂 Project Structure
```text
California_Housing_Pipeline/
├── data/
│   ├── raw/                  # Original downloads from Redfin (Do not edit)
│   └── processed/            # Cleaned, normalized CSVs ready for Tableau
├── scripts/
│   ├── etl_pipeline.py       # Main script to melt and clean data
│   └── config.py             # Configuration for file paths
├── notebooks/
│   └── eda_playground.ipynb  # Jupyter notebook for initial data exploration
├── dashboard/
│   └── Housing_Dashboard.twb # Tableau Workbook file
├── README.md
└── requirements.txt