# Operational Risk Scoring and KPI Monitoring for Supply Chain Performance

This project analyzes supply chain performance using KPI-based monitoring and explainable operational risk scoring. The goal is to identify operational risk patterns across delivery performance, profitability, shipping mode, product category, and region.

The project was developed as a portfolio case study to demonstrate data cleaning, KPI feature engineering, privacy-aware preprocessing, risk scoring, visualization, and business interpretation using Python.

---

## Project Objective

Supply chain teams need to monitor delivery reliability, profitability, and operational exceptions in a structured way. Delays, low-margin orders, and high-risk shipping patterns can affect customer satisfaction and operational performance.

This project builds a simple but explainable framework to answer the following questions:

- What are the main supply chain KPIs in the dataset?
- Which records show higher operational risk?
- Are high-risk records concentrated in specific shipping modes, regions, or product categories?
- Which areas should be prioritized for further operational review?

---

## Dataset

The project uses the **DataCo Smart Supply Chain Dataset**.

Dataset source: [DataCo Smart Supply Chain Dataset on Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis).

The raw dataset is not included in this repository because of its file size. To run the notebook, download the dataset separately and place the CSV file in the project folder with the following name:

```text
DataCoSupplyChainDataset.csv
```

The dataset includes order, customer, product, shipping, sales, profit, delivery status, and regional information.

---

## Project Structure

```text
supply-chain-kpi-risk-analysis/
│
├── README.md
├── requirements.txt
├── supply_chain_kpi_risk_analysis.ipynb
│
├── processed/
│   ├── risk_scored_sample.csv
│   ├── kpi_summary.csv
│   ├── category_risk_summary.csv
│   ├── region_risk_summary.csv
│   └── shipping_mode_summary.csv
│
└── visuals/
    ├── risk_level_distribution.png
    ├── avg_risk_score_by_shipping_mode.png
    ├── high_risk_share_by_shipping_mode.png
    ├── top_risky_categories.png
    └── sales_vs_risk_score_by_level.png
```

---

## Methodology

The analysis follows these main steps:

### 1. Data Cleaning

- Standardized column names
- Converted date fields into datetime format
- Checked missing values
- Removed columns with no analytical value or excessive missingness

### 2. Privacy-Aware Data Masking

- Removed direct customer and order identifiers from the analysis dataset
- Created hash-based masked IDs for customer, order, and order item fields
- Simulated a privacy-aware analytics workflow without claiming full anonymization

### 3. KPI Feature Engineering

- Created delivery, profitability, and exception-related KPI features
- Calculated shipping delay, profit margin, late delivery flag, on-time delivery flag, cancellation flag, and suspected fraud flag

### 4. Operational Risk Scoring

- Designed a transparent risk score using selected operational indicators
- Normalized continuous variables to a 0–1 range
- Assigned risk levels based on percentile-based segmentation

### 5. Segment-Level Risk Diagnostics

- Compared shipping modes and regions against overall dataset benchmarks
- Identified segments with higher-than-average operational risk

### 6. Visual Analysis

- Created visual summaries for risk distribution, shipping-mode risk, high-risk concentration, category-level risk, and sales-risk relationship

---

## Key KPIs

The main KPIs used in the project include:

- On-time delivery rate
- Late delivery rate
- Average shipping delay
- Average order value
- Average profit margin
- Unprofitable order share
- Cancellation rate
- Suspected fraud order share
- Operational risk score
- High-risk record share

---

## Operational Risk Score

The operational risk score is intentionally transparent and explainable. It is designed for prioritization, not for causal prediction.

The score combines the following components:

```text
Operational Risk Score =
0.35 × Late Delivery Risk
+ 0.25 × Low Profitability Risk
+ 0.20 × Shipping Delay Risk
+ 0.10 × Order Value Impact
+ 0.10 × Suspected Fraud Status Risk
```

Risk levels are assigned using score percentiles:

- **Low Risk:** lower-risk records
- **Medium Risk:** middle-priority records
- **High Risk:** top-priority records for further review

The high-risk group represents the records with the highest relative operational risk scores in the dataset. Therefore, the risk levels should be interpreted as a prioritization tool rather than an absolute classification of risk severity.

---

## Key Findings

The analysis shows that late delivery is a major operational issue in the dataset. More than half of the records are marked as late, making delivery reliability one of the most important areas to monitor.

The clearest segmentation insight comes from shipping mode. First Class and Second Class have higher average operational risk scores than the overall benchmark. First Class has the highest late delivery rate, while Second Class has the highest share of high-risk records.

The regional analysis shows smaller differences compared with shipping mode. Some regions have slightly higher average risk scores, but the gaps are not large enough to treat region as the main risk driver.

At the category level, several product groups have average risk scores above the overall benchmark. These categories should be interpreted as candidates for further review rather than automatically problematic groups.

---

## Visual Outputs

### Operational Risk Level Distribution

Shows how records are divided into low, medium, and high-priority groups.

### Average Operational Risk Score by Shipping Mode

Compares shipping modes against the overall average risk score.

### High-Risk Share by Shipping Mode

Highlights which shipping modes contain the highest concentration of high-risk records.

### Top Product Categories by Average Operational Risk Score

Identifies product categories with relatively higher operational risk scores.

### Sales vs. Operational Risk Score by Risk Level

Shows how risk levels are distributed across different order value ranges.

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## How to Run

1. Clone this repository.

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Download the DataCo Smart Supply Chain dataset.

4. Place the dataset file in the main project folder as:

```text
DataCoSupplyChainDataset.csv
```

5. Open and run the notebook:

```text
supply_chain_kpi_risk_analysis.ipynb
```

---

## Project Outputs

The project generates:

- A risk-scored sample dataset
- KPI summary table
- Category-level risk summary
- Region-level risk summary
- Shipping-mode risk summary
- Visual analysis outputs

These outputs can be reused in dashboarding tools such as Excel, Power BI, or Tableau.

---

## Limitations

This project is a portfolio case study and does not claim to build a production-level risk monitoring system. The operational risk score is based on predefined weights and should be adjusted depending on business priorities.

The analysis is based on the available dataset fields. Additional real-world variables such as carrier information, warehouse capacity, stock levels, customer complaints, and service-level agreements could improve the framework.

---

## Author

semprepiuhil  
Focus Areas: Data Analytics, Process Improvement, KPI Monitoring, Supply Chain Analytics
