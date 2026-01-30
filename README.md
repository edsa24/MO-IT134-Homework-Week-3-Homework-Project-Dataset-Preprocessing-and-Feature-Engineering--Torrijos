# Week 2 & Week 3 Homework: Dataset Preprocessing & Feature Engineering

## Overview

This repository contains the **Jupyter Notebooks** for Week 2 and Week 3, documenting the preprocessing and feature engineering steps for the FinMark Corporation datasets.  

The notebooks show how raw data was cleaned, missing values handled, and features engineered to summarize company transactions and purchase behavior. The Week 3 notebook finalizes the dataset in preparation for Milestone 1 machine learning model development.

---

## Files

- `Week 2 Homework Project Dataset Preprocessing and Feature Engineering` – Initial preprocessing, missing value checks, and feature engineering  
- `Week 3 Homework Project Dataset Preprocessing and Feature Engineering` – Finalized dataset preprocessing, missing value handling, and feature engineering with approved adjustments  

---

## Engineered Features

- **Total_Spend** – total amount spent by each company  
- **Num_Transactions** – number of transactions per company  
- **Avg_Transaction** – average transaction amount  
- **Last_Transaction** – most recent transaction date  
- **Days_Since_Last_Transaction** – days since last transaction  

**Note:** Companies with no transactions have numeric features set to `0` and `Last_Transaction` as `NaT` in the notebook.

---

## How to Use

Open the notebooks to review all steps, outputs, and feature calculations. These notebooks provide the foundation for Milestone 1 model development.
