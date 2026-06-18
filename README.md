# Part 1: Data Audit, EDA & Business Understanding

## Project Overview
This repository contains Part 1 of the D2C Customer Churn Intelligence & Retention API capstone project. The objective of this section is to perform a rigorous data audit, handle data quality issues, enforce strict data-leakage prevention, and conduct Exploratory Data Analysis (EDA) to uncover churn-risk patterns.

## Repository Structure
* `eda_audit.ipynb`: The main Jupyter Notebook containing data loading, cleaning, leakage prevention, and EDA visualizations.
* `data_quality_report.md`: A summary of data quality issues discovered and the steps taken to resolve them.
* `business_memo.md`: A business-facing memo detailing the top 5 churn-risk hypotheses derived from the EDA.
* `requirements.txt`: The list of Python dependencies required to run the notebook.

## Data Setup Instructions
To run this project, you need the raw dataset. 
1. Download the dataset package from the provided Google Drive link.
2. Place the following files directly into the root directory of this repository (the same folder as the notebook):
   * `customers.csv`
   * `orders.csv`
   * `churn_labels.csv`
   * `support_tickets.csv`
   * `web_events_snapshot.csv`
   * `intervention_history.csv`

*(Note: The CSV files are not included in this repository to prevent uploading large datasets, but the code expects them in the root directory via relative paths).*

## How to Run
1. Clone this repository to your local machine.
2. Install the required dependencies using pip:
   ```bash
   pip install -r requirements.txt