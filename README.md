# Credit Risk Analysis and Default Prediction

Portfolio project built on the Kaggle **German Credit Risk - With Target** dataset:
[German Credit Risk - With Target](https://www.kaggle.com/datasets/kabure/german-credit-data-with-risk)

This project demonstrates an end-to-end credit risk workflow across **Python, SQL, Excel, and Tableau**. It cleans borrower data, trains a default prediction model, scores the portfolio with probability of default, calculates expected loss, and prepares borrower-segment outputs for dashboarding and portfolio monitoring.

## Project Overview

- **Python**: data cleaning, feature engineering, logistic regression model training, scoring, and export of analytics-ready datasets
- **SQL**: portfolio and borrower-segment monitoring queries for default rate, expected loss, exposure, and affordability views
- **Excel**: ad hoc risk review and pivot-based validation of model outputs
- **Tableau**: interactive dashboard layer for portfolio monitoring and risk segmentation

## Dataset

Expected input file:

- `data/raw/german_credit_data.csv`

The Kaggle version commonly includes these fields:

- `Age`
- `Sex`
- `Job`
- `Housing`
- `Saving accounts`
- `Checking account`
- `Credit amount`
- `Duration`
- `Purpose`
- `Risk`

Some copies also include an index-like `Unnamed: 0` column. The pipeline automatically removes it.

Important note:

- The linked dataset does **not** include borrower income.
- Because of that, a true **loan-to-income ratio** can only be calculated if you enrich the dataset with an income column such as `Monthly income` or `Annual income`.
- The pipeline supports that enrichment automatically when an income field is present; otherwise, the `loan_to_income_ratio` output is left blank.

## Folder Structure

```text
.
|-- data/
|   |-- raw/
|   `-- processed/
|-- excel/
|-- models/
|-- outputs/
|-- sql/
|-- tableau/
|-- src/
|   `-- credit_risk_pipeline.py
|-- requirements.txt
`-- README.md
```

## How to Run

1. Create a Python environment and install dependencies:

```bash
pip install -r requirements.txt
```

2. Download the Kaggle CSV and place it at:

```text
data/raw/german_credit_data.csv
```

3. Run the pipeline:

```bash
python src/credit_risk_pipeline.py
```

## Pipeline Outputs

After running the pipeline, these files are created:

- `data/processed/clean_credit_data.csv`
- `data/processed/train_scored.csv`
- `data/processed/test_scored.csv`
- `outputs/model_metrics.txt`
- `outputs/segment_summary.csv`
- `outputs/purpose_summary.csv`
- `models/logistic_regression_credit_risk.joblib`

## Key Metrics

The project is designed to report:

- **Probability of Default (PD)**: model-predicted probability of bad/default risk
- **Expected Loss (EL)**: `PD x LGD x EAD`
- **Exposure at Default (EAD)**: proxied by `credit_amount`
- **Loss Given Default (LGD)**: configurable assumption in the Python pipeline
- **Loan-to-Income Ratio**: calculated only when an income field exists

## SQL, Excel, and Tableau Usage

- SQL queries in [sql/portfolio_monitoring.sql](/C:/Users/vishn/OneDrive/Documents/New%20project/sql/portfolio_monitoring.sql) summarize risk by housing, purpose, job, gender, and duration bands.
- Excel guidance in [excel/dashboard_layout.md](/C:/Users/vishn/OneDrive/Documents/New%20project/excel/dashboard_layout.md) shows how to build pivots and KPI tiles from the scored output.
- Tableau guidance in [tableau/dashboard_spec.md](/C:/Users/vishn/OneDrive/Documents/New%20project/tableau/dashboard_spec.md) maps the outputs into a portfolio monitoring dashboard.

## Resume-Ready Project Wording

You can use either of these versions depending on how strictly you want to match the source dataset.

**Strict to the provided dataset**

- Automated an end-to-end credit risk pipeline in Python using the German Credit dataset, enabling repeatable borrower-level scoring and portfolio monitoring across borrower segments.
- Built a default prediction model and evaluated probability of default, expected loss, exposure trends, and segment-level default behavior using SQL, Excel, and Tableau dashboards.

**If you enrich the dataset with borrower income**

- Automated an end-to-end credit risk data pipeline using Python, enabling repeatable portfolio-level monitoring of default behavior across borrower segments.
- Evaluated key risk metrics including default probability, expected loss, and loan-to-income ratio through predictive modeling and visualized outputs in a Tableau dashboard to support credit risk decision-making.

## Suggested Tableau Views

- Portfolio overview with total exposure, bad-loan rate, average PD, and expected loss
- Risk by purpose, housing type, and job category
- Borrower distribution by age band and duration band
- Top high-risk borrowers by predicted PD and expected loss
- Segment drill-down with filters for sex, housing, purpose, and risk label

