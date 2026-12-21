## Data-Driven Demand Forecasting and Inventory Policy Design for a State-Controlled Liquor Distribution System: Evidence from Iowa

MSc Data Analytics – Capstone Project

Student Name: Begum Guney | College: CCT College of Dublin | Supervisor: Sam Weiss | Year: 2026

# Overview

Iowa is an alcohol control state. The Iowa Alcoholic Beverages Division is the only wholesaler of spirits, and every licensed retailer orders from the state warehouse. This project uses the full invoice-level record of these orders (January 2012 – November 2024, about 31 million rows) to study demand from the point of view of the central warehouse.

# Research Questions
* RQ1: What patterns (trend, seasonality, disruptions) characterise liquor demand at product level, and how can products be segmented by value and demand variability (ABC-XYZ)?
* RQ2: Which forecasting method (statistical or machine learning) achieves the highest accuracy, and does the best method differ by product segment?
* RQ3: To what extent do improvements in forecast accuracy translate into inventory performance (safety stock, inventory level, service level)?

# Objectives
Analyse demand structure and segment products using ABC-XYZ analysis (RQ1)
Develop and compare statistical and machine learning forecasting models by segment (RQ2)
Measure the impact of forecasts on inventory performance through simulation (RQ3)
Propose a segment-based planning framework that matches forecasting methods and inventory policies to product segments (synthesis)
Data

Source: Iowa Liquor Sales, State of Iowa, archived by the Harvard Law School Library Innovation Lab (Data.gov Archive, bagged 15 December 2024), hosted on Source Cooperative.

The raw data is not included in this repository because of its size (~31M rows). To reproduce the analysis:

Download the dataset from Source Cooperative (Data.gov Archive → Iowa Liquor Sales).
Place the file(s) in data/raw/.
Run the notebooks in order (see below).

or

https://drive.google.com/file/d/1strh4T5YMGyWu3Vu4O92Z9A18IUbC1_7/view?usp=drive_link
look into my drive to get row.csv data

# Methods
- Segmentation: ABC (value) × XYZ (coefficient of variation of demand)
- Statistical models: e.g. Naive, ETS, ARIMA/SARIMA, Croston (intermittent demand)
- Machine learning models: e.g. Random Forest, XGBoost / LightGBM
- Evaluation: e.g. MAE, RMSE, MASE / WAPE on a time-based hold-out set
- Inventory simulation: e.g. (s, Q) / (R, S) policy, safety stock, fill rate / service level
