# Reducing High Value Customer Churn Through Targeted Device Upgrade Offers

Final data science and business retention project completed for the Global Consumer Intelligence (GCI) World 2026 program at Matsuo-Iwasawa Lab, The University of Tokyo.

## Project Overview

This project analyzes a 100,000 subscriber telecom dataset (Company A) to identify why high value customers leave and proposes a targeted, financially viable retention strategy.

# Key Findings and Methodology

* Exploratory Data Analysis & Segmentation: High value subscribers ($70.91+ monthly bill) using handsets older than 400 days churned at 54.1%, compared to 46.3% for high value users with newer devices.
* Predictive Modeling (XGBoost): Built and validated an XGBoost classifier (achieving 63.7% validation accuracy on balanced data) to rank high value customers by predicted churn probability and isolate the top 20% highest risk segment.
* Financial Simulation: Evaluated a targeted $40 device upgrade voucher for the top 20% at risk segment, projecting +$39,130 in net profit over one year on the validation sample at a 25% retention lift, with a break even retention threshold of 12.6%.

## Repository Contents

* Farha Soliman Abdelaziz.pdf: Full project presentation covering business context, EDA insights, modeling results, and financial sensitivity analysis.
* Farha Soliman Abdelaziz.ipynb: Complete Python notebook containing data preprocessing, feature engineering, XGBoost training, and ROI simulation.

## Data Privacy Notice

In compliance with the data protection guidelines of the GCI World program at The University of Tokyo, the raw datasets (Client.csv and Record.csv) are not included in this repository.
